---
title: OpenSandbox Docker运行时工作原理
slug: opensandbox-runtime-docker
description: DockerService是OpenSandbox的Docker单主机运行时实现。它把统一的SandboxService语义翻译成Docker API操作：创建容器、注入execd、分配端口、接egress sidecar、管理卷、做快照、pause/resume、续期、诊断等。
category: opensandbox
order: 110
draft: false
---

# OpenSandbox Docker运行时工作原理

## Docker运行时实现原理

`DockerService`是OpenSandbox的Docker单主机运行时实现。它把统一的`SandboxService`语义翻译成Docker API操作：创建容器、注入execd、分配端口、接egress sidecar、管理卷、做快照、pause/resume、续期、诊断等。

这里我们分析其核心实现，沙箱是如何抽象的，沙箱是如何被创建，暂停，恢复的，当然沙箱的操作不止这些，我们先分析其核心路径。

### 沙箱是如何抽象的

在Docker运行时下，沙箱Sandbox是一个由Docker容器、label、metadata文件、可选sidecar、卷和过期定时器共同组成的逻辑资源。
```mermaid
flowchart TB
  API["Sandbox API 模型<br/>api/schema.py"] --> SVC["SandboxService 抽象接口<br/>services/sandbox_service.py"]
  SVC --> DOCKER["DockerSandboxService<br/>Docker runtime 适配器"]
  DOCKER --> LOGICAL["逻辑 Sandbox<br/>主容器 + label + metadata + 辅助资源"]

  LOGICAL --> C["主容器<br/>用户镜像 + execd/bootstrap"]
  LOGICAL --> L["labels<br/>身份、创建时间、过期时间、平台、快照"]
  LOGICAL --> M["JSON metadata 文件<br/>metadata patch / expiration / transition"]
  LOGICAL --> E["egress sidecar<br/>可选"]
  LOGICAL --> V["volumes / OSSFS<br/>可选"]
  LOGICAL --> T["expiration timer<br/>进程内定时器"]

```
沙箱在代码中是如何被定义的呢？
```python
class Sandbox(BaseModel):
    """
    Runtime execution environment provisioned from a container image.

    This is the complete representation of the sandbox resource.
    """
    id: str = Field(..., description="Unique sandbox identifier")  # 沙箱身份，沙箱ID
    image: Optional[ImageSpec] = Field(None, description="Container image specification used to provision this sandbox") # 镜像
    snapshot_id: Optional[str] = Field(
        None,
        description="Snapshot identifier used to restore this sandbox",
    )  # 快照ID，可选
    platform: Optional[PlatformSpec] = Field(
        None,
        description=(
            "Platform constraint echoed from request or workload template. "
            "Null when no scheduling constraint is provided."
        ),
    )
    status: SandboxStatus = Field(..., description="Current lifecycle status and detailed state information") # 沙箱状态
    metadata: Optional[Dict[str, str]] = Field(None, description="Custom metadata from creation request") # 元信息
    extensions: Optional[Dict[str, str]] = Field(
        None,
        description="Opaque extension data restored from provider-specific storage",
    )
    allocation: Optional[AllocationSummary] = Field(
        None,
        description=(
            "Current runtime-confirmed pool allocation summary. Omitted unless the runtime confirms "
            "an active pool allocation; it is not a request echo, allocation history, readiness signal, "
            "or Kubernetes introspection result."
        ),
    )
    entrypoint: Optional[List[str]] = Field(None, description="The command to execute as the sandbox's entry process")
    expires_at: Optional[datetime] = Field(
        None,
        description="Timestamp when sandbox will auto-terminate. Null when manual cleanup is enabled.",
    ) # 沙箱过期时间
    created_at: datetime = Field(...,  description="Sandbox creation timestamp")  # 沙箱创建时间

    model_config = ConfigDict(
        alias_generator=to_camel,
        populate_by_name=True,
    )
```
当然上面的沙箱对象并不是沙箱的全貌。实际由以下部分组成：
| 组成 | 作用 |
| --- | --- |
| 主容器 | 真正运行用户负载，名称通常是 `sandbox-{sandbox_id}` |
| `opensandbox.io/id` label | Sandbox 身份标识 |
| 系统 labels | `created-at`、`expires-at`、`platform`、`snapshot-id`、`extensions` 等 |
| metadata JSON 文件 | 保存运行期可变的 metadata、expiration override、transition |
| egress sidecar | 可选，负责网络策略 |
| volumes / OSSFS | 可选，负责挂载 |
| expiration timer | server 进程内定时器，负责到期删除 |
| execd/bootstrap/bwrap | server 注入到容器内的执行环境 |



我们具体创建一个沙箱：
```sh
osb sandbox create \
  --image python:3.12 \
  --timeout 120m \
  --entrypoint sleep \
  --entrypoint 3600 \
  -o json
retrying GET http://192.168.232.128:41598/proxy/44772/ping: attempt=2 cause=pre_send status=None backoff=0.500s request_id=None
{
  "id": "f0b4f5eb-3eea-4baa-8798-c3e8650306a1",
  "status": "created",
  "timeout": "2:00:00",
  "image": "python:3.12"
}
postgres@slpc:~/works/opensource/OpenSandbox/server/opensandbox_server/services$ osb sandbox list
                                                          Sandboxes                                                           
╭──────────────────────────────────────┬───────────┬─────────────┬─────────────────────────────┬─────────────────────────────╮
│ ID                                   │ STATUS    │ IMAGE       │ CREATED_AT                  │ EXPIRES_AT                  │
├──────────────────────────────────────┼───────────┼─────────────┼─────────────────────────────┼─────────────────────────────┤
│ f0b4f5eb-3eea-4baa-8798-c3e8650306a1 │ ● Running │ python:3.12 │ 2026-12-01T06:54:46.295789Z │ 2026-12-01T08:54:46.295789Z │
╰──────────────────────────────────────┴───────────┴─────────────┴─────────────────────────────┴─────────────────────────────╯

# 查看容器，主容器名称sandbox-{sandbox_id} 
# 沙箱sandbox-f0b4f5eb-3eea-4baa-8798-c3e8650306a1
postgres@slpc:~/works/opensource/OpenSandbox/server/opensandbox_server/services$ docker ps
CONTAINER ID   IMAGE         COMMAND                  CREATED          STATUS          PORTS                                                               NAMES
b836f1359a0b   python:3.12   "/opt/opensandbox/bo…"   13 seconds ago   Up 12 seconds   192.168.232.128:49623->8080/tcp, 192.168.232.128:41598->44772/tcp   sandbox-f0b4f5eb-3eea-4baa-8798-c3e8650306a1

# 容器内运行execd进程
postgres@slpc:~/works/opensource/OpenSandbox/server/opensandbox_server/services$docker exec -it -u root  sandbox-f0b4f5eb-3eea-4baa-8798-c3e8650306a1 ps
  PID TTY          TIME CMD
    1 ?        00:00:02 execd   # execd进程
   23 ?        00:00:00 sleep
   24 ?        00:00:00 ps
```
#### 主容器

真正运行用户负载，容器名：`sandbox-{sandbox_id}`

创建沙箱时会创建主容器：
```python
class DockerContainerOpsMixin:
   def _create_and_start_container(
        self,
        sandbox_id: str,  # 沙箱ID
        image_uri: str,   # 镜像地址
        bootstrap_command: list[str],
        labels: dict[str, str],
        environment: list[str],
        host_config_kwargs: Dict[str, Any],
        exposed_ports: Optional[list[str]],
        platform: Optional[PlatformSpec],
        unconfine_system_paths: bool = False,
    ):
        requested_windows_platform = is_windows_platform(platform)
        bootstrap_command = normalize_bootstrap_command(
            bootstrap_command,
            requested_windows_platform,
        )
        docker_platform = resolve_docker_platform(platform)

        host_config = self.docker_client.api.create_host_config(**host_config_kwargs)
        if unconfine_system_paths:
            host_config["MaskedPaths"] = []
            host_config["ReadonlyPaths"] = []
        container = None
        container_id: Optional[str] = None
        try:
            labels = self._mask_inherited_system_labels(image_uri, labels, sandbox_id)
            with self._docker_operation("create sandbox container", sandbox_id):
                container_kwargs = {
                    "image": image_uri,
                    "command": bootstrap_command,
                    "ports": (
                        [normalize_container_port_spec(p) for p in exposed_ports]
                        if exposed_ports
                        else None
                    ),
                    "name": f"sandbox-{sandbox_id}",  # 容器名
                    "environment": environment,
                    "labels": labels,
                    "host_config": host_config,
                }
                if not requested_windows_platform:
                    container_kwargs["entrypoint"] = [BOOTSTRAP_PATH]
                if docker_platform is not None:
                    container_kwargs["platform"] = docker_platform

                response = self.docker_client.api.create_container(**container_kwargs) # 创建主容器，name: "sandbox-{sandbox_id}"
                # 
            container_id = response.get("Id")
            if not container_id:
                raise HTTPException(
                    status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                    detail={
                        "code": SandboxErrorCodes.CONTAINER_START_FAILED,
                        "message": "Docker did not return a container ID.",
                    },
                )
            container = self.docker_client.containers.get(container_id)
            runtime_platform = self._resolve_platform_for_container(
                container,
                labels,
                include_runtime_metadata=True,
            )
            if requested_windows_platform:
              # 省略...
            else:
                self._prepare_sandbox_runtime(container, sandbox_id, runtime_platform) # 运行时注入execd
            with self._docker_operation("start sandbox container", sandbox_id):
                container.start()  # 启动容器
            return container

```


#### 沙箱身份

沙箱由唯一ID标识
```python
class DockerSandboxService(DockerDiagnosticsMixin, DockerRuntimeMixin, DockerVolumesMixin, DockerNetworkingMixin, DockerContainerOpsMixin, OSSFSMixin, SandboxService, ExtensionService):  
    def _prepare_creation_context(
        self,
        request: CreateSandboxRequest,
    ) -> tuple[str, datetime, Optional[datetime]]:
        sandbox_id = self.generate_sandbox_id()  # 生成沙箱ID
        created_at = datetime.now(timezone.utc)
        expires_at = None
        if request.timeout is not None:
            expires_at = calculate_expiration_or_raise(created_at, request.timeout)
        return sandbox_id, created_at, expires_at
```
`SandboxService`中定义了沙箱身份生成方法。
```python
class SandboxService(ABC):
    @staticmethod
    def generate_sandbox_id() -> str:
        """Generate a unique RFC4122 UUID4 sandbox identifier (with hyphens)."""
        return str(uuid4())
```

查看标签：
```sh
postgres@slpc:~/works/opensource/OpenSandbox/server/opensandbox_server/services$ docker inspect sandbox-f0b4f5eb-3eea-4baa-8798-c3e8650306a1 --format '{{json .Config.Labels}}' | jq
{
  "opensandbox.io/created-at": "2026-12-01T06:54:46.295789+00:00",
  "opensandbox.io/embedding-proxy-port": "41598",
  "opensandbox.io/expires-at": "2026-12-01T08:54:46.295789+00:00",
  "opensandbox.io/http-port": "49623",
  "opensandbox.io/id": "f0b4f5eb-3eea-4baa-8798-c3e8650306a1",
  "opensandbox.io/metadata-keys": "[]"
}

```

### 创建沙箱create_sandbox
理解创建沙箱的过程最为关键。核心步骤包括：
- 生成SandboxID
- 准备镜像、资源限制、卷、OSSFS等各项准备工作
- 判断是否需要egress sidecar
- 创建主容器
- 注入execd
- 启动主容器
- 注册过期timer

```mermaid
flowchart TD
  A["CreateSandboxRequest"] --> B["解析镜像/快照<br/>resolve_sandbox_image_from_request"]
  B --> C["校验入口 / metadata / platform / timeout<br/>secureAccess / networkPolicy"]
  C --> D["准备资源限制<br/>校验卷定义与网络存在"]
  D --> E["拆分 env<br/>生成 sandbox_id / created_at / expires_at"]
  E --> F["线程内校验卷（可能创建卷）<br/>调用 _provision_sandbox"]
  F --> G["构建 labels / environment<br/>解析镜像鉴权"]
  G --> H["准备卷：OSSFS + volume binds"]
  H --> I{"attach_egress?<br/>networkPolicy 或 forward"}
  I -->|是| J["runtime volume + token + sidecar<br/>分配 44772/8080/18080<br/>主容器共享 sidecar 网络"]
  I -->|否| K["分配 44772/8080<br/>主容器发布端口"]
  J --> L["合并 binds<br/>按需放开 bwrap 隔离权限"]
  K --> L
  L --> M["创建主容器"]
  M --> N["注入 execd / bootstrap<br/>bwrap / session gate / launcher"]
  N --> O["启动主容器<br/>普通端口冲突时重新分配并重试"]
  O --> P["status = Running<br/>注册 expiration timer"]
  P --> Q["返回 CreateSandboxResponse"]
  F -.->|异常| R["清理 sidecar / 卷 / OSSFS → re-raise"]
  J -.->|异常| R
  O -.->|异常| R
```

```python
class DockerSandboxService(DockerDiagnosticsMixin, DockerRuntimeMixin, DockerVolumesMixin, DockerNetworkingMixin, DockerContainerOpsMixin, OSSFSMixin, SandboxService, ExtensionService):
   # 创建沙箱，实际创建由
   async def create_sandbox(self, request: CreateSandboxRequest) -> CreateSandboxResponse:
        request = await resolve_sandbox_image_from_request(request)
        ensure_entrypoint(request.entrypoint or [])
        ensure_metadata_labels(request.metadata)
        ensure_platform_valid(request.platform)
        ensure_timeout_within_limit(
            request.timeout,
            self.app_config.server.max_sandbox_timeout_seconds,
        )
        self._ensure_secure_access_support(request)
        self._ensure_network_policy_support(request)
        resource_limits = self._prepare_resource_limits(request)
        self._validate_volume_definitions(request)
        # Docker API calls block; keep them off the event loop.
        await asyncio.to_thread(self._validate_network_exists)

        try:
            sandbox_env, egress_env = split_egress_env(request.env)

        # 生成沙箱ID等
        sandbox_id, created_at, expires_at = self._prepare_creation_context(request)
        loop = asyncio.get_running_loop()
        future: asyncio.Future[CreateSandboxResponse] = loop.create_future()

        def _run() -> None:
            auto_created_volumes: list[str] = []
            try:
                # Volume validation calls the Docker API and may create
                # volumes, so it runs here, off the event loop, where a failed
                # create removes them below.
                pvc_inspect_cache, auto_created_volumes = self._validate_volumes(request)
                # 具体的沙箱创建过程，前面是各项准备工作
                result = self._provision_sandbox(
                    sandbox_id, request, created_at, expires_at, resource_limits,
                    pvc_inspect_cache, auto_created_volumes,
                    sandbox_env=sandbox_env, egress_env=egress_env,
                )
                loop.call_soon_threadsafe(future.set_result, result)

        Thread(target=_run, daemon=True).start()
        try:
            return await future
```
具体沙箱创建过程由函数`_provision_sandbox`完成。
```python
class DockerSandboxService:  # 省略 mixin 列表
    def _provision_sandbox(self, sandbox_id, request, created_at, expires_at, resource_limits,
                           pvc_inspect_cache=None, auto_created_volumes=None,
                           sandbox_env=None, egress_env=None) -> CreateSandboxResponse:
        # 1. env / labels：普通 env 给主容器，egress env 给 sidecar；身份与 TTL 写入 labels
        if sandbox_env is None and egress_env is None:
            sandbox_env, egress_env = split_egress_env(request.env)
        labels, environment = self._build_labels_and_env(
            sandbox_id, request.model_copy(update={"env": sandbox_env or None}), expires_at
        )
        labels[SANDBOX_CREATED_AT_LABEL] = created_at.isoformat()
        if auto_created_volumes:
            labels[SANDBOX_MANAGED_VOLUMES_LABEL] = json.dumps(
                auto_created_volumes, separators=(",", ":")
            )

        # 2. 镜像与资源：解析鉴权，取出资源限制
        image_uri, _ = self._resolve_image_auth(request, sandbox_id)
        mem_limit, nano_cpus, gpu_count, disk_quota = resource_limits

        # 3. 卷：先准备 OSSFS，再构建普通 binds
        ossfs_mount_keys = self._prepare_ossfs_mounts(request.volumes)
        if ossfs_mount_keys:
            labels[SANDBOX_OSSFS_MOUNTS_LABEL] = json.dumps(
                ossfs_mount_keys, separators=(",", ":")
            )
        volume_binds = self._build_volume_binds(request.volumes, pvc_inspect_cache)

        # 4. 网络：egress 由 sidecar 发布端口，否则主容器直接发布
        forward_mode = is_egress_forward_mode(self.app_config.egress)
        attach_egress = bool(request.network_policy) or forward_mode
        if egress_env and not attach_egress:
            egress_env = {}
        exposed_ports = ["44772", "8080"]

        def allocate(ports):
            return allocate_port_bindings(
                ports,
                min_port=self.app_config.docker.port_range_min,
                max_port=self.app_config.docker.port_range_max,
                publish_host=self.app_config.docker.publish_host,
            )

        def set_port_labels(bindings):
            for label, port in (
                (SANDBOX_EMBEDDING_PROXY_PORT_LABEL, "44772"),
                (SANDBOX_HTTP_PORT_LABEL, "8080"),
            ):
                labels[label] = str(bindings[port][1])

        sidecar_container = None
        runtime_volume_name = None
        port_bindings = {}
        try:
            if attach_egress:
                # egress 路径：runtime volume + token + sidecar，主容器共享 sidecar 网络
                # NET_ADMIN 仅 sidecar 保留；forward 模式再去掉 NET_RAW
                runtime_volume_name = f"opensandbox-runtime-{sandbox_id}"
                auto_created_volumes = [*(auto_created_volumes or []), runtime_volume_name]
                egress_token = generate_egress_token()
                labels.update({
                    SANDBOX_MANAGED_VOLUMES_LABEL: json.dumps(auto_created_volumes, separators=(",", ":")),
                    SANDBOX_EGRESS_AUTH_TOKEN_METADATA_KEY: egress_token,
                })
                port_bindings = allocate([*exposed_ports, "18080"])
                sidecar_container = self._start_egress_sidecar(
                    sandbox_id=sandbox_id,
                    network_policy=request.network_policy,
                    egress_token=egress_token,
                    host_execd_port=port_bindings["44772"][1],
                    host_http_port=port_bindings["8080"][1],
                    extra_port_bindings={
                        port: binding for port, binding in port_bindings.items()
                        if port not in {"44772", "8080"}
                    },
                    runtime_volume_name=runtime_volume_name,
                    extra_env=egress_env or None,
                )
                network_mode = f"container:{sidecar_container.id}"
            else:
                # 非 egress 路径：主容器直接发布 44772/8080
                port_bindings = allocate(exposed_ports)
                network_mode = self.network_mode
            set_port_labels(port_bindings)
            host_config_kwargs = self._base_host_config_kwargs(
                mem_limit, nano_cpus, network_mode,
                gpu_count=gpu_count, disk_quota=disk_quota,
            )
            if not attach_egress:
                host_config_kwargs["port_bindings"] = normalize_port_bindings(port_bindings)
            container_exposed_ports = None if attach_egress else exposed_ports

            # 5. binds：runtime volume 挂载 + 请求卷 + 配置级 binds
            if runtime_volume_name and not self._has_volume_at(request, OPENSANDBOX_RUNTIME_MOUNT_PATH):
                volume_binds.append(f"{runtime_volume_name}:{OPENSANDBOX_RUNTIME_MOUNT_PATH}:rw")
            all_binds = [*(self.app_config.docker.sandbox_binds or []), *volume_binds]
            if all_binds:
                host_config_kwargs["binds"] = all_binds

            # 6. bwrap isolation：按需放开 AppArmor/seccomp，补充 CAP_SYS_ADMIN 与 tmpfs
            isolation_requested = (request.extensions or {}).get(BOOTSTRAP_EXECD_ISOLATION_KEY) == "enable"
            if isolation_requested:
                host_config_kwargs["cap_add"] = sorted(
                    set(host_config_kwargs.get("cap_add") or []) | {"SYS_ADMIN"}
                )
                security_opt = [
                    option for option in host_config_kwargs.get("security_opt", [])
                    if not option.startswith(("apparmor=", "seccomp="))
                ]
                host_config_kwargs["security_opt"] = [
                    *security_opt, "apparmor=unconfined", "seccomp=unconfined"
                ]
                host_config_kwargs.setdefault("tmpfs", {})[ISOLATION_UPPER_MOUNT_PATH] = ""

            # 7. 创建并启动主容器；普通端口冲突时重新分配并重试
            for attempt in range(MAX_PORT_PUBLISH_ATTEMPTS):
                try:
                    created_container = self._create_and_start_container(
                        sandbox_id, image_uri, request.entrypoint, labels,
                        environment, host_config_kwargs, container_exposed_ports,
                        request.platform, unconfine_system_paths=isolation_requested,
                    )
                    break
                except Exception as exc:
                    if attach_egress or attempt + 1 == MAX_PORT_PUBLISH_ATTEMPTS or not is_port_publish_error(exc):
                        raise
                    release_port_bindings(port_bindings)
                    port_bindings = allocate(exposed_ports)
                    host_config_kwargs["port_bindings"] = normalize_port_bindings(port_bindings)
                    set_port_labels(port_bindings)
        except Exception:
            # 8. 失败清理 sidecar / OSSFS / 自动创建的卷
            if sidecar_container is not None:
                sidecar_container.remove(force=True)
            self._release_ossfs_mounts(ossfs_mount_keys)
            self._cleanup_managed_volumes(sandbox_id, auto_created_volumes or [])
            raise
        finally:
            if port_bindings:
                release_port_bindings(port_bindings)

        # 9. 容器已运行：注册过期定时器并返回响应
        if expires_at is not None:
            self._schedule_expiration(sandbox_id, expires_at)
        return CreateSandboxResponse(
            id=sandbox_id,
            status=SandboxStatus(
                state="Running", reason="CONTAINER_RUNNING",
                message="Sandbox container started successfully.", last_transition_at=created_at,
            ),
            metadata=request.metadata,
            extensions=extract_extensions_from_mapping(labels),
            platform=self._resolve_platform_for_container(created_container, labels) or request.platform,
            expiresAt=expires_at, createdAt=created_at, entrypoint=request.entrypoint,
        )
```



### 暂停沙箱pause_sandbox
暂停沙箱的核心是调用`container.pause()`方法，暂停沙箱主容器以及egress sidecar。

`Docker Engine API`提供了专门的端点来暂停容器：
- 暂停容器：`POST /containers/{id}/pause`
- 恢复容器：`POST /containers/{id}/unpause`

Docker的`pause/unpause`是cgroups freezer式冻结/解冻，不是checkpoint/restore，不会把内存持久化到磁盘；容器进程仍在，只是被冻结，不再获得CPU时间片执行，unpause后继续运行。

```python
class DockerSandboxService(DockerDiagnosticsMixin, DockerRuntimeMixin, DockerVolumesMixin, DockerNetworkingMixin, DockerContainerOpsMixin, OSSFSMixin, SandboxService, ExtensionService):
    def pause_sandbox(self, sandbox_id: str) -> None: # 暂停指定沙箱ID的沙箱
        with self._sandbox_lifecycle_lock(sandbox_id):
            self._pause_sandbox_locked(sandbox_id)

    def _pause_sandbox_locked(self, sandbox_id: str) -> None:
        container = self._get_container_by_sandbox_id(sandbox_id)
        state = container.attrs.get("State", {})
        # 如果沙箱不是运行状态，或者已经暂停，则抛出异常，无需进行暂停操作
        if not state.get("Running", False) or state.get("Paused", False):
            raise HTTPException(
                status_code=status.HTTP_409_CONFLICT,
                detail={
                    "code": SandboxErrorCodes.SANDBOX_NOT_RUNNING,
                    "message": "Sandbox is not in a running state.",
                },
            )

        labels = container.attrs.get("Config", {}).get("Labels") or {}
        egress_expected = bool(labels.get(SANDBOX_EGRESS_AUTH_TOKEN_METADATA_KEY))
        try:
            # 根据沙箱ID查找 egress sidecar， 暂停沙箱时，不仅要暂停主容器，还要暂停egress sidecar
            with self._docker_operation("query egress sidecar", sandbox_id):
                sidecars = self._get_egress_sidecars(sandbox_id)
        except DockerException as exc:
            raise HTTPException(
                status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                detail={
                    "code": SandboxErrorCodes.SANDBOX_PAUSE_FAILED,
                    "message": f"Failed to query egress sidecar: {str(exc)}",
                },
            ) from exc

        try:
            with self._docker_operation("pause sandbox container", sandbox_id):
                container.pause()  # 暂停沙箱主容器
        except DockerException as exc:
            self._raise_if_lifecycle_race(sandbox_id, exc, "pause")
            raise HTTPException(
                status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                detail={
                    "code": SandboxErrorCodes.SANDBOX_PAUSE_FAILED,
                    "message": f"Failed to pause sandbox container: {str(exc)}",
                },
            ) from exc
        self._persist_transition(sandbox_id, "Paused")

        if egress_expected and not sidecars:
            raise HTTPException(
                status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                detail={
                    "code": SandboxErrorCodes.SANDBOX_PAUSE_FAILED,
                    "message": (
                        "Sandbox container was paused, but the expected egress sidecar was not found."
                    ),
                },
            )

        paused_sidecars: list[Any] = []
        try:
            for sidecar in sidecars:
                sidecar_state = sidecar.attrs.get("State", {})
                if sidecar_state.get("Paused", False):
                    continue
                if not sidecar_state.get("Running", False):
                    raise DockerException(
                        f"Egress sidecar {sidecar.id} is not in a running state."
                    )
                with self._docker_operation("pause egress sidecar", sandbox_id):
                    sidecar.pause()  # 暂停egress sidecar
                paused_sidecars.append(sidecar)
```

### 恢复沙箱resume_sandbox
恢复与暂停相反，恢复沙箱egress sidecar以及主容器。
```python
   def resume_sandbox(self, sandbox_id: str) -> None:
        with self._sandbox_lifecycle_lock(sandbox_id):
            self._resume_sandbox_locked(sandbox_id)

    def _resume_sandbox_locked(self, sandbox_id: str) -> None:
        container = self._get_container_by_sandbox_id(sandbox_id)
        state = container.attrs.get("State", {})
        if not state.get("Paused", False):
            raise HTTPException(
                status_code=status.HTTP_409_CONFLICT,
                detail={
                    "code": SandboxErrorCodes.SANDBOX_NOT_PAUSED,
                    "message": "Sandbox is not in a paused state.",
                },
            )

        labels = container.attrs.get("Config", {}).get("Labels") or {}
        egress_expected = bool(labels.get(SANDBOX_EGRESS_AUTH_TOKEN_METADATA_KEY))
        try:
            with self._docker_operation("query egress sidecar", sandbox_id):
                sidecars = self._get_egress_sidecars(sandbox_id)
        except DockerException as exc:
            raise HTTPException(
                status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                detail={
                    "code": SandboxErrorCodes.SANDBOX_RESUME_FAILED,
                    "message": f"Failed to query egress sidecar: {str(exc)}",
                },
            ) from exc

        if egress_expected and not sidecars:
            raise HTTPException(
                status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                detail={
                    "code": SandboxErrorCodes.SANDBOX_RESUME_FAILED,
                    "message": "The expected egress sidecar was not found; sandbox remains paused.",
                },
            )

        resumed_sidecars: list[Any] = []
        resuming_main = False
        try:
            for sidecar in sidecars:
                sidecar_state = sidecar.attrs.get("State", {})
                if not sidecar_state.get("Paused", False):
                    if sidecar_state.get("Running", False):
                        continue
                    raise DockerException(
                        f"Egress sidecar {sidecar.id} is not in a paused state."
                    )
                with self._docker_operation("resume egress sidecar", sandbox_id):
                    sidecar.unpause()  # 恢复egress sidecar
                resumed_sidecars.append(sidecar)

            resuming_main = True
            with self._docker_operation("resume sandbox container", sandbox_id):
                container.unpause() # 恢复沙箱主容器
```

### execd注入机制
需要将execd注入到沙箱主容器中，才能使用沙箱内代码执行等相关API功能，本质是在主容器内运行execd服务进程。

注入时机：创建主容器之后，启动主容器之前。
```
1. create main container
2. inject execd / bootstrap / optional artifacts
3. start main container
```

核心原理：把execd image当作一个artifact carrier（制品载体），用临时cache container从中提取 execd、bootstrap.sh、bwrap、session gate、launcher等文件，按platform缓存在内存中，再通过 Docker archive API注入sandbox主容器。

```python
class DockerRuntimeMixin:
    def _prepare_sandbox_runtime(
        self,
        container,
        sandbox_id: str,
        platform: Optional[PlatformSpec] = None,
    ) -> None:
        self._copy_execd_to_container(container, sandbox_id, platform) # 注入execd
        self._install_bootstrap_script(container, sandbox_id, platform)
        self._copy_bwrap_to_container(container, sandbox_id, platform)
        self._copy_session_gate_to_container(container, sandbox_id, platform)
        self._copy_launcher_to_container(container, sandbox_id, platform)

    def _copy_execd_to_container(
        self,
        container,
        sandbox_id: str,
        platform: Optional[PlatformSpec] = None,
    ) -> None:
        archive = self._fetch_execd_archive(platform) # 提取execd archive
        target_parent = posixpath.dirname(EXECED_INSTALL_PATH.rstrip("/")) or "/"
        self._ensure_directory(container, target_parent, sandbox_id)
        try:
            with self._docker_operation("copy execd archive to sandbox", sandbox_id):
                container.put_archive(path=target_parent, data=archive)  # 注入execd

    def _fetch_execd_archive(self, platform: Optional[PlatformSpec] = None) -> bytes:
        """按 effective target platform 获取（并 memoize）execd archive。"""
        cache_key = self._normalize_platform_key(platform)
        if cache_key in self._execd_archive_cache:
            return self._execd_archive_cache[cache_key]

        with self._execd_archive_lock:
            # Double-check locking to ensure only one thread initializes the cache
            if cache_key in self._execd_archive_cache:
                return self._execd_archive_cache[cache_key]

            container = None
            docker_platform = None
            if platform is not None:
                docker_platform = f"{platform.os}/{platform.arch}"
            try:
                self._ensure_image_available(
                    self.execd_image,
                    auth_config=None,
                    sandbox_id=f"execd-cache:{cache_key}",
                    platform=platform,
                )

                with self._docker_operation("execd cache create container", "execd-cache"):
                    create_kwargs: dict[str, Any] = {
                        "image": self.execd_image,
                        "command": ["tail", "-f", "/dev/null"],
                        "name": f"sandbox-execd-{uuid4()}",
                        "detach": True,
                        "auto_remove": False,
                        # Pass the configured network mode explicitly. Without it the Docker
                        # API falls back to `bridge`, which fails on hosts where netavark
                        # cannot apply its ruleset (e.g. rootless podman in WSL2) even when
                        # the sandbox itself is configured for a working mode like `pasta`.
                        "network_mode": self.network_mode,
                    }
                    # Honor the same [docker] security profiles and [secure_runtime] OCI
                    # runtime as sandbox containers. Without this, a host whose default
                    # seccomp/AppArmor profile blocks the execd image can not be fixed
                    # through configuration: this container is created first, fails to
                    # start, and no sandbox can ever be created.
                    security_opt = self._profile_security_opts()
                    if security_opt:
                        create_kwargs["security_opt"] = security_opt
                    if self.docker_runtime:
                        create_kwargs["runtime"] = self.docker_runtime
                    if docker_platform is not None:
                        create_kwargs["platform"] = docker_platform
                    container = self.docker_client.containers.create(**create_kwargs)
                with self._docker_operation("execd cache start container", "execd-cache"):
                    container.start()
                    container.reload()
                    logger.info(
                        f"Created sandbox execd archive for container {container.id}"
                    )
            except TypeError as exc:
                if docker_platform is not None:
                    raise HTTPException(
                        status_code=status.HTTP_400_BAD_REQUEST,
                        detail={
                            "code": SandboxErrorCodes.INVALID_PARAMETER,
                            "message": (
                                "The configured Docker client/daemon does not support "
                                f"platform-aware container create for '{docker_platform}'."
                            ),
                        },
                    ) from exc
                raise
            except DockerException as exc:
                raise HTTPException(
                    status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
                    detail={
                        "code": SandboxErrorCodes.EXECD_START_FAILED,
                        "message": f"Failed to start execd container: {str(exc)}",
                    },
                ) from exc

            try:
                with self._docker_operation("execd cache read archive", "execd-cache"):
                    stream, _ = container.get_archive("/execd")
                    data = b"".join(stream)
                # Also cache the full bootstrap.sh while the container is running.
                if cache_key not in self._bootstrap_script_cache:
                    with self._docker_operation("execd cache read bootstrap", "execd-cache"):
                        bs_stream, _ = container.get_archive("/bootstrap.sh")
                        self._bootstrap_script_cache[cache_key] = b"".join(bs_stream)
                # Cache bwrap binary (best-effort — may not exist in older images).
                if cache_key not in self._bwrap_archive_cache:
                    try:
                        with self._docker_operation("execd cache read bwrap", "execd-cache"):
                            bwrap_stream, _ = container.get_archive("/usr/local/bin/bwrap")
                            self._bwrap_archive_cache[cache_key] = b"".join(bwrap_stream)
                    except DockerException:
                        logger.warning("bwrap not found in execd image — isolation will be unavailable, upgrade execd image to v1.1.0+")
                # Cache the native workload gate independently so older execd
                # images remain usable for legacy, non-lifecycle isolation.
                if cache_key not in self._session_gate_archive_cache:
                    try:
                        with self._docker_operation(
                            "execd cache read session gate", "execd-cache"
                        ):
                            gate_stream, _ = container.get_archive(
                                SESSION_GATE_SOURCE_PATH
                            )
                            self._session_gate_archive_cache[cache_key] = b"".join(
                                gate_stream
                            )
                    except DockerNotFound:
                        logger.warning(
                            "session workload gate not found in execd image — "
                            "gated isolated-session lifecycle will be unavailable"
                        )
                # Cache the hardening launcher (best-effort; older images do
                # not contain it, which degrades [hardening] to unavailable).
                if cache_key not in self._launcher_archive_cache:
                    try:
                        with self._docker_operation(
                            "execd cache read launcher", "execd-cache"
                        ):
                            launcher_stream, _ = container.get_archive(
                                LAUNCHER_SOURCE_PATH
                            )
                            self._launcher_archive_cache[cache_key] = b"".join(
                                launcher_stream
                            )
                    except DockerNotFound:
                        logger.warning(
                            "hardening launcher not found in execd image — "
                            "[hardening] will degrade to unavailable"
                        )
            except DockerException as exc:
                raise HTTPException(
                    status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                    detail={
                        "code": SandboxErrorCodes.EXECD_DISTRIBUTION_FAILED,
                        "message": f"Failed to read execd artifacts: {str(exc)}",
                    },
                ) from exc
            finally:
                if container:
                    try:
                        with self._docker_operation("execd cache cleanup container", "execd-cache"):
                            container.remove(force=True)
                    except DockerException as cleanup_exc:
                        logger.warning(
                            f"Failed to cleanup temporary execd container: {cleanup_exc}"
                        )

            self._execd_archive_cache[cache_key] = data
            logger.info(f"Dumped execd archive to memory for platform key {cache_key}")
            return data                     
```

会创建一个`execd`临时容器`"sandbox-execd-{uuid4()}"`，这个容器只是为了让里面的文件系统可被 `Docker API`读取。读取用的是`Docker API`的`container.get_archive(path)`，返回tar stream，再拼成bytes存内存。

`container.get_archive(path)`是`Docker SDK for Python`中Container对象的一个方法，底层对应`Docker Engine API`的`GET /containers/{id}/archive`端点，作用是将容器内的文件或目录以tar归档流的形式导出。

`container.put_archive(path,data)`：将一个tar归档流解压到容器内一个已存在的目录中，`path`是容器内已存在的目录，tar内容将解压到此目录下。

我们创建一个沙箱，查看沙箱主容器的`/opt/opensandbox`路径，原主容器是不存在`execd`等的，经过注入后，主容器的`/opt/opensandbox`路径下就有了`execd`等。并在后续主容器中会运行`/opt/opensandbox/execd --init -- sleep 3600`
```sh
postgres@slpc:~/works/opensource/OpenSandbox/server/opensandbox_server/services$ docker exec -it -u root  sandbox-e5874e4e-dd25-41b2-a602-fe5f49fcb96d ls /opt/opensandbox
bootstrap.sh  bwrap  execd  opensandbox-launcher  opensandbox-session-gate
postgres@slpc:~/works/opensource/OpenSandbox/server/opensandbox_server/services$ docker exec -it -u root  sandbox-e5874e4e-dd25-41b2-a602-fe5f49fcb96d ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 09:09 ?        00:00:00 /opt/opensandbox/execd --init -- sleep 3600
root        23     1  0 09:09 ?        00:00:00 sleep 3600
root        26     0 99 09:10 ?        00:00:00 ps -ef

```

### 网络策略egress
沙箱需要控制出站，主容器负责workload，egress sidecar负责网络策略与端口出口。

Egress是沙箱获得网络策略而非开放互联网访问的方式。它作为共享沙箱network namespace的sidecar运行，因此每个出站数据包都会经过它——无需应用配置，沙箱内部也无法绕过。策略在创建时声明（​networkPolicy​）或由平台声明，并持续执行。

![image](../assets/opensandbox/egress-control-flow.svg)

创建沙箱时会启动egress sidecar。



```python

    def _start_egress_sidecar(
        self,
        sandbox_id: str,
        network_policy: Optional[NetworkPolicy],
        egress_token: str,
        host_execd_port: int,
        host_http_port: int,
        extra_port_bindings: Optional[dict[str, tuple[str, int]]] = None,
        egress_api_host_port: Optional[int] = None,
        runtime_volume_name: Optional[str] = None,
        credential_proxy_enabled: bool = False,
        extra_env: Optional[Dict[str, Optional[str]]] = None,
    ):
        sidecar_name = f"sandbox-egress-{sandbox_id}"
        sidecar_labels = {
            EGRESS_SIDECAR_LABEL: sandbox_id,
        }

        egress_image = self.app_config.egress.image if self.app_config.egress else None
        if not egress_image:
            raise ValueError("egress.image must be configured when networkPolicy is provided.")
        self._ensure_image_available(egress_image, None, sandbox_id)

        assert (
            self.app_config.egress is not None
        )  # validated by ensure_egress_configured with networkPolicy, or by forward-mode config
        egress_mode = self.app_config.egress.mode
        sidecar_env = [
            f"{EGRESS_MODE_ENV}={egress_mode}",
            f"{OPENSANDBOX_EGRESS_TOKEN}={egress_token}",
            f"{OPENSANDBOX_EGRESS_SANDBOX_ID}={sandbox_id}",
        ]
        # Forward mode carries no local policy (OSEP-0030).
        if network_policy is not None:
            policy_payload = json.dumps(network_policy.model_dump(by_alias=True, exclude_none=True))
            sidecar_env.insert(0, f"{EGRESS_RULES_ENV}={policy_payload}")
        if self.app_config.egress.otlp_endpoint:
            sidecar_env.append(
                f"{OTEL_EXPORTER_OTLP_ENDPOINT}={self.app_config.egress.otlp_endpoint}"
            )
        for key, value in upstream_proxy_egress_env(
            self.app_config.egress.upstream_proxy
        ).items():
            sidecar_env.append(f"{key}={value}")
        for key, value in forward_mode_egress_env(self.app_config.egress).items():
            sidecar_env.append(f"{key}={value}")
        if credential_proxy_enabled:
            sidecar_env.append(f"{OPENSANDBOX_EGRESS_MITMPROXY_TRANSPARENT}=true")

        if extra_env:
            skip_keys = (
                {OPENSANDBOX_EGRESS_MITMPROXY_TRANSPARENT} if credential_proxy_enabled else set()
            )
            for key, value in extra_env.items():
                if key not in skip_keys and value is not None:
                    sidecar_env.append(f"{key}={value}")

        publish_host = self.app_config.docker.publish_host
        sidecar_port_bindings: dict[str, tuple[str, int]] = {
            "44772": (publish_host, host_execd_port),
            "8080": (publish_host, host_http_port),
        }
        if extra_port_bindings:
            sidecar_port_bindings.update(extra_port_bindings)

        base_sidecar_host_config_kwargs: dict[str, Any] = {
            "network_mode": BRIDGE_NETWORK_MODE,
            "cap_add": ["NET_ADMIN"],
            "port_bindings": normalize_port_bindings(sidecar_port_bindings),
        }
        sidecar_binds: list[str] = []
        if runtime_volume_name:
            sidecar_binds.append(
                f"{runtime_volume_name}:{OPENSANDBOX_RUNTIME_MOUNT_PATH}:rw"
            )
        upstream_proxy = self.app_config.egress.upstream_proxy
        if upstream_proxy is not None and upstream_proxy.ca_cert_path is not None:
            sidecar_binds.append(
                f"{upstream_proxy.ca_cert_path}:{EGRESS_UPSTREAM_EXTRA_CA_PATH}:ro"
            )
        if sidecar_binds:
            base_sidecar_host_config_kwargs["binds"] = sidecar_binds

        def build_sidecar_host_config(*, include_ipv6_sysctls: bool) -> Any:
            sidecar_host_config_kwargs = dict(base_sidecar_host_config_kwargs)
            if include_ipv6_sysctls:
                # Optional: disable IPv6 in the shared namespace when egress.disable_ipv6 is set.
                sidecar_host_config_kwargs["sysctls"] = {
                    "net.ipv6.conf.all.disable_ipv6": 1,
                    "net.ipv6.conf.default.disable_ipv6": 1,
                    "net.ipv6.conf.lo.disable_ipv6": 1,
                }
            return self.docker_client.api.create_host_config(**sidecar_host_config_kwargs)

        include_ipv6_sysctls = self.app_config.egress.disable_ipv6
        sidecar_host_config = build_sidecar_host_config(include_ipv6_sysctls=include_ipv6_sysctls)

        sidecar_container = None
        sidecar_container_id: Optional[str] = None
        try:
            try:
                with self._docker_operation("create egress sidecar", sandbox_id):
                    sidecar_resp = self.docker_client.api.create_container(
                        image=egress_image,
                        name=sidecar_name,
                        host_config=sidecar_host_config,
                        labels=sidecar_labels,
                        environment=sidecar_env,
                        # Expose the ports that have host bindings so Docker publishes them in bridge mode.
                        ports=[
                            normalize_container_port_spec(p) for p in sidecar_port_bindings.keys()
                        ],
                    )
            sidecar_container_id = sidecar_resp.get("Id")
            if not sidecar_container_id:
                raise HTTPException(
                    status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                    detail={
                        "code": SandboxErrorCodes.CONTAINER_START_FAILED,
                        "message": "Docker did not return an egress sidecar container ID.",
                    },
                )
            sidecar_container = self.docker_client.containers.get(sidecar_container_id)
            with self._docker_operation("start egress sidecar", sandbox_id):
                sidecar_container.start()
            if egress_api_host_port is not None:
                self._wait_for_egress_sidecar_ready(
                    sandbox_id,
                    egress_api_host_port,
                    egress_token,
                    timeout_seconds=self.app_config.egress.readiness_timeout_seconds,
                )
            return sidecar_container
```

## OpenSandbox Docker 运行时部署

**要求：**

- Python 3.10+
- Docker Engine 20.10+（Docker 运行时）
- PostgreSQL数据库

Docker运行时方式部署只需要部署opensandbox-server组件即可，其他组件非必须。

部署方式略，见官方文档。

opensandbox-server配置文件可参考如下：

```toml
[server]
host = "0.0.0.0"
port = 80
# 非交互式启动时，空 API key 会被拒绝。
# 请通过 OPENSANDBOX_SERVER_API_KEY 环境变量注入，
# 或仅在受控环境设置 OPENSANDBOX_INSECURE_SERVER=YES。
api_key = ""
# 对外暴露的 Docker 宿主机 IP，用于 GetEndpoint 返回可访问地址。
eip = "192.168.232.128"

[log]
level = "INFO"

# 运行时服务选择：docker / kubernetes 二选一
[runtime]
type = "docker"
execd_image = "sandbox-registry.cn-zhangjiakou.cr.aliyuncs.com/opensandbox/execd:release-1.3.0-rc.3"

# Docker 运行时配置
[docker]
# networkPolicy/egress 需要 bridge。
network_mode = "bridge"
# 将宿主机映射端口发布到 Docker 宿主机 IP，避免 endpoint 返回 Pod IP。
publish_host = "192.168.232.128"
# Bridge 模式下沙箱端口映射的宿主机端口范围。
# 每个沙箱需要 2–3 个宿主机端口（无 egress 需要 2 个，有 egress sidecar 需要 3 个）。
port_range_min = 40000
port_range_max = 60000

[secure_runtime]
type = "gvisor"
docker_runtime = "runsc"


# [egress]
# image = "sandbox-registry.cn-zhangjiakou.cr.aliyuncs.com/opensandbox/egress:release-1.3.0-rc.3"
# mode = "dns+nft"

[store]
# PostgreSQL DSN 必须通过 OPENSANDBOX_STORE_POSTGRESQL_DSN 环境变量提供。
type = "postgresql"

[store.postgresql]
min_pool_size = 1
max_pool_size = 10
snapshot_recovery_interval_seconds = 15

[ingress]
# Docker runtime 只支持 direct ingress，不能使用 gateway。
# 客户端需要能访问 192.168.232.128:40000-60000。
mode = "direct"

# 按访问续期
[renew_intent]
# Docker direct 模式不经过 ingress gateway 的 renew-intent 路径。
enabled = false
min_interval_seconds = 60
```

端口转发：

```sh
 kubectl -n opensandbox-system port-forward \
  svc/opensandbox-server-docker 18081:80
```

创建沙箱：

```sh
postgres@slpc:~/.opensandbox$ cat config.toml
# OpenSandbox CLI configuration
# Priority: CLI flags > environment variables > this file > SDK defaults

[connection]
api_key = "9476e8fc6f1474e1cf76c7f20302afb3e55a36356dc9eac145865b8e706ce0d6"
domain = "localhost:18081"
protocol = "http"
request_timeout = 600
# use_server_proxy is deprecated (maintenance mode); prefer the ingress gateway for data-plane traffic.
# use_server_proxy = false

[output]
color = true

[defaults]
# image = "python:3.11"
timeout = "10m"  # or "none" for manual cleanup mode
postgres@slpc:~/.opensandbox$ osb sandbox create \
  --image python:3.12 \
  --timeout 10m \
  --entrypoint sleep \
  --entrypoint 3600 \
  -o json
retrying GET http://192.168.232.128:43818/proxy/44772/ping: attempt=2 cause=pre_send status=None backoff=0.500s request_id=None
{
  "id": "22c480c5-3934-4276-b17d-de72930d2334",
  "status": "created",
  "timeout": "0:10:00",
  "image": "python:3.12"
}
postgres@slpc:~/.opensandbox$ osb sandbox list
                                                            Sandboxes                                                          
╭──────────────────────────────────────┬──────────────┬─────────────┬─────────────────────────────┬─────────────────────────────╮
│ ID                                   │ STATUS       │ IMAGE       │ CREATED_AT                  │ EXPIRES_AT                  │
├──────────────────────────────────────┼──────────────┼─────────────┼─────────────────────────────┼─────────────────────────────┤
│ 22c480c5-3934-4276-b17d-de72930d2334 │ ● Running    │ python:3.12 │ 2026-11-30T11:38:50.505264Z │ 2026-11-30T11:48:50.505264Z │
│ 68d05008-87ff-41b7-8992-c9d39a28483b │ ○ Terminated │ python:3.12 │ 2026-11-30T11:32:44.459105Z │ 2026-11-30T12:32:44.459105Z │
```

查看是否是gVisor：

```sh
postgres@slpc:~/works/opensource/OpenSandbox$ docker ps
CONTAINER ID   IMAGE         COMMAND                  CREATED              STATUS              PORTS                                                               NAMES
27defc0c2e44   python:3.12   "/opt/opensandbox/bo…"   About a minute ago   Up About a minute   192.168.232.128:49629->8080/tcp, 192.168.232.128:44561->44772/tcp   sandbox-03cb490a-ad41-45e9-87a6-f09faf3aa8de
postgres@slpc:~/works/opensource/OpenSandbox$ docker inspect -f '{{index .Config.Labels "opensandbox.io/id"}}' sandbox-03cb490a-ad41-45e9-87a6-f09faf3aa8de
03cb490a-ad41-45e9-87a6-f09faf3aa8de
postgres@slpc:~/works/opensource/OpenSandbox$ docker inspect -f '{{.HostConfig.Runtime}}' sandbox-03cb490a-ad41-45e9-87a6-f09faf3aa8de
runsc

```
