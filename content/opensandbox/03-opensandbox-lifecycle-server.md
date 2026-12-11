---
title: OpenSandbox核心组件——Lifecycle server
slug: opensandbox-server
description: Lifecycle server，生命周期服务器是一个 FastAPI 应用。它负责请求校验、API key 认证、服务器配置、生命周期编排、端点格式化、诊断以及服务器管理的持久化。部署时对应的是opensandbox-server。面向用…
category: opensandbox
order: 100
draft: false
---
# OpenSandbox核心组件——Lifecycle server

Lifecycle server，生命周期服务器是一个 FastAPI 应用。它负责请求校验、API key 认证、服务器配置、生命周期编排、端点格式化、诊断以及服务器管理的持久化。部署时对应的是opensandbox-server。面向用户，负责处理用户通过SDK后cli等方式发起的创建沙箱模板/沙箱/快照等请求。

```sh
postgres$ kubectl get pods -n opensandbox-system 
NAME                                              READY   STATUS    RESTARTS      AGE
fast-sandbox-controller-5694d9499b-c89jw          1/1     Running   1 (57m ago)   40h
firecracker-runtime-7bpxp                         2/2     Running   4 (13h ago)   20h
firecracker-runtime-7fjpg                         2/2     Running   2 (57m ago)   20h
firecracker-runtime-9lffk                         2/2     Running   2 (13h ago)   20h
firecracker-runtime-tz5zt                         2/2     Running   2 (57m ago)   20h
opensandbox-controller-manager-646fd5bc6f-62n9f   1/1     Running   6 (57m ago)   40h
opensandbox-ingress-gateway-84bf86dbc7-cf2nq      1/1     Running   2 (56m ago)   23h
opensandbox-ingress-gateway-84bf86dbc7-tn7vj      1/1     Running   1 (57m ago)   23h
opensandbox-server-6498585c9b-5p5zs               1/1     Running   5 (54m ago)   17h    # lifecycle server
```

## 在OpenSandbox中的位置

![image](../assets/opensandbox/architecture-overview.png)

生命周期管理（橙色箭头）：应用、Agent 和运维人员向 FastAPI 生命周期服务器发送生命周期请求（创建、列出、续期、暂停、恢复或删除沙箱，以及管理快照和模板）。服务器持久化元数据，并将资源开通与编排委派给配置的运行时后端。

## opensandbox-server介绍

### 关键配置

具体配置可参考源码文档：`OpenSandbox/server/configuration.md`

进入opensandbox-server Pod，配置路径`/etc/opensandbox/config.toml`：

```sh
root@opensandbox-server-6498585c9b-5p5zs:/etc/opensandbox# cat config.toml
```

具体配置如下：

```toml
[server]
host = "0.0.0.0"
port = 80
api_key = ""

[log]
level = "INFO"

# 运行时服务选择， docker/kubernetes二选一
[runtime]
type = "kubernetes"
execd_image = "sandbox-registry.cn-zhangjiakou.cr.aliyuncs.com/opensandbox/execd:release-1.3.0-rc.3"

# kubernetes运行时
[kubernetes]
kubeconfig_path = ""
namespace = "opensandbox-dataplane"
informer_resync_seconds = 300
informer_watch_timeout_seconds = 60
workload_provider = "batchsandbox"  # 当前合法值只有batchsandbox, agent-sandbox
batchsandbox_template_file = "/etc/opensandbox/example.batchsandbox-template.yaml"
fastpath_endpoint = "fast-sandbox-fastpath.opensandbox-system.svc:9090"
fastpath_resource_pool = "default-pool"

[egress]
image = "sandbox-registry.cn-zhangjiakou.cr.aliyuncs.com/opensandbox/egress:release-1.3.0-rc.3"
mode = "dns+nft"

[store]
type = "postgresql"

[store.postgresql]
min_pool_size = 1
max_pool_size = 10
snapshot_recovery_interval_seconds = 15

# 隔离运行时
# 这个配置仅影响batchsandbox, agent-sandbox，等同于配置kubernetes的pod.spec.runtimeClassName
# FastSandbox不受影响，由SandboxPool.spec.runtime 决定。
[secure_runtime]
type = "kata"  # 默认值""(runc)， 合法值gvisor,kata,firecracker 
k8s_runtime_class = "kata-dragonball"  # 	Kubernetes 模式下写入 pod.spec.runtimeClassName

[ingress]
mode = "gateway"

gateway.address = "192.168.232.128:31880"
gateway.route.mode = "header"
```

OpenSandbox将secure runtime在server级别配置，该server上的所有Sandbox都会透明的使用它。隔离能力由基础设施决策，用户无需进行配置。OpenSandbox支持部署多个不同配置的opensandbox-server，每个server可以配置不同的secure runtime。用户可选择连接不同的opensandbox-server使用不同隔离能力的基础设施。

### opensandbox_server结构qing件——Lifecycle server

slug

opensandbox-serve

descriptio

Lifecycle server，生命周期服务器是一个 FastAPI 应用。它负责请求校验、API key 认证、服务器配置、生命周期编排、端点格式化、诊断以及服务器管理的持久化。部署时对应的是opensandbox-server。面向用

categor

opensandbo

orde

10

draf

fals

OpenSandbox核心组件——Lifecycle serve

Lifecycle server，生命周期服务器是一个 FastAPI 应用。它负责请求校验、API key 认证、服务器配置、生命周期编排、端点格式化、诊断以及服务器管理的持久化。部署时对应的是opensandbox-server。面向用户，负责处理用户通过SDK后cli等方式发起的创建沙箱模板/沙箱/快照等请求



sh

postgres$ kubectl get pods -n opensandbox-system

NAME                                              READY   STATUS    RESTARTS      AG

fast-sandbox-controller-5694d9499b-c89jw          1/1     Running   1 (57m ago)   40

firecracker-runtime-7bpxp                         2/2     Running   4 (13h ago)   20

firecracker-runtime-7fjpg                         2/2     Running   2 (57m ago)   20

firecracker-runtime-9lffk                         2/2     Running   2 (13h ago)   20

firecracker-runtime-tz5zt                         2/2     Running   2 (57m ago)   20

opensandbox-controller-manager-646fd5bc6f-62n9f   1/1     Running   6 (57m ago)   40

opensandbox-ingress-gateway-84bf86dbc7-cf2nq      1/1     Running   2 (56m ago)   23

opensandbox-ingress-gateway-84bf86dbc7-tn7vj      1/1     Running   1 (57m ago)   23

opensandbox-server-6498585c9b-5p5zs               1/1     Running   5 (54m ago)   17h    # lifecycle serve

在OpenSandbox中的位





生命周期管理（橙色箭头）：应用、Agent 和运维人员向 FastAPI 生命周期服务器发送生命周期请求（创建、列出、续期、暂停、恢复或删除沙箱，以及管理快照和模板）。服务器持久化元数据，并将资源开通与编排委派给配置的运行时后



opensandbox-server

关键配

具体配置可参考源码文档：OpenSandbox/server/configuration.md



进入opensandbox-server Pod，配置路径/etc/opensandbox/config.toml



root@opensandbox-server-6498585c9b-5p5zs:/etc/opensandbox# cat config.to

具体配置如下



[serve

host = "0.0.0.0

port = 8

api_key = "



[lo

level = "INFO



# 运行时服务选择， docker/kubernetes二

[runtime

type = "kubernetes

execd_image = "sandbox-registry.cn-zhangjiakou.cr.aliyuncs.com/opensandbox/execd:release-1.3.0-rc.3



# kubernetes运

[kubernetes

kubeconfig_path = "

namespace = "opensandbox-dataplane

informer_resync_seconds = 30

informer_watch_timeout_seconds = 6

workload_provider = "batchsandbox"  # 当前合法值只有batchsandbox, agent-sandbo

batchsandbox_template_file = "/etc/opensandbox/example.batchsandbox-template.yaml

fastpath_endpoint = "fast-sandbox-fastpath.opensandbox-system.svc:9090

fastpath_resource_pool = "default-pool



[egres

image = "sandbox-registry.cn-zhangjiakou.cr.aliyuncs.com/opensandbox/egress:release-1.3.0-rc.3

mode = "dns+nft



[stor

type = "postgresql



[store.postgresq

min_pool_size = 

max_pool_size = 1

snapshot_recovery_interval_seconds = 1



# 隔离运

# 这个配置仅影响batchsandbox, agent-sandbox，等同于配置kubernetes的pod.spec.runtimeClassNam

# FastSandbox不受影响，由SandboxPool.spec.runtime 决定

[secure_runtime

type = "kata"  # 默认值""(runc)， 合法值gvisor,kata,firecracker

k8s_runtime_class = "kata-dragonball"  # 	Kubernetes 模式下写入 pod.spec.runtimeClassNam



[ingres

mode = "gateway



gateway.address = "192.168.232.128:3188

gateway.route.mode = "header

OpenSandbox将secure runtime在server级别配置，该server上的所有Sandbox都会透明的使用它。隔离能力由基础设施决策，用户无需进行配置。OpenSandbox支持部署多个不同配置的opensandbox-server，每个server可以配置不同的secure runtime。用户可选择连接不同的opensandbox-server使用不同隔离能力的基础设施



opensandbox_server结构qineige。"0""s]e ]。e行时501l]"e]""s]"""x00""]行时""]选一"g]"0"r]：ml：置介绍端。￼置rhhhhhhhhE

￼。ret0rxy…nr

关键包：

- `opensandbox_server/main.py`：应用启动、中间件、路由注册、运行时校验以及续期意图启动。
- `opensandbox_server/api/`：生命周期路由、代理路由、池路由、诊断路由以及请求/响应 schema。
- `opensandbox_server/services/`：生命周期服务接口及 Docker/Kubernetes 实现。
- `opensandbox_server/services/k8s/`：Kubernetes 工作负载提供方、端点解析、卷/出站辅助工具、informer 支持以及提供方相关的映射。
- `opensandbox_server/repositories/`：持久化适配器，用于服务器管理的快照记录和 FastSandbox 模板目录。
- `opensandbox_server/integrations/renew_intent/`：可选的访问即自动续期集成。
- `opensandbox_server/middleware/`：API key 认证和请求 ID 中间件。

```mermaid
---
config:
  flowchart:
    nodeSpacing: 18
    rankSpacing: 36
    curve: basis
---
flowchart LR
  subgraph clients["客户端"]
    direction TB
    SDK["SDK / CLI"]
    HTTP["Console / HTTP"]
  end

  subgraph boot["启动与中间件"]
    direction TB
    Boot["cli / main / config<br/>装配"]
    Guard["启动期 fail-fast<br/>api_key_confirm<br/>tenant namespace（k8s + 可枚举）<br/>secure runtime（仅配置时）"]
    MW["DateHeader → HttpMetrics<br/>→ RequestId → CORS → Auth"]
  end

  subgraph api["API 层（薄路由）"]
    direction TB
    Lifecycle["lifecycle<br/>sandbox / snapshot / endpoint"]
    OtherAPI["diagnostics / pool / templates<br/>networkpolicy / vault / metrics"]
    ProxyAPI["proxy（deprecated）<br/>→ endpoint.endpoint"]
  end

  subgraph svc["服务层"]
    direction TB
    SandboxSvc["SandboxService"]
    Factory["create_sandbox_service<br/>docker / kubernetes"]
    Composite["CompositeSandboxService<br/>fsb / pod 分流"]
    SnapshotSvc["SnapshotService<br/>create / sync / recover"]
    TemplateSvc["FastSandboxTemplateService"]
    PoolSvc["PoolService（k8s only）"]
    Cross["Validators / RuntimeResolver<br/>EndpointAuth / Signing / Extensions"]
  end

  subgraph rt["运行时实现"]
    direction TB
    DockerSvc["DockerSandboxService"]
    K8sSvc["KubernetesSandboxService<br/>WorkloadProvider: Batch / Agent"]
    FsbSvc["FastSandboxService<br/>FastPathClient"]
    SnapshotRt["create_snapshot_runtime<br/>Docker / Composite"]
  end

  subgraph support["支撑组件"]
    direction TB
    Tenants["Tenants<br/>File / HTTP"]
    Integrations["RenewIntent / IdlePause / OTel"]
    Repo["Snapshot / Template<br/>Repository"]
  end

  EXT["进程外系统<br/>见下图"]

  SDK --> MW
  HTTP --> MW
  Boot --> Guard
  Guard -.->|通过| MW
  MW --> Lifecycle
  MW --> OtherAPI
  MW --> ProxyAPI
  ProxyAPI -.->|deprecated| EXT
  Lifecycle --> SandboxSvc
  Lifecycle --> SnapshotSvc
  OtherAPI --> TemplateSvc
  OtherAPI --> PoolSvc
  Cross -.-> SandboxSvc
  SandboxSvc --> Factory
  Factory -->|docker| DockerSvc
  Factory -->|kubernetes| Composite
  Composite -->|非 fsb：pod| K8sSvc
  Composite -->|fsb| FsbSvc
  SnapshotSvc --> SnapshotRt
  SnapshotSvc --> Repo
  TemplateSvc --> Repo
  DockerSvc --> EXT
  K8sSvc --> EXT
  FsbSvc --> EXT
  SnapshotRt --> EXT
  Tenants -.-> MW
  Tenants -.-> SandboxSvc
  Tenants -.-> EXT
  Integrations -.-> SandboxSvc
  Integrations -.-> FsbSvc
  Integrations --> EXT
  Repo --> EXT

  classDef client fill:#f1f5f9,stroke:#94a3b8,color:#334155
  classDef bootc fill:#eef3ff,stroke:#2256c9,color:#1a43a0
  classDef guardc fill:#fff8c5,stroke:#b58900,color:#5b4300
  classDef apic fill:#eef6ff,stroke:#3b82f6,color:#1e3a8a
  classDef svcc fill:#f3edff,stroke:#7c3aed,color:#4c1d95
  classDef rtc fill:#e9f7ef,stroke:#1a7f5a,color:#14532d
  classDef sharedc fill:#fff4e5,stroke:#c2710c,color:#7c4a03
  classDef extc fill:#f8fafc,stroke:#94a3b8,color:#334155
  classDef deprecated fill:#fbe9e7,stroke:#c0392b,color:#8b1e14,stroke-dasharray: 4 3

  class SDK,HTTP client
  class Boot bootc
  class Guard guardc
  class Lifecycle,OtherAPI apic
  class ProxyAPI deprecated
  class SandboxSvc,Factory,Composite,SnapshotSvc,TemplateSvc,PoolSvc,Cross svcc
  class DockerSvc,K8sSvc,FsbSvc,SnapshotRt rtc
  class Tenants,Integrations,Repo sharedc
  class EXT extc

  style clients fill:#f8fafc,stroke:#cbd5e1,color:#475569
  style boot fill:#f5f8ff,stroke:#93c5fd,color:#1e3a8a
  style api fill:#eff6ff,stroke:#93c5fd,color:#1e3a8a
  style svc fill:#f7f3ff,stroke:#c4b5fd,color:#4c1d95
  style rt fill:#f0fdf4,stroke:#86efac,color:#14532d
  style support fill:#fffbeb,stroke:#fcd34d,color:#78350f
  linkStyle default stroke:#94a3b8,stroke-width:1.25px
```

**进程外依赖与数据面**

```mermaid
---
config:
  flowchart:
    nodeSpacing: 18
    rankSpacing: 36
    curve: basis
---
flowchart LR
  subgraph inproc["opensandbox-server（见上图）"]
    direction TB
    SDocker["DockerSandboxService"]
    SK8s["KubernetesSandboxService"]
    SFsb["FastSandboxService"]
    SRepo["Snapshot / Template Repository"]
    STenants["Tenants（File / HTTP）"]
    SInt["RenewIntent / IdlePause / OTel"]
  end

  subgraph ext["进程外系统"]
    direction TB
    Docker["Docker daemon"]
    K8s["K8s API + CRDs<br/>BatchSandbox / Sandbox<br/>Snapshot / Template / Pool"]
    FastPath["FastPath gRPC<br/>Fastlet / microVM"]
    Redis["Redis<br/>renew / activity / pause"]
    DB["SQLite / PostgreSQL"]
    Obj["S3 / OSSFS / OCI"]
    OTLP["OTLP Collector"]
    HttpTenant["HTTP Tenant Provider"]
    Ingress["Ingress（可选）<br/>Docker 强制 direct"]
    Egress["egress sidecar<br/>网络策略"]
    Informer["K8s informer/watch<br/>状态收敛"]
    Sandbox["sandbox<br/>execd（部分端口）/ 用户端口"]
  end

  SDocker --> Docker
  SDocker --> Egress
  SK8s --> K8s
  SK8s --> Egress
  SK8s --> Informer
  SFsb --> FastPath
  SRepo --> DB
  STenants -.-> HttpTenant
  SInt --> Redis
  SInt --> OTLP
  SDocker -.->|OSSFS| Obj
  SRepo -.->|OCI publish| Obj
  SFsb -.->|template metadata| Obj
  SK8s -.->|OSEP-0011 签名（expires）| Ingress
  SFsb -.->|f1 HMAC（无 expires）| Ingress
  Ingress -.->|gateway 模式| Sandbox
  SK8s -.->|direct 模式| Sandbox
  Docker -.->|container| Sandbox
  FastPath -.->|microVM| Sandbox

  classDef svcc fill:#f3edff,stroke:#7c3aed,color:#4c1d95
  classDef extc fill:#f8fafc,stroke:#94a3b8,color:#334155
  classDef data fill:#fff1e6,stroke:#d97706,color:#7c4a03
  classDef sandboxc fill:#d5f0e0,stroke:#1a7f5a,stroke-width:2px,color:#0f2e22
  classDef netc fill:#fff4e5,stroke:#c2710c,color:#7c4a03

  class SDocker,SK8s,SFsb,SRepo,STenants,SInt svcc
  class Docker,K8s,FastPath,OTLP,HttpTenant extc
  class Redis,DB,Obj data
  class Ingress,Egress,Informer netc
  class Sandbox sandboxc

  style inproc fill:#f7f3ff,stroke:#c4b5fd,color:#4c1d95
  style ext fill:#f8fafc,stroke:#cbd5e1,color:#475569
  linkStyle default stroke:#94a3b8,stroke-width:1.25px
```

### 运行时服务选择

服务器根据 `[runtime].type` 选择其生命周期实现：

- `docker` -> `DockerSandboxService`
- `kubernetes` -> `CompositeSandboxService`，它结合了 `KubernetesSandboxService`（由 BatchSandbox 或 agent-sandbox 提供方支撑）与用于基于模板的 microVM 执行的 `FastSandboxService`。

顶层 `runtime.type` 配置项严格保持为 `docker` 或 `kubernetes`。所有实现都满足相同的 `SandboxService` 接口，从而保持 API 路由轻薄，并把行为委派给服务。在 Kubernetes 模式下，`CompositeSandboxService` 会检查创建请求：指定 `templateId` 的请求分发到 `FastSandboxService`，`image`和普通容器快照走`KubernetesSandboxService`，由`FastSandbox`产生的快照，即使请求里是`snapshotId`，也会走`FastSandboxService`。对现有沙箱的操作按其 ID 前缀路由（以 `fsb-` 开头的 ID 路由到 `FastSandboxService`）。运行时相关的细节都留在服务边界之内。

创建Sandbox控制流：

```mermaid
sequenceDiagram
  autonumber
  participant C as 客户端
  participant M as 中间件链
  participant A as API
  participant V as Validators / SnapshotRestore
  participant S as SandboxService / Composite
  participant D as DockerSandboxService
  participant K as KubernetesSandboxService
  participant P as WorkloadProvider
  participant F as FastSandboxService
  participant E as 外部系统

  rect rgb(248, 250, 252)
    C->>M: POST /v1/sandboxes
    M->>A: 鉴权 / Request-ID / metrics
    A->>V: validate_extensions<br/>resolve_snapshot_image_from_request
    V-->>A: 规范化请求
    A->>S: create_sandbox(request)
  end

  alt runtime.type = docker
    rect rgb(227, 242, 253)
      S->>D: create_sandbox
      D->>E: Docker daemon 创建容器<br/>可选 egress sidecar / volume / OSSFS
    end
  else templateId 或 fsb snapshot backend
    rect rgb(232, 245, 233)
      S->>F: create_sandbox
      F->>E: FastPath gRPC<br/>CreateSandbox / CreateRootfsSandbox
    end
  else 普通 Kubernetes sandbox
    rect rgb(255, 243, 224)
      S->>K: create_sandbox
      K->>E: PVC / Secret / RuntimeClass<br/>Kubernetes API
      K->>P: create_workload
      P->>E: BatchSandbox / Sandbox CR
      K->>E: wait ready / resolve endpoint
    end
  end

  S-->>A: CreateSandboxResponse
  A-->>C: 202 Accepted

```

### opensandbox-server持久化

`[store]` 配置选择 SQLite（默认，位于 `~/.opensandbox/opensandbox.db`）或 PostgreSQL。服务器通过独立的仓储适配器（`repositories/snapshots/` 和 `repositories/templates/`）持久化快照元数据和 FastSandbox 模板目录。存储在数据库中的模板目录是公共的唯一事实来源；Kubernetes `SandboxTemplate` 资源驱动 golden image 构建并提供异步状态更新。

### 服务器代理与端点解析

生命周期端点 API 返回沙箱内服务端口的可达地址。根据运行时和配置，端点可能是：

- Docker 宿主机/网桥映射端点。
- Kubernetes 入口网关端点。
- 当 `use_server_proxy=true` 时，`/sandboxes/{sandboxId}/proxy/{port}` 下的服务器代理 URL。

按请求头路由的入口端点会在其端点元数据中包含 `OpenSandbox-Ingress-To`。当端点被改写为服务器代理 URL 时，服务器只移除这个入口路由头，并保留其他必需的端点头。

服务器代理支持 HTTP 和 WebSocket 流量，并与可选的访问即续期行为集成。对于 HTTP 响应，它会剥离逐跳（hop-by-hop）头和其后端的 `Server` 头，同时保留原始的 `Date`；仅当响应中尚无 `Date` 时，服务器才添加当前的 `Date`。以单个 `/` 开头的根相对 `Location` 值会被重新基于同一沙箱代理路由之下，而绝对 URL、网络路径引用（`//host/path`）以及普通的路径相对值则会原样转发。

HTTP 代理响应会保留沙箱服务的状态码、响应体和 `Content-Type`，包括重定向和后端错误。生成的 Server OpenAPI 用 `*/*` 描述了 `200` 和 `default` 响应，且没有固定的载荷 schema，因为载荷由沙箱服务控制。转发前仍会执行服务器端校验与认证；显式的 `422` 校验响应仍被保留记录。这些响应声明覆盖根路径和 `/v1` 别名，带或不带后端路径，适用于每种受支持的 HTTP 方法。

## 创建沙箱流程

这里我们分析创建沙箱的流程，重点是在opensandbox-server中的核心处理流程。

### opensandbox-server启动

opensandbox-server启动时，会读取配置文件`config.toml`中的`runtime.type`配置，决定使用哪个沙箱服务实现。配置合法值为`docker`或`kubernetes`。如果是`docker`，则会创建`DockerSandboxService`实例；如果是`kubernetes`，则会创建`CompositeSandboxService`实例。`CompositeSandboxService =  KubernetesSandboxService + FastSandboxService`。

```python
def create_sandbox_service(
    service_type: Optional[str] = None,
    config: Optional[AppConfig] = None,
) -> SandboxService:
    """Create the configured sandbox service implementation.

    ``service_type`` overrides ``config.runtime.type``; ``config`` defaults
    to the global config. Raises ValueError for unsupported types.
    """
    active_config = config or get_config()
    selected_type = (service_type or active_config.runtime.type).lower()

    logger.info(f"Creating sandbox service with type: {selected_type}")

    implementations = {
        "docker": DockerSandboxService,
        "kubernetes": KubernetesSandboxService,
    }

    if selected_type not in implementations:
        supported_types = ", ".join(implementations.keys())
        raise ValueError(
            f"Unsupported sandbox service type: {selected_type}. "
            f"Supported types: {supported_types}"
        )

    if selected_type == "kubernetes":
        implementation = KubernetesSandboxService(config=active_config)
        return CompositeSandboxService(
            implementation,
            FastSandboxService(active_config, k8s_client=implementation.k8s_client),
        )
    return implementations[selected_type](config=active_config)
```

### 处理API请求

用户通过osb或SDK发送创建沙箱请求到opensandbox-server，opensandbox-server收到后，请求先经过 ASGI 中间件链`DateHeader → HttpMetrics → RequestId → CORS → AuthMiddleware`，鉴权在 `AuthMiddleware`完成；通过后进入`api/lifecycle.py` 的`POST /v1/sandboxes`路由。后续交由`SandboxService`。

```mermaid
flowchart LR
  C["Client / SDK / CLI"]

  subgraph MW["middleware 模块"]
    D["DateHeaderMiddleware"]
    M["HttpMetricsMiddleware"]
    R["RequestIdMiddleware"]
    O["CORSMiddleware"]
    A["AuthMiddleware"]
  end

  subgraph API["api 模块"]
    H["API Router"]
  end

  S["SandboxService"]
  RT["Docker / Kubernetes / Fast Sandbox"]

  C --> D
  D --> M
  M --> R
  R --> O
  O --> A
  A --> H
  H --> S
  S --> RT

  classDef client fill:#f3f4f6,stroke:#6b7280,color:#111827,stroke-width:1px
  classDef middleware fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px
  classDef api fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
  classDef service fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px
  classDef runtime fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:1.5px

  class C client
  class D,M,R,O,A middleware
  class H api
  class S service
  class RT runtime

  style MW fill:#faf5ff,stroke:#c4b5fd,stroke-width:1px
  style API fill:#eff6ff,stroke:#93c5fd,stroke-width:1px
```

```python
@router.post(
    "/sandboxes",
    response_model=CreateSandboxResponse,
    response_model_exclude_none=True,
    status_code=status.HTTP_202_ACCEPTED,
    responses={
        202: {"description": "Sandbox created and provisioned successfully"},
        400: {"model": ErrorResponse, "description": "The request was invalid or malformed"},
        401: {"model": ErrorResponse, "description": "Authentication credentials are missing or invalid"},
        403: {"model": ErrorResponse, "description": "Namespace ResourceQuota exhausted — the sandbox was not admitted (KUBERNETES::QUOTA_EXCEEDED)"},
        409: {"model": ErrorResponse, "description": "The operation conflicts with the current state"},
        429: {
            "model": ErrorResponse,
            "description": "Pool capacity remained unavailable before the acquisition timeout",
            "headers": {
                "Retry-After": {
                    "description": "Suggested delay in seconds before retrying",
                    "schema": {"type": "integer", "minimum": 1},
                }
            },
        },
        500: {"model": ErrorResponse, "description": "An unexpected server error occurred"},
    },
)
async def create_sandbox(
    request: CreateSandboxRequest,
    x_request_id: Optional[str] = Header(None, alias="X-Request-ID", description="Unique request identifier for tracing"),
) -> CreateSandboxResponse:
    """Create a sandbox from an image, snapshot, template, or configured pool."""
    validate_extensions(request.extensions)
    validate_renew_policy_conflict(request.lifecycle, request.extensions)
    normalize_network_policy_actions(request.network_policy)
    # 在 backend 路由前先解析 snapshotId：snapshot 记录上保存的 owning backend
    # 决定恢复时选择 fsb 还是 pod backend。
    if not (request.template_id or "").strip():
        request = await resolve_sandbox_image_from_request(request)
    return await sandbox_service.create_sandbox(request)
```

### SandboxService

`SandboxService`对创建沙箱等沙箱操作进行了抽象，具体实现由`DockerSandboxService`、`KubernetesSandboxService`、`FastSandboxService`实现。

> OpenSandbox是开源的，也可以增加其他`SandboxService`实现。

```python
class SandboxService(ABC):

    @abstractmethod
    async def create_sandbox(self, request: CreateSandboxRequest) -> CreateSandboxResponse:
        """Create from a validated request; HTTPException reports backend failure."""
        pass

    @abstractmethod
    def delete_sandbox(self, sandbox_id: str) -> None:
        """Request deletion (HTTPException on failure); return does not universally confirm runtime termination."""
        pass

    @abstractmethod
    def pause_sandbox(self, sandbox_id: str) -> None:
        """Raise HTTPException when the sandbox is missing or cannot be paused."""
        pass

    @abstractmethod
    def resume_sandbox(self, sandbox_id: str) -> None:
        """Raise HTTPException when the sandbox is missing or cannot be resumed."""
        pass

    # 重新设置过期时间，访问续期功能的核心实现，沙箱有访问，则触发更新延后过期时间。
    @abstractmethod
    def renew_expiration(
        self,
        sandbox_id: str,
        request: RenewSandboxExpirationRequest,
    ) -> RenewSandboxExpirationResponse:
        """Set the requested absolute expiration; HTTPException reports a missing sandbox or renewal failure."""
        pass

    # ...
```

#### DockerSandboxService

docker运行时，`DockerSandboxService`实现了`SandboxService`的所有方法。

它把统一的`SandboxService`语义翻译成Docker API操作：创建容器、注入execd、分配端口、接egress sidecar、管理卷、做快照、 pause/resume、续期、诊断等。

具体可参考[OpenSandbox Docker运行时工作原理](https://chirpyli.github.io/sandbox/articles/opensandbox-runtime-docker/)

#### CompositeSandboxService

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

`KubernetesSandboxService`模式下，execd注入核心是通过共享卷实现的，即在此种情况下沙箱Sandbox底层负载是Pod，Pod中声明 `execd-installer` initContainer，把 execd 镜像里的文件复制到 `emptyDir`，主容器挂载该卷后启动。所以initContainer写进去的文件，主容器可以直接看到并执行：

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

## 持久化数据库

opensandbox-server使用PostgreSQL（SQLite亦可）作为持久化数据库，核心是保存模板以及快照的元数据信息。

创建沙箱需要先判断沙箱模板或快照在是否可用。所以需要opensandbox-server能够查询模板和快照的元信息。

创建模板是异步的，返回`Pending`，，后续由watch把CR状态同步回数据库，用户轮询API看到`Succeeded`或`Failed`。

## 可选功能扩展

### 访问续期

访问续期：访问触发续期，避免活跃沙箱过期。当客户端访问沙箱时，自动把沙箱的绝对过期时间往后延长。它不是空闲超时，也不是自动唤醒，只负责“有访问就续期”。

启用条件：`renew_intent.enabled=true`

```mermaid
flowchart LR
  I["Ingress 观察到访问"] --> Q["Redis renew-intent 队列"]
  P["Server proxy 访问"] --> C["ProxyRenewCoordinator"]
  Q --> F["BRPOP feeders"]
  C --> U["统一 asyncio 队列"]
  F --> U
  U --> W["Processor workers"]
  W --> L["每 sandbox 锁 + min_interval"]
  L --> G{"Running 且有 expires_at 和 extend 秒数?"}
  G -- 是 --> R["renew_expiration<br/>max(now + extend, current)"]
  G -- 否 --> S["跳过"]

```

核心代码：

```python
class AccessRenewController:
    def _try_renew_sync(
        self, sandbox_id: str, *, source: str, namespace: Optional[str] = None
    ) -> bool:
        # Namespace resolution is memoized per attempt; a fresh attempt must
        # not see the previous attempt's result (the sandbox may have moved).
        reset_resolved_sandbox_ns()
        # Namespace observed by ingress (queue source only): published for
        # the lookup, scoped to this attempt like the memo above.
        set_observed_namespace(namespace)
        try:
            sandbox = self._sandbox_service.get_sandbox(sandbox_id)
        except HTTPException as exc:
            self._log_http_renew_failure(sandbox_id, source, "get_sandbox_failed", exc)
            return False

        if sandbox.status.state.lower() != "running":
            return False

        if sandbox.expires_at is None:
            return False

        extend = self._extension_service.get_access_renew_extend_seconds(sandbox_id)
        if extend is None:
            return False

        now = datetime.now(timezone.utc)
        current = sandbox.expires_at
        if current.tzinfo is None:
            current = current.replace(tzinfo=timezone.utc)

        candidate = now + timedelta(seconds=extend)
        new_expires = max(candidate, current)

        # 构造续期请求
        req = RenewSandboxExpirationRequest(expires_at=new_expires)
        try:
            self._sandbox_service.renew_expiration(sandbox_id, req) # 调用具体沙箱服务实现重新设置沙箱过期时间
        except HTTPException as exc:
            self._log_http_renew_failure(
                sandbox_id, source, "renew_expiration_rejected", exc
            )
            return False
        except Exception as exc:
            line, ex = renew_bundle(
                event=RENEW_EVENT_FAILED,
                source=source,
                sandbox_id=sandbox_id,
                skip_reason="renew_expiration_error",
                error_type=type(exc).__name__,
            )
            logger.exception(f"renew_intent {line}", extra=ex)
            return False

        new_expires_iso = new_expires.isoformat()
        line, ex = renew_bundle(
            event=RENEW_EVENT_SUCCEEDED,
            source=source,
            sandbox_id=sandbox_id,
            new_expires_at=new_expires_iso,
        )
        logger.info(f"renew_intent {line}", extra=ex)
        return True
```

### 空闲自动暂停

空闲自动暂停：空闲fast-sandbox自动暂停，对显式声明`lifecycle.idlePolicy`的fast-sandbox，在空闲超过阈值后自动暂停，降低资源占用。

opensandbox-server把idle策略写入Sandbox CR的保留annotation；把 `activity`活动记录写入Redis；sweeper周期性读取CR中的策略和Redis 中的活动时间，然后判断是否应该暂停。

```yaml
metadata:
  annotations:
    sandbox.opensandbox.io/idle-policy: '{"idleTimeoutSeconds":300,"onIdle":"pause","wakeOnAccess":true}'
```

启用条件：`automation.idle_pause.enabled=true`，Kubernetes + fsb 后端。仅限fast sandbox使用，Docker运行时以及BatchSandbox不支持。

```toml
# opensandbox-server中需要启用空闲自动暂停
[automation.idle_pause]
enabled = true
sweep_interval_seconds = 15  # 每轮扫描间隔
activity_ttl_seconds = 1800 

# 外部依赖：Redis
[automation.idle_pause.redis]
dsn = "redis://127.0.0.1:6379/0"
lock_ttl_seconds = 30

```

首先判断沙箱是否空闲达到一定阈值，如果判断达到一定阈值，则调用`FastPathClient.pause_sandbox`执行空闲暂停。

```python
class FastPathPauseExecutor:
    def __init__(self, client: FastPathClient):
        self._client = client

    def pause(self, candidate: SandboxCandidate) -> PauseOutcome:
        # Unique per checkpoint intent: retries of one episode share the id
        # (idempotent replay), later episodes differ (dedup cannot replay a
        # rejected earlier attempt).
        request_id = f"{IDLE_PAUSE_REQUEST_ID_PREFIX}{candidate.sandbox_id}-{candidate.generation}"
        try:
            self._client.pause_sandbox(
                candidate.namespace,
                candidate.sandbox_id,
                expected_uid=candidate.uid,
                expected_generation=candidate.generation,
                request_id=request_id,
            )
```

#### 如何判断沙箱空闲了多久呢？

每个沙箱在Redis中最多有两类时间记录:

| 记录      | 含义                                         |
| --------- | -------------------------------------------- |
| activity  | 最后一次被观察到活动的时间，Unix 毫秒        |
| tombstone | 第一次发现“activity 缺失”的时间，Unix 毫秒 |

`activity`不是心跳，而是外部观察结果，来源包括ingress访问、创建沙箱、恢复沙箱等。没有`activity`记录不等于空闲，只表示未知，所以有了`tombstone`。tombstone 的作用是：从第一次观察到“未知状态”开始，重新启动一个完整的空闲观察窗口。这样最坏情况只是延迟一次暂停，而不会把仍然活跃的沙箱误暂停。

`sandbox.opensandbox.io/idle-policy`中的`idleTimeoutSeconds`是每个沙箱自己的阈值，不是全局固定值；没有声明策略的沙箱永远不会被自动暂停。

每个沙箱在创建时通过`lifecycle.idlePolicy.idleTimeoutSeconds`单独声明。

```sh
{
  "templateId": "tpl_2f0c...",
  "timeout": 86400,
  "lifecycle": {
    "idlePolicy": {
      "idleTimeoutSeconds": 300, # 空闲时间阈值
      "onIdle": "pause",   # 支持的动作 pause，暂停
      "wakeOnAccess": true  # 下一次请求自动唤醒
    }
  }
}
```

判断状态：
当前时间为`now`，阈值为`T`：

| 情况                                                                 | 判定                                        |
| -------------------------------------------------------------------- | ------------------------------------------- |
| `activity` 存在，且 `now - activity >= T`                        | `IDLE`                                    |
| `activity` 不存在，`tombstone` 存在，且 `now - tombstone >= T` | `IDLE`                                    |
| 两者都不存在                                                         | `UNKNOWN`，创建 `tombstone`，本轮不暂停 |
| `activity` 和 `tombstone` 同时存在                               | `activity` 优先，清除 `tombstone`       |

##### 创建沙箱

`FastSandboxService.create_sandbox()`:

1. `_validated_idle_policy_annotation(request)`校验`lifecycle.idlePolicy`。
2. `validate_idle_policy()`检查timeout、probe、activity TTL 边界。
3. `idle_policy_to_annotation()` 转成 CR annotation。
4. 创建成功后调用`_record_activity(sandbox_id)`。
5. 如果声明了策略，调用`_persist_idle_policy_annotation()` 写入 Sandbox CR。
6. `_persist_idle_policy_annotation()` 成功后 `cr_reader.invalidate(namespace)`，让下一次 inventory 读到新 annotation。

当fast-sandbox创建成功时，server会调用activity recorder，把当前时间写入Redis：
`opensandbox:activity:<sandbox_id> = 当前 Unix 毫秒时间`

当沙箱从 Paused 恢复为 Running 时，也会再写一次。

##### 恢复沙箱

`FastSandboxService.resume_sandbox()`：

1. 调用`FastPathClient.resume_sandbox()`。
2. 成功后调用`_record_activity(sandbox_id)`。
3. 让空闲时钟从 resume 状态转换重新开始，避免旧 activity key 或 tombstone 导致立即暂停。

##### activity写入链路

```
FastSandboxService._record_activity()
  -> ThreadSafeActivityRecorder.record()
      -> asyncio.run_coroutine_threadsafe(...)
          -> ActivityRegistry.record()
              -> Redis Lua: 单调 max + EX TTL

```

## 其他可选功能

### 多租户

OpenSandbox多租户依赖Kubernetes namespace机制，所以kubernetes运行时支持多租户，docker运行时不支持。多租户的核心是k8s namespace。多租户共用一套OpenSandbox集群，每个租户有自己的namespace，每个租户拥有独立的API key。opensandbox-server通过不同的API key来区分不同的租户，在各自的namespace中创建沙箱等资源。

```
同一个 opensandbox-server
        │
        ├── tenant-a 的 API Key -> namespace: sandbox-a -> 沙箱 A 创建在 sandbox-a
        ├── tenant-b 的 API Key -> namespace: sandbox-b -> 沙箱 B 创建在 sandbox-b
        └── tenant-c 的 API Key -> namespace: sandbox-c -> 沙箱 C 创建在 sandbox-c

```

需要注意的是，opensandbox-server不会自动帮租户创建namespace。需要集群管理员先创建`kubectl create namespace sandbox-a`。然后 opensandbox-server只是根据API Key决定把租户沙箱创建到对应namespace 里。

opensandbox-server的config.toml中增加`tenants`配置：

```toml
[server]
host = "0.0.0.0"
port = 8080
max_sandbox_timeout_seconds = 86400

# 注意：启用多租户后，不要配置 server.api_key
# api_key = "xxx"   # 必须删除或注释

[runtime]
type = "kubernetes"
execd_image = "opensandbox/execd:v1.1.0"

[kubernetes]
# 默认 namespace，用于后台任务兜底查找、pool 等
namespace = "opensandbox"

# 如果使用 kubeconfig
kubeconfig_path = "~/.kube/config"

# 如果使用 in-cluster ServiceAccount，可留空或删除 kubeconfig_path

[tenants]
provider = "file" # file provider
```

file provider 默认从以下位置读取：

- SANDBOX_TENANTS_CONFIG_PATH 环境变量指定路径
- ~/.opensandbox/tenants.toml

文件每2秒轮询一次，修改后无需重启opensandbox-server。文件删除后所有租户 Key 会立即失效。

tenants.toml配置示例：

```toml
[[tenants]]
name = "team-alpha"
namespace = "sandbox-alpha"
api_keys = [
  "sk-alpha-key-1",
  "sk-alpha-key-old"
]  # 一个租户可配置多个key用于无损轮换。但必须全局唯一。

[[tenants]]
name = "team-beta"
namespace = "sandbox-beta"
api_keys = [
  "sk-beta-key-1"
]
```
