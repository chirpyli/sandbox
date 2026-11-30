---

---

# OpenSandbox核心组件——Fast API Lifecycle server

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


### 服务器结构

关键包：

- `opensandbox_server/main.py`：应用启动、中间件、路由注册、运行时校验以及续期意图启动。
- `opensandbox_server/api/`：生命周期路由、代理路由、池路由、诊断路由以及请求/响应 schema。
- `opensandbox_server/services/`：生命周期服务接口及 Docker/Kubernetes 实现。
- `opensandbox_server/services/k8s/`：Kubernetes 工作负载提供方、端点解析、卷/出站辅助工具、informer 支持以及提供方相关的映射。
- `opensandbox_server/repositories/`：持久化适配器，用于服务器管理的快照记录和 FastSandbox 模板目录。
- `opensandbox_server/integrations/renew_intent/`：可选的访问即自动续期集成。
- `opensandbox_server/middleware/`：API key 认证和请求 ID 中间件。

### 运行时服务选择

服务器根据 `[runtime].type` 选择其生命周期实现：

- `docker` -> `DockerSandboxService`
- `kubernetes` -> `CompositeSandboxService`，它结合了 `KubernetesSandboxService`（由 BatchSandbox 或 agent-sandbox 提供方支撑）与用于基于模板的 microVM 执行的 `FastSandboxService`。

顶层 `runtime.type` 配置项严格保持为 `docker` 或 `kubernetes`。所有实现都满足相同的 `SandboxService` 接口，从而保持 API 路由轻薄，并把行为委派给服务。在 Kubernetes 模式下，`CompositeSandboxService` 会检查创建请求：指定 `templateId` 的请求分发到 `FastSandboxService`，而指定 `image` 或 `snapshotId` 的容器请求分发到 `KubernetesSandboxService`。对现有沙箱的操作按其 ID 前缀路由（以 `fsb-` 开头的 ID 路由到 `FastSandboxService`）。运行时相关的细节都留在服务边界之内。

### 服务器持久化

`[store]` 配置选择 SQLite（默认，位于 `~/.opensandbox/opensandbox.db`）或 PostgreSQL。服务器通过独立的仓储适配器（`repositories/snapshots/` 和 `repositories/templates/`）持久化快照元数据和 FastSandbox 模板目录。存储在数据库中的模板目录是公共的唯一事实来源；Kubernetes `SandboxTemplate` 资源驱动 golden image 构建并提供异步状态更新。

### 服务器代理与端点解析

生命周期端点 API 返回沙箱内服务端口的可达地址。根据运行时和配置，端点可能是：

- Docker 宿主机/网桥映射端点。
- Kubernetes 入口网关端点。
- 当 `use_server_proxy=true` 时，`/sandboxes/{sandboxId}/proxy/{port}` 下的服务器代理 URL。

按请求头路由的入口端点会在其端点元数据中包含 `OpenSandbox-Ingress-To`。当端点被改写为服务器代理 URL 时，服务器只移除这个入口路由头，并保留其他必需的端点头。

服务器代理支持 HTTP 和 WebSocket 流量，并与可选的访问即续期行为集成。对于 HTTP 响应，它会剥离逐跳（hop-by-hop）头和其后端的 `Server` 头，同时保留原始的 `Date`；仅当响应中尚无 `Date` 时，服务器才添加当前的 `Date`。以单个 `/` 开头的根相对 `Location` 值会被重新基于同一沙箱代理路由之下，而绝对 URL、网络路径引用（`//host/path`）以及普通的路径相对值则会原样转发。

HTTP 代理响应会保留沙箱服务的状态码、响应体和 `Content-Type`，包括重定向和后端错误。生成的 Server OpenAPI 用 `*/*` 描述了 `200` 和 `default` 响应，且没有固定的载荷 schema，因为载荷由沙箱服务控制。转发前仍会执行服务器端校验与认证；显式的 `422` 校验响应仍被保留记录。这些响应声明覆盖根路径和 `/v1` 别名，带或不带后端路径，适用于每种受支持的 HTTP 方法。
