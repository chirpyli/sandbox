---

---

# OpenSandbox核心组件——Ingress

`components/ingress` 是 OpenSandbox 的 **Kubernetes 入站流量网关**，负责把客户端请求反向代理到具体 sandbox 的具体端口。

一句话：

> **ingress 负责“从集群外/集群内访问沙箱”；它不创建沙箱，也不执行命令。**

## 在整体架构中的位置

```text
Client / SDK
    │
    ▼
Ingress Gateway
    │  解析 sandbox ID + port
    │  查找 endpoint
    ▼
Sandbox Pod / Fastlet
    │
    ▼
execd / 业务服务
```


## 核心作用

### 1. 路由到 sandbox 端口

路由 key 是：

```text
sandbox ID + port
```

发现方式有三种。

#### Header 模式（默认）

```http
OpenSandbox-Ingress-To: <sandbox-id>-<port>
```

或通过 Host：

```text
my-sandbox-8080.example.com
```

#### URI 模式

```text
/<sandbox-id>/<port>/<path>
```

适合无法自定义 header 的客户端。

#### 签名路由

通过 secure access 生成的 `f1.*` token：

- sandbox ID
- port
- 过期时间
- HMAC

ingress 在转发前验证签名，不需要额外查询即可确认路由 scope。

### 2. 发现 sandbox endpoint

ingress 通过 provider 抽象读取 sandbox 的实时 endpoint。

当前支持：

| Provider | Endpoint 来源 |
|---|---|
| `batchsandbox` | BatchSandbox CRD 的 endpoint annotation |
| `agent-sandbox` | agent-sandbox Service FQDN |
| `fast-sandbox` | FastPath v2 控制平面 `ResolveEndpoint` |

你当前集群使用的是：

```text
--provider-type=fast-sandbox
```

Fast Sandbox 路由会通过 FastPath 解析到 Fastlet Pod，再由 Fastlet 转发到 sandbox。

### 3. 反向代理 HTTP 和 WebSocket

转发前 ingress 会：

- 移除 `OpenSandbox-Ingress-To` 等路由 header
- 添加 `X-Forwarded-*`
- 过滤 hop-by-hop header
- 保留原始 path 和 query
- 不跟随重定向
- 原样透传 sandbox 的响应，包括错误和 `Location`

WebSocket 是原生支持路径，不是附加的 upgrade hack：

- 遵循 RFC 6455
- 后端握手预算 45 秒
- 单条消息最大 64 MiB
- 保留应用 close code，例如 `1008`、`4001+`
- 双向流式转发，不缓冲对端

### 4. 错误语义

| 状态码 | 含义 |
|---|---|
| `404` | 没有这个 sandbox，或已不存在 |
| `503` | sandbox 存在，但还没有可达 endpoint |
| `502` | 基础设施故障，例如 Kubernetes API 错误 |

这使客户端可以区分“沙箱不存在”“沙箱未就绪”“网关/集群故障”。

### 5. 可选地延长 sandbox TTL

启用后，每个经过 ingress 的请求都会发布一个 **renew-intent** 事件，让 lifecycle server 延长 sandbox 的过期时间。

可以按请求退出：

```http
OpenSandbox-Access-Renew: skip
```

典型用途是健康检查，避免后台心跳让 sandbox 永不过期。

ingress 代码中还有 OSEP-0024 的 wake-on-access / idle-policy 集成能力，可为暂停的 sandbox 触发 resume；这属于可选能力，通常与 Fast Sandbox 配合使用。

## TLS 怎么放

ingress 本身：

```text
明文 HTTP/1.1
不终止 TLS
```

因此前面需要放一个 L7 proxy 或负载均衡器做 TLS termination。

但 WebSocket 有约束：

- 不要把 HTTP/2 直接转发给 ingress
- WebSocket upgrade 必须以 HTTP/1.1 到达
- WebSocket-over-HTTP/2（RFC 8441）不被接受

推荐：

```text
Client
  │ HTTPS/WSS
  ▼
TLS L7 proxy
  │ HTTP/1.1 + WebSocket upgrade
  ▼
Ingress Gateway
```

## Fast Sandbox 特殊行为

`FastSandboxProvider` 会：

- 通过 FastPath v2 解析 endpoint
- 将流量转发到 Fastlet Pod
- 支持与 legacy providers 混合运行
- 使用与 server 相同的 key ring 验证 `f1.` 签名路由
- 可选 `--fast-sandbox-namespace` 限制到单个 namespace
- 可开启未签名的 `<sandbox-id>-<port>.<gateway-domain>` 路由，但这种方式不做客户端认证，需要外部访问控制

## 健康检查

ingress 提供：

```text
/status.ok
```

用于 liveness。

另有：

```text
/status.ok/network-readiness
```

这是一个**影子信号**：

- 始终返回 `200`
- body 为 `OK` 或 `DEGRADED`
- 不会阻断流量
- 根据近期 TCP 连接的超时/不可达比例判断节点到 sandbox 的网络健康

## 总结

`components/ingress` 是 OpenSandbox 的**沙箱流量前门**：

> 解析 `sandbox ID + port`，通过 provider 找到 endpoint，把 HTTP/WebSocket 流量反向代理到 sandbox，并处理签名路由、错误语义、连接复用、TTL 续期和可选的 wake-on-access。