---
title: OpenSandbox Kubernetes运行时
slug: opensandbox-runtime-kubernetes
description: 前面我们分析过OpenSandbox Docker运行时，这里我们继续分析OpenSandbox Kubernetes运行时。
category: opensandbox
order: 6
draft: false
---

# OpenSandbox Kubernetes运行时

前面我们分析过[OpenSandbox Docker运行时](https://chirpyli.github.io/sandbox/articles/opensandbox-runtime-docker/)，这里我们继续分析OpenSandbox Kubernetes运行时。

整体架构如下：

```mermaid
---
config:
  flowchart:
    nodeSpacing: 24
    rankSpacing: 48
    curve: basis
---
flowchart LR
  Client["SDK / CLI / Console"]

  subgraph Server["opensandbox-server（统一控制面）"]
    direction LR
    API["Lifecycle API<br/>/v1/sandboxes"]
    IFACE["SandboxService<br/>统一生命周期抽象"]
    DockerSvc["DockerSandboxService"]
    Composite["CompositeSandboxService"]
    subgraph K8sSvc["KubernetesSandboxService<br/>容器沙箱"]
      direction TB
      K8sCore["生命周期编排"]
      BatchProvider["workload_provider: batchsandbox<br/>BatchSandboxProvider"]
      AgentProvider["workload_provider: agent-sandbox<br/>AgentSandboxProvider"]
      K8sCore --> BatchProvider
      K8sCore --> AgentProvider
    end
    FsbSvc["FastSandboxService<br/>模板 / microVM 沙箱"]
  end

  subgraph Runtime["底层运行时"]
    direction TB
    Docker["Docker Engine<br/>单主机容器"]
    K8s["Kubernetes<br/>容器工作负载"]
    FastPath["Fast Sandbox<br/>FastPath / microVM"]
  end

  Client --> API --> IFACE
  IFACE -->|"runtime.type = docker"| DockerSvc
  IFACE -->|"runtime.type = kubernetes"| Composite
  Composite -->|"image / 普通容器快照"| K8sCore
  Composite -->|"templateId / fsb snapshot / fsb- ID"| FsbSvc
  DockerSvc --> Docker
  BatchProvider --> K8s
  AgentProvider --> K8s
  FsbSvc --> FastPath

  classDef client fill:#f1f5f9,stroke:#94a3b8,color:#334155
  classDef server fill:#eef3ff,stroke:#2256c9,color:#1a43a0
  classDef docker fill:#fff4e5,stroke:#c2710c,color:#7c4a03
  classDef k8s fill:#e9f7ef,stroke:#1a7f5a,color:#14532d
  classDef fsb fill:#f3edff,stroke:#7c3aed,color:#4c1d95

  class Client client
  class API,IFACE server
  class DockerSvc,Docker docker
  class Composite,K8sSvc,K8sCore,BatchProvider,AgentProvider,K8s k8s
  class FsbSvc,FastPath fsb
  linkStyle default stroke:#94a3b8,stroke-width:1.25px
```


`CompositeSandboxService`由`KubernetesSandboxService`和`FastSandboxService`组成，它实现了`SandboxService`的所有方法。当沙箱ID以`fsb-`开头时，使用`FastSandboxService`，否则使用`KubernetesSandboxService`。

```python
class CompositeSandboxService(SandboxService, ExtensionService):
    # CompositeSandboxService 由 KubernetesSandboxService 和 FastSandboxService 组成
    def __init__(self, kubernetes: KubernetesSandboxService, fsb: FastSandboxService):
        self._kubernetes = kubernetes
        self._fsb = fsb

    @property
    def fsb_service(self) -> FastSandboxService:
        """The fsb backend, for background integrations."""
        return self._fsb

    # 根据沙箱ID选择后端，fsb-开头的是fsb，否则是kubernetes
    def _backend(self, sandbox_id: str) -> KubernetesSandboxService | FastSandboxService:
        return self._fsb if sandbox_id.startswith("fsb-") else self._kubernetes

    # 创建沙箱
    async def create_sandbox(self, request: CreateSandboxRequest) -> CreateSandboxResponse:
    # templateId是明确无歧义的fsb selector：fsb sandboxes属于microVM catalog，并与container-sandbox workload provider共存。
    # 解析为fsb-produced artifact（restore_config.backend == "fsb"）的snapshotId也以同样方式选择fsb；
    # 其余所有create仍由container-sandbox workload provider 处理。
        if (request.template_id or "").strip():
            return await self._fsb.create_sandbox(request)
        if (request.snapshot_id or "").strip() and request.resolved_snapshot_backend == "fsb":
            return await self._fsb.create_sandbox(request)
        return await self._kubernetes.create_sandbox(request)

    def delete_sandbox(self, sandbox_id: str) -> None:
        self._backend(sandbox_id).delete_sandbox(sandbox_id)

    # 根据沙箱ID选择后端，fsb-开头的是fsb，否则是kubernetes
    def pause_sandbox(self, sandbox_id: str) -> None:
        self._backend(sandbox_id).pause_sandbox(sandbox_id)

    def resume_sandbox(self, sandbox_id: str) -> None:
        self._backend(sandbox_id).resume_sandbox(sandbox_id)
```

需要注意边界，对于opensandbox-server，创建沙箱流程：

- workload_provider=batchsandbox： 会创建`BatchSandbox` CR，通过k8s client SDK发送到k8s集群。后续创建交给opensandbox-controller。opensandbox-server只负责生命周期部分，`BatchSandbox`的CR创建由opensandbox-controller去调谐完成。
- workload_provider=agent-sandbox： 会创建`Sandbox` CR，通过k8s client SDK发送到k8s集群。后续创建交给agent-sandbox（具体为agent-sandbox-controller）。opensandbox-server只负责生命周期部分，`Sandbox`的CR创建由agent-sandbox控制器agent-sandbox-controller去调谐完成。
- FastSandbox路径：opensandbox-server通过`FastPathClient gRPC`将`SandboxTemplate`发送到FastSandbox。具体沙箱的创建由FastSandbox完成。

##### KubernetesSandboxService

`KubernetesSandboxService`是OpenSandbox的Kubernetes控制面运行时实现。它把统一的`SandboxService`生命周期语义翻译成Kubernetes CR/Pod/PVC/Service等操作。

对KubernetersSandboxService，允许两种不同的workload。

- BatchSandbox  （OpenSandbox实现）
- AgentSandbox   (agent-sandbox开源项目实现)

当然，这里抽象了`WorkloadProvider`，`BatchSandboxProvider`以及`AgentSandboxProvider`是`WorkloadProvider`的具体实现。

```python
# workload provider类型
PROVIDER_TYPE_BATCHSANDBOX = "batchsandbox"   
PROVIDER_TYPE_AGENT_SANDBOX = "agent-sandbox"

_PROVIDER_REGISTRY: Dict[str, Type[WorkloadProvider]] = {
    PROVIDER_TYPE_BATCHSANDBOX: BatchSandboxProvider,
    PROVIDER_TYPE_AGENT_SANDBOX: AgentSandboxProvider}
```

```mermaid
flowchart TB
    U["外部 API<br/>CreateSandboxRequest / Sandbox DTO"]

    subgraph SVC["KubernetesSandboxService：统一生命周期门面"]
        S1["create / get / list / delete<br/>pause / resume / renew / endpoint"]
        S2["通用编排<br/>tenant/namespace · TTL · PVC<br/>预校验 · 回滚 · ready wait"]
        S3["统一映射<br/>HTTP error · status · endpoint"]
    end

    CTX["_CreateWorkloadContext<br/>labels · annotations · env<br/>egress · resources · expires_at"]

    subgraph PA["WorkloadProvider：CRD 适配边界"]
        IFACE["统一接口<br/>CRD-agnostic"]
        BP["BatchSandboxProvider"]
        AP["AgentSandboxProvider"]
    end

    subgraph K8S["Kubernetes 工作负载资源"]
        BC["BatchSandbox CR<br/>sandbox.opensandbox.io/v1alpha1"]
        AC["Sandbox CR<br/>agents.x-k8s.io/v1beta1"]
        ST["CR status / conditions<br/>labels / annotations"]
    end

    CTRL["K8s Controller / Operator"]
    POD["Pod<br/>execd init container<br/>sandbox container<br/>egress sidecar · volumes"]

    MAP["workload_mapper<br/>反向投影"]

    U --> S1
    S1 --> S2
    S2 --> CTX
    CTX --> IFACE

    IFACE --> BP --> BC
    IFACE --> AP --> AC

    BC --> CTRL
    AC --> CTRL
    CTRL <--> POD
    CTRL --> ST

    ST --> IFACE
    IFACE --> MAP
    MAP --> U

    classDef api fill:#E8F0FE,stroke:#1A73E8,stroke-width:2px;
    classDef svc fill:#E6F4EA,stroke:#137333,stroke-width:2px;
    classDef provider fill:#FEF7E0,stroke:#F9AB00,stroke-width:2px;
    classDef k8s fill:#F3E8FD,stroke:#9334E6,stroke-width:2px;
    class U,api api;
    class S1,S2,S3,SVC svc;
    class IFACE,BP,AP,PA provider;
    class BC,AC,ST,CTRL,POD,K8S k8s;

```

需要配置：

```toml
# kubernetes运行时
[kubernetes]
workload_provider = "batchsandbox"  # 当前合法值只有batchsandbox, agent-sandbox
```

对应源码：

```python
class KubernetesSandboxService(
    K8sDiagnosticsMixin, K8sStartupDiagnosticsMixin, SandboxService, ExtensionService
):
    def __init__(self, config: Optional[AppConfig] = None):
        self.app_config = config or get_config()
        runtime_config = self.app_config.runtime  # runtime config

        self.k8s_client = K8sClient(self.app_config.kubernetes)
        provider_type = self.app_config.kubernetes.workload_provider
        # 创建workload provider
        self.workload_provider = create_workload_provider(
                provider_type=provider_type,
                k8s_client=self.k8s_client,
                app_config=self.app_config)    

def create_workload_provider(
    provider_type: str | None,
    k8s_client: K8sClient,
    app_config: Optional[AppConfig] = None,
) -> WorkloadProvider:
    """Create a workload provider instance by provider type."""
    resolved_type, provider_class = _resolve_workload_provider(provider_type)
    logger.info(f"Creating workload provider: {provider_class.__name__}")

    if resolved_type in (PROVIDER_TYPE_BATCHSANDBOX, PROVIDER_TYPE_AGENT_SANDBOX):
        return provider_class(k8s_client, app_config=app_config)

    return provider_class(k8s_client)
```

创建沙箱`create_sandbox`：

```python
class KubernetesSandboxService(
    K8sDiagnosticsMixin, K8sStartupDiagnosticsMixin, SandboxService, ExtensionService
):
    async def create_sandbox(self, request: CreateSandboxRequest) -> CreateSandboxResponse:
        ensure_metadata_labels(request.metadata)
        ensure_platform_valid(request.platform)
        ensure_timeout_within_limit(
            request.timeout,
            self.app_config.server.max_sandbox_timeout_seconds,
        )
        self._ensure_secure_access_support(request)
        self._ensure_image_auth_support(request)
        self._ensure_idle_policy_support(request)

        sandbox_id = self.generate_sandbox_id()

        created_at = datetime.now(timezone.utc)

        try:
            ensure_volumes_valid(
                request.volumes,
                self.app_config.storage.allowed_host_paths,
            )
            # Delegate provider/pool preflight checks (e.g. poolRef existence and
            # pool-mode field compatibility) before any PVC or CR side effects.
            await asyncio.to_thread(
                self.workload_provider.validate_create_request,
                request,
                self._resolve_namespace(),
            )
            self._ensure_network_policy_support(request)

            context = _build_create_workload_context(
                app_config=self.app_config,
                request=request,
                sandbox_id=sandbox_id,
                created_at=created_at,
                egress_token_factory=generate_egress_token,
                secure_access_token_factory=generate_secure_access_token,
                sandbox_namespace=self._resolve_namespace(),
                tenant_name=tenant.name if tenant is not None else None,
            )

            try:
                workload_info = await asyncio.to_thread(
                    self.workload_provider.create_workload,
                    sandbox_id=sandbox_id,
                    namespace=self._resolve_namespace(),
                    image_spec=request.image,
                    entrypoint=request.entrypoint,
                    env=context.sandbox_env,
                    resource_limits=context.resource_limits,
                    resource_requests=context.resource_requests or None,
                    labels=context.labels,
                    annotations=context.annotations or None,
                    expires_at=context.expires_at,
                    execd_image=self.execd_image,
                    extensions=request.extensions,
                    egress_settings=context.egress_settings,
                    volumes=request.volumes,
                    platform=request.platform,
                )
```

前面是准备工作，具体创建由`workload_provider.create_workload`完成：

###### BatchSandboxProvider

具体的沙箱创建逻辑在`BatchSandboxProvider.create_workload`中：

```python
class BatchSandboxProvider(WorkloadProvider):
    def create_workload(
        self,
        sandbox_id: str,
        namespace: str,
        image_spec: Optional[ImageSpec],
        entrypoint: Optional[List[str]],
        env: Dict[str, str],
        resource_limits: Dict[str, str],
        labels: Dict[str, str],
        expires_at: Optional[datetime],
        execd_image: str,
        extensions: Optional[Dict[str, str]] = None,
        egress_settings: Optional[EgressWorkloadSettings] = None,
        volumes: Optional[List[Volume]] = None,
        platform: Optional[PlatformSpec] = None,
        annotations: Optional[Dict[str, str]] = None,
        resource_requests: Optional[Dict[str, str]] = None,
    ) -> Dict[str, Any]:
        """Create a BatchSandbox in template mode or pool mode."""
        extensions = extensions or {}
        windows_profile = is_windows_profile(platform)

        if self.runtime_class:
            logger.info(f"Using Kubernetes RuntimeClass '{self.runtime_class}' for sandbox {sandbox_id}")

        if extensions.get("poolRef"):
            if platform is not None:
                raise ValueError(
                    "platform is not supported together with extensions.poolRef yet. "
                    "Pool-level platform modeling is not available in this iteration."
                )
            if volumes:
                raise ValueError(
                    "Pool mode does not support volumes. "
                    "Remove 'volumes' from request or use template mode."
                )
            if egress_settings is not None:
                if egress_settings.mode == EGRESS_MODE_FORWARD:
                    raise ValueError(
                        'Pool mode (extensions.poolRef) is not supported when egress.mode = "forward".'
                    )
                raise ValueError(
                    "Pool mode does not support networkPolicy. "
                    "Remove 'networkPolicy' from request or use template mode."
                )
            # 从预热池中领Sandbox
            return self._create_workload_from_pool(
                batchsandbox_name=sandbox_id,
                namespace=namespace,
                labels=labels,
                pool_ref=extensions["poolRef"],
                expires_at=expires_at,
                entrypoint=entrypoint,
                env=env,
                annotations=annotations,
            )

        if image_spec is None:
            raise ValueError("image is required when extensions.poolRef is not set.")
        entrypoint = entrypoint or []

        extra_volumes, extra_mounts, extra_security_context = self._extract_template_pod_extras()
        isolation_enabled = extensions.get(BOOTSTRAP_EXECD_ISOLATION_KEY) == "enable"
        if isolation_enabled:
            self._validate_execd_isolation_template(extra_security_context)

        if windows_profile:
            validate_windows_profile_resource_limits(resource_limits)

        has_egress = egress_settings is not None
        is_forward = egress_settings is not None and egress_settings.mode == EGRESS_MODE_FORWARD
        if is_forward and windows_profile:
            raise ValueError(
                'Windows sandbox profile is not supported when egress.mode = "forward": '
                "it requires privileged mode, NET_ADMIN, and NET_RAW"
            )
        disable_ipv6_for_egress = (
            egress_settings.disable_ipv6 if egress_settings is not None else False
        )
        # 构建InitContainer，负责挂载卷，复制execd二进制文件到Pod级共享卷
        init_container = _build_execd_init_container(
            execd_image,
            self.execd_init_resources,
            disable_ipv6_for_egress=disable_ipv6_for_egress,
        )

        # 构造主容器
        main_container = _build_main_container(
            image_spec=image_spec,
            entrypoint=entrypoint,
            env=main_env,
            resource_limits=resource_limits,
            has_network_policy=has_egress,
            drop_net_raw=is_forward,
            isolation_enabled=isolation_enabled,
            image_pull_policy=self.image_pull_policy,
            resource_requests=resource_requests or None,
        )
      
        containers = [_container_to_dict(main_container)]
        pod_volumes = [
            {
                "name": "opensandbox-bin", # Pod级共享卷
                "emptyDir": {}  # 临时卷
            }
        ]
        if (extensions or {}).get(BOOTSTRAP_EXECD_ISOLATION_KEY) == "enable":
            pod_volumes.append({
                "name": "isolation-upper",
                "emptyDir": {}
            })
        pod_spec = {
            "automountServiceAccountToken": False,
            "initContainers": [_container_to_dict(init_container)],
            "containers": containers,
            "volumes": pod_volumes,
            # A kubelet in-place container restart recreates the container from
            # the image: the writable layer and in-memory state are wiped while
            # the sandbox keeps reporting healthy. Restarting is never a
            # meaningful recovery for a sandbox, so default to Never unless the
            # template explicitly opts into a restartable policy.
            "restartPolicy": self._template_restart_policy() or "Never",
        }

        self._apply_platform_node_selector(pod_spec, platform)

        containers = pod_spec.get("containers", [])
        if self.runtime_class:
            pod_spec["runtimeClassName"] = self.runtime_class # RuntimeClass

        if image_spec.auth:
            secret_name = build_image_pull_secret_name(sandbox_id)
            pod_spec["imagePullSecrets"] = [{"name": secret_name}]

        apply_egress_to_spec(
            containers=containers,
            egress_settings=egress_settings,
            sandbox_id=sandbox_id,
            pod_volumes=pod_spec["volumes"],
            init_containers=pod_spec["initContainers"],
        )

        if volumes:
            apply_volumes_to_pod_spec(pod_spec, volumes)

        spec: Dict[str, Any] = {
            "replicas": 1,
            "template": {
                "metadata": {
                    "labels": labels,
                    "annotations": annotations or {},
                },
                "spec": pod_spec,
            },
        }

        runtime_manifest = {
            "apiVersion": f"{self.group}/{self.version}",
            "kind": "BatchSandbox",
            "metadata": {
                "name": sandbox_id,
                "namespace": namespace,
                "labels": labels,
            },
            "spec": spec,
        }
        if annotations:
            runtime_manifest["metadata"]["annotations"] = annotations

        batchsandbox = self.template_manager.merge_with_runtime_values(runtime_manifest)
        if expires_at is None:
            batchsandbox["spec"].pop("expireTime", None)
        else:
            batchsandbox["spec"]["expireTime"] = expires_at.isoformat()
        self._merge_pod_spec_extras(
            batchsandbox, extra_volumes, extra_mounts, extra_security_context
        )
        merged_spec = batchsandbox.get("spec") or {}
        merged_pod_spec = merged_spec.get("template", {}).get("spec", {})
        ensure_egress_runtime_compatible(
            egress_settings.network_policy if egress_settings is not None else None,
            effective_runtime_class=merged_pod_spec.get("runtimeClassName"),
            egress_required=egress_settings is not None,
        )
        if is_forward:
            if merged_spec.get("poolRef"):
                raise ValueError(
                    'BatchSandbox template cannot set spec.poolRef when egress.mode = "forward"'
                )
            if merged_spec.get("shardPatches"):
                raise ValueError(
                    'BatchSandbox template cannot set spec.shardPatches when egress.mode = "forward"'
                )
            validate_forward_mode_pod_spec(merged_pod_spec)
        if platform is not None and not windows_profile:
            WorkloadProvider.ensure_platform_compatible_with_affinity(merged_pod_spec, platform)

        # 创建BatchSandbox CR
        created = self.k8s_client.create_custom_object(
            group=self.group,
            version=self.version,
            namespace=namespace,
            plural=self.plural,
            body=batchsandbox,
        )

        if image_spec.auth:
            secret = build_image_pull_secret(
                sandbox_id=sandbox_id,
                image_uri=image_spec.uri,
                auth=image_spec.auth,
                owner_uid=created["metadata"]["uid"],
                owner_api_version=f"{self.group}/{self.version}",
                owner_kind="BatchSandbox",
            )
            try:
                self.k8s_client.create_secret(namespace=namespace, body=secret)
                logger.info(f"Created imagePullSecret for sandbox {sandbox_id}")
            except Exception:
                logger.warning(f"Failed to create imagePullSecret for sandbox {sandbox_id}, rolling back BatchSandbox")
                try:
                    self.k8s_client.delete_custom_object(
                        group=self.group,
                        version=self.version,
                        namespace=namespace,
                        plural=self.plural,
                        name=sandbox_id,
                        grace_period_seconds=0,
                        propagation_policy=self._deletion_propagation_policy(batchsandbox),
                    )
                except Exception as del_exc:
                    logger.warning(f"Failed to rollback BatchSandbox {sandbox_id}: {del_exc}")
                raise

        return {
            "name": created["metadata"]["name"],
            "uid": created["metadata"]["uid"],
            "apiVersion": f"{self.group}/{self.version}",
            "kind": "BatchSandbox",
        }

```

从预热池中领Sandbox，以此种方式创建Sandbox。定义好`BatchSandbox`，剩下的交给opensandbox-controller去完成调谐，创建底层资源等。

```python
class BatchSandboxProvider(WorkloadProvider):
    def _create_workload_from_pool(
        self,
        batchsandbox_name: str,
        namespace: str,
        labels: Dict[str, str],
        pool_ref: str,
        expires_at: Optional[datetime],
        entrypoint: Optional[List[str]],
        env: Dict[str, str],
        annotations: Optional[Dict[str, str]] = None,
    ) -> Dict[str, Any]:
        """Create an interactive BatchSandbox task in an existing on-demand Pool."""
        entrypoint = entrypoint or DEFAULT_ENTRYPOINT
        spec: Dict[str, Any] = {
            "replicas": 1,
            "poolRef": pool_ref,
            "taskTemplate": self._build_task_template(
                entrypoint,
                env,
                batchsandbox_name,
            ),
        }
        if expires_at is not None:
            spec["expireTime"] = expires_at.isoformat()
        runtime_manifest = {
            "apiVersion": f"{self.group}/{self.version}",
            "kind": "BatchSandbox",
            "metadata": {
                "name": batchsandbox_name,
                "namespace": namespace,
                "labels": labels,
            },
            "spec": spec,
        }
        if annotations:
            runtime_manifest["metadata"]["annotations"] = annotations

        created = self.k8s_client.create_custom_object(
            group=self.group,
            version=self.version,
            namespace=namespace,
            plural=self.plural,
            body=runtime_manifest,
        )
      
        return {
            "name": created["metadata"]["name"],
            "uid": created["metadata"]["uid"],
            "apiVersion": f"{self.group}/{self.version}",
            "kind": "BatchSandbox",
        }
```

创建沙箱的过程，opensandbox-server负责到构建`BatchSandbox` CR，通过k8s client客户端发送到k8s，剩下的交给opensandbox-controller控制器去完成调谐，创建底层资源等。可参考[OpenSandbox核心组件——opensandbox-controller-manager](https://chirpyli.github.io/sandbox/articles/opensandbox-controller-manager/)

###### AgentSandbox

OpenSandbox支持agent-sandbox作为`workload_provider`。需要注意的是，OpenSandbox中使用agent-sandbox作为`workload_provider`时，不支持预热池，即不支持从`SandboxWarmPool`中申领沙箱，申领沙箱需要`SandboxClaim`，而OpenSandbox中仅支持冷启动模式创建沙箱。如果需要预热池，则需要使用`BatchSandbox`作为`workload_provider`。

```python
class AgentSandboxProvider(WorkloadProvider):
    def create_workload(
        self,
        sandbox_id: str,
        namespace: str,
        image_spec: Optional[ImageSpec],
        entrypoint: Optional[List[str]],
        env: Dict[str, str],
        resource_limits: Dict[str, str],
        labels: Dict[str, str],
        expires_at: Optional[datetime],
        execd_image: str,
        extensions: Optional[Dict[str, str]] = None,
        egress_settings: Optional[EgressWorkloadSettings] = None,
        volumes: Optional[List[Volume]] = None,
        platform: Optional[PlatformSpec] = None,
        annotations: Optional[Dict[str, str]] = None,
        resource_requests: Optional[Dict[str, str]] = None,
    ) -> Dict[str, Any]:
        pod_spec = self._build_pod_spec(
            image_spec=image_spec,
            entrypoint=entrypoint,
            env=env,
            resource_limits=resource_limits,
            execd_image=execd_image,
            egress_settings=egress_settings,
            resource_requests=resource_requests,
            extensions=extensions,
            sandbox_id=sandbox_id,
        )

        if volumes:
            apply_volumes_to_pod_spec(pod_spec, volumes)

        self._apply_platform_node_selector(pod_spec, platform)

        resource_name = self._resource_name(sandbox_id)
        spec = {
            "operatingMode": "Running",
            "service": True,
            "shutdownPolicy": self.shutdown_policy,
            "podTemplate": {
                "metadata": {
                    "labels": labels,
                },
                "spec": pod_spec,
            },
        }
        runtime_manifest = {
            "apiVersion": f"{self.group}/{self.version}",
            "kind": "Sandbox",
            "metadata": {
                "name": resource_name,
                "namespace": namespace,
                "labels": labels,
            },
            "spec": spec,
        }
        if annotations:
            runtime_manifest["metadata"]["annotations"] = annotations

        sandbox = self.template_manager.merge_with_runtime_values(runtime_manifest)
        if expires_at is None:
            sandbox["spec"].pop("shutdownTime", None)
        else:
            sandbox["spec"]["shutdownTime"] = expires_at.isoformat()
        merged_pod_spec = sandbox.get("spec", {}).get("podTemplate", {}).get("spec", {})
        if image_spec.auth:
            # Inject after the template merge: assigning before it would let
            # the runtime override replace template-provided imagePullSecrets.
            merged_pod_spec["imagePullSecrets"] = merge_image_pull_secrets(
                merged_pod_spec.get("imagePullSecrets"),
                build_image_pull_secret_name(sandbox_id),
            )
        ensure_egress_runtime_compatible(
            egress_settings.network_policy if egress_settings is not None else None,
            effective_runtime_class=merged_pod_spec.get("runtimeClassName"),
            egress_required=egress_settings is not None,
        )
        if egress_settings is not None and egress_settings.mode == EGRESS_MODE_FORWARD:
            validate_forward_mode_pod_spec(merged_pod_spec)
        if platform is not None:
            WorkloadProvider.ensure_platform_compatible_with_affinity(merged_pod_spec, platform)

        created = self.k8s_client.create_custom_object(
            group=self.group,
            version=self.version,
            namespace=namespace,
            plural=self.plural,
            body=sandbox,
        )      
```

后续agent-sandbox创建沙箱的具体过程请参考[agent-sandbox核心原理](https://chirpyli.github.io/sandbox/articles/agent-sandbox-core-design/)

###### execd注入机制

需要注意的是kubernetes路径，execd注入机制与docker运行时注入机制不同，但最终运行形态基本一致：两者都会把execd、bootstrap.sh等文件放到`/opt/opensandbox`，再由bootstrap.sh启动用户进程。

| 路径                                       | 注入机制                | 关键点                                                                                                        |
| ------------------------------------------ | ----------------------- | ------------------------------------------------------------------------------------------------------------- |
| Docker运行时                               | server 端命令式文件注入 | 先 `create_container`，再通过 Docker API `put_archive` 把文件写进已创建但尚未启动的容器，最后 `start()` |
| Kubernetes路径（KubernetesSandboxService） | initContainer + 共享卷  | Pod 中声明 `execd-installer` initContainer，把 execd 镜像里的文件复制到 `emptyDir`，主容器挂载该卷后启动  |

<font color=green>`KubernetesSandboxService`模式下，execd注入核心是通过共享卷实现的，即在此种情况下沙箱Sandbox底层负载是Pod，Pod中声明 `execd-installer` initContainer，把 execd 镜像里的文件复制到 `emptyDir`，主容器挂载该卷后启动。所以initContainer写进去的文件，主容器可以直接看到并执行：</font>

```
initContainer 写 /opt/opensandbox/execd
        ↓ 同一个 emptyDir
主容器读 /opt/opensandbox/bootstrap.sh 和 execd
```

**Kubernetes路径：**

- Pod 声明 `opensandbox-bin` 的 `emptyDir`，initContainer 和主容器都挂载到 `/opt/opensandbox`：`batchsandbox_provider.py:440-479`

```python
    def create_workload(
        self,
        sandbox_id: str,
        namespace: str,
        image_spec: Optional[ImageSpec],
        entrypoint: Optional[List[str]],
        env: Dict[str, str],
        resource_limits: Dict[str, str],
        labels: Dict[str, str],
        expires_at: Optional[datetime],
        execd_image: str,
        extensions: Optional[Dict[str, str]] = None,
        egress_settings: Optional[EgressWorkloadSettings] = None,
        volumes: Optional[List[Volume]] = None,
        platform: Optional[PlatformSpec] = None,
        annotations: Optional[Dict[str, str]] = None,
        resource_requests: Optional[Dict[str, str]] = None,
    ) -> Dict[str, Any]:

       containers = [_container_to_dict(main_container)] # 主容器
        pod_volumes = [
            {
                "name": "opensandbox-bin",  # Pod级卷
                "emptyDir": {}   # emptyDir 临时卷
            }
        ]
        if (extensions or {}).get(BOOTSTRAP_EXECD_ISOLATION_KEY) == "enable":
            pod_volumes.append({
                "name": "isolation-upper",
                "emptyDir": {}
            })
        pod_spec = {
            "automountServiceAccountToken": False,
            "initContainers": [_container_to_dict(init_container)],
            "containers": containers,
            "volumes": pod_volumes,   # Pod级卷opensandbox-bin
            "restartPolicy": self._template_restart_policy() or "Never",
        }
```

- initContainer `execd-installer` 使用 `execd_image`，把 `execd`、`bootstrap.sh`、可选的 `bwrap`、`opensandbox-session-gate`、`opensandbox-launcher` 复制到 `/opt/opensandbox`：`provider_common.py:121-168`

```python
def _build_execd_init_container(
    execd_image: str,
    execd_init_resources: Any,
    *,
    disable_ipv6_for_egress: bool = False,
) -> V1Container:
    script = (
        "cp ./execd /opt/opensandbox/execd && "
        "cp ./bootstrap.sh /opt/opensandbox/bootstrap.sh && "
        "chmod +x /opt/opensandbox/execd && "
        "chmod +x /opt/opensandbox/bootstrap.sh && "
        "(cp /usr/local/bin/bwrap /opt/opensandbox/bwrap && "
        "chmod +x /opt/opensandbox/bwrap || true) && "
        "(test ! -e /usr/local/libexec/opensandbox-session-gate || "
        "(cp /usr/local/libexec/opensandbox-session-gate "
        "/opt/opensandbox/opensandbox-session-gate && "
        "chmod 0555 /opt/opensandbox/opensandbox-session-gate)) && "
        "(test ! -e /usr/local/libexec/opensandbox-launcher || "
        "(cp /usr/local/libexec/opensandbox-launcher "
        "/opt/opensandbox/opensandbox-launcher && "
        "chmod 0555 /opt/opensandbox/opensandbox-launcher))"
    )
    security_context = None
    if disable_ipv6_for_egress:
        script, sc_dict = prep_execd_init_for_egress(script)
        security_context = build_security_context_from_dict(sc_dict)

    resources = None
    if execd_init_resources:
        resources = V1ResourceRequirements(
            limits=execd_init_resources.limits,
            requests=execd_init_resources.requests,
        )

    return V1Container(
        name="execd-installer", # 容器名
        image=execd_image,  # execd镜像
        command=["/bin/sh", "-c"], # 执行script脚本
        args=[script],
        volume_mounts=[ # 把 Pod 级 volume opensandbox-bin 挂到 /opt/opensandbox。脚本就在这里把 execd 相关文件复制出来。
            V1VolumeMount(
                name="opensandbox-bin",
                mount_path="/opt/opensandbox",
            )
        ],
        resources=resources,
        security_context=security_context,
    )
```

- 主容器命令是 `/opt/opensandbox/bootstrap.sh + entrypoint`：`provider_common.py:231-239`

```python
def _build_main_container(
    image_spec: ImageSpec,
    entrypoint: list[str],
    env: Dict[str, str],
    resource_limits: Dict[str, str],
    *,
    has_network_policy: bool = False,
    drop_net_raw: bool = False,
    isolation_enabled: bool = False,
    image_pull_policy: Optional[str] = None,
    resource_requests: Optional[Dict[str, str]] = None,
) -> V1Container:
    # 主容器挂载opensandbox-bin
    volume_mounts = [
        V1VolumeMount(
            name="opensandbox-bin",
            mount_path="/opt/opensandbox",
        )
    ]
    # ...
    return V1Container(
        name="sandbox",
        image=image_spec.uri,
        image_pull_policy=image_pull_policy,
        command=["/opt/opensandbox/bootstrap.sh"] + entrypoint, 
        env=env_vars if env_vars else None,
        resources=resources,
        volume_mounts=volume_mounts, # 挂载opensandbox-bin
        security_context=security_context,
    )
```

> `V1Container`：是Kubernetes Python client中的容器定义模型，对应Pod spec里的一个container / initContainer条目。

> Pod里的`Volume`是Pod级别定义的，但不会自动出现在所有容器中；只有声明了对应`volumeMounts`的容器才能挂载并共享它。

##### FastSandboxService

把OpenSandbox的统一Sandbox API翻译成fast-sandbox FastPath v2 gRPC操作，并通过Kubernetes CR informer把异步收敛后的运行状态反向映射回 OpenSandbox。

```mermaid
flowchart TB
    Client["OpenSandbox API Client"]

    subgraph APILayer["API 层"]
        Routes["/sandboxes<br/>/networkpolicy<br/>/credential-vault<br/>/snapshots"]
        Composite["CompositeSandboxService<br/>后端路由"]
    end

    subgraph FSB["fast_sandbox 后端"]
        Service["FastSandboxService<br/>生命周期编排"]
        Mapping["create_mapping.py<br/>Request → FastPath pb2"]
        CRReader["cr_reader.py<br/>Sandbox CR informer 读取"]
        CRMap["cr_mapping.py<br/>CR → Sandbox"]
        StatusMap["status_mapping.py<br/>SandboxInfo → 公共状态"]
        Endpoint["endpoint.py<br/>wildcard / HMAC 签名路由"]
        Policy["network_policy.py<br/>policy_relay.py"]
        Vault["vault.py<br/>Credential Vault relay"]
        Snapshot["snapshot_runtime.py<br/>异步快照"]
        Auth["auth.py<br/>ServiceAccount TokenRequest"]
        FPClient["fastpath_client.py<br/>同步 gRPC client"]
        Generated["generated/<br/>fastpath_pb2 / grpc stub"]
    end

    subgraph External["外部运行时"]
        FastPath["FastPath v2 gRPC<br/>fast-sandbox-fastpath:9090"]
        SandboxCR["K8s CR<br/>sandbox.fast.io/v1alpha2"]
        Fastlet["Fastlet / microVM"]
        Egress["egress handler<br/>/policy/{uid}<br/>/vault/{uid}"]
    end

    Client --> Routes --> Composite

    Composite -->|"templateId 或 fsb snapshot"| Service
    Composite -->|"其他请求"| K8SBackend["KubernetesSandboxService"]

    Service --> Mapping
    Service --> FPClient
    Service --> CRReader
    Service --> Endpoint
    Service --> Policy
    Service --> Vault
    Service --> Snapshot

    Auth --> FPClient
    FPClient --> Generated
    Generated --> FastPath

    FastPath --> SandboxCR
    FastPath --> Fastlet
    FastPath -->|"InvokeHandlerAction"| Fastlet
    Fastlet --> Egress

    SandboxCR --> CRReader --> CRMap --> StatusMap --> Service

    classDef core fill:#E8F0FE,stroke:#1A73E8;
    classDef ext fill:#F3E8FD,stroke:#9334E6;
    class Service,Mapping,CRReader,CRMap,StatusMap,FPClient,Policy,Vault,Snapshot core;
    class FastPath,SandboxCR,Fastlet,Egress ext;

```

创建沙箱：

```python
class FastSandboxService(SandboxService, ExtensionService):
    async def create_sandbox(self, request: CreateSandboxRequest) -> CreateSandboxResponse:
        """Create a sandbox through FastPath v2; returns accepted Pending when
        durable intent exists but the data plane is not ready yet.

        The FastPath calls are synchronous gRPC, so the whole workflow runs
        in a worker thread to keep the event loop responsive.
        """
        ensure_timeout_within_limit(
            request.timeout,
            self._app_config.server.max_sandbox_timeout_seconds,
        )
        return await asyncio.to_thread(self._create_sandbox_sync, request)

    def _create_sandbox_sync(self, request: CreateSandboxRequest) -> CreateSandboxResponse:
        try:
            rpc_started = time.perf_counter()
            timeout_ms = int(self._k8s.fastpath_wait_ready_seconds * 1000)      
            if rootfs_request is not None:
                response = self._fastpath.create_rootfs_sandbox(rootfs_request, wait_timeout_millis=timeout_ms)
            else:
                response = self._fastpath.create_sandbox(create_request, wait_timeout_millis=timeout_ms)      

```

发送创建沙箱gRPC请求到fast-sandbox-controller：

```python
class FastPathClient:
    def create_sandbox(
        self,
        request: fastpath_pb2.CreateSandboxRequest,
        *,
        wait_timeout_millis: Optional[int] = None,
    ) -> fastpath_pb2.CreateSandboxResponse:
        """Create a sandbox through FastPath v2 (CRD-first, idempotent by request_id)."""
        deadline = (
            self._rpc_timeout(wait_timeout_millis)
            if wait_timeout_millis is not None
            else self._timeout_seconds
        )
        return self._call(lambda: self._require_stub().CreateSandbox(request, timeout=deadline))

```