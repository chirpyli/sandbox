---

---

# OpenSandbox核心组件——egress
`components/egress` 是 OpenSandbox 的**出站网络控制组件**，==解决的是“沙箱能访问哪些外部地址、流量如何被检查和认证、凭据如何不落入沙箱”这三个问题==。它不是入口网关，而是沙箱出站方向的 sidecar / egress control plane。

## 核心作用

它运行在沙箱的 network namespace 中，所有出站流量都会经过它，因此：

- 不依赖应用配置代理
- 沙箱内部无法绕过
- 可以在 DNS、nftables、TLS L7 三层执行策略
- 策略可在创建时声明，也可在运行时更新

## 主要能力

| 能力 | 作用 |
|---|---|
| FQDN allow/deny | 按域名、通配符（如 `*.pypi.org`）、IP、CIDR 执行规则 |
| TCP 端口限制 | 规则可限定目标端口，也支持仅按端口匹配 |
| DNS 过滤 | 拒绝的域名返回 `NXDOMAIN`，允许的域名正常解析 |
| `dns+nft` 网络执行 | nftables 层 default-deny，仅放行静态规则或 DNS 学习到的地址 |
| DNS 租期 | DNS 解析出的 IP 只获得有界 lease，避免“允许”变成永久允许 |
| 平台 overlays | `deny.always`、`allow.always`、`reachable.ports.cap`，用户策略不能绕过 |
| Credential Vault | 凭据保存在 egress，注入到匹配的出站请求；沙箱看不到密钥 |
| 透明 TLS MITM | 对 80/443 做 L7 可见性、header 注入、请求改写、审计 |
| fail-closed | 执行规则安装失败时 sidecar 退出，不会静默放行 |
| 可观测性 | OTLP 指标：拒绝数、DNS 结果、nft 更新失败、进程资源等 |

## 两层网络执行

### 第 1 层：DNS

所有 53 端口流量被重定向到 egress 的 DNS proxy：

- 被 policy 拒绝的域名返回 `NXDOMAIN`
- 允许的域名转发到上游 resolver
- 解析出的地址会记录为动态 grant/lease

### 第 2 层：nftables

`dns+nft` 模式下：

- 默认拒绝所有出站流量
- 静态 allow 规则或 DNS 学习到的地址才放行
- 解析出的 IP 带 TTL/lease
- 活跃 TCP 连接会续期
- UDP/QUIC 主要依赖 DNS lease TTL

## Transparent TLS / L7

启用透明 MITM 后：

```text
sandbox 出站 HTTP/HTTPS
        ↓
iptables/nftables 重定向
        ↓
mitmproxy listener
        ↓
解析真实目标、终止 TLS、执行 L7 逻辑
        ↓
重新发起上游连接
```

它能做：

- 请求 header 注入
- Credential Vault 凭据注入
- hostname/method/header 过滤
- 请求/响应审计
- TLS 级可观测性

配置接口仍属实验性，但核心拦截、凭据注入和 CA 交付已可用于生产。

## Credential Vault

这是 egress 很重要的能力：

- 凭据只存在 egress 内存或 egress 本地文件
- 不写入沙箱文件系统
- 不通过 Secret volume 暴露给沙箱
- 不进入 Sandbox CRD
- 沙箱只看到“已经带上认证信息”的请求

匹配到 vault binding 后，egress 会在请求发出前注入：

- Bearer token
- Basic auth
- API key
- 自定义 header

## 两种运行形态

### 1. Sidecar profile

每个沙箱一个独立 egress sidecar：

- 沙箱加入 sidecar 的 network namespace
- 一个 sidecar 对应一个 sandbox
- 单一 policy
- 适合 Docker / 单 Pod 沙箱

### 2. Fast Sandbox profile

一个 Fastlet Pod 内运行一个共享 egress 进程：

- 服务 N 个 sandbox
- 每个 sandbox 是一个 **subject**
- 每个 subject 有自己的 policy、nft chain、DNS selector、Credential Vault
- 通过 Fastlet Actions Handler 协议管理：
  - `SET_BINDING`
  - `LIFECYCLE_HOOK`
  - `REMOVE_BINDING`

也就是说，Fast Sandbox 下不是“每个沙箱一个 egress”，而是：

```text
一个 Fastlet Pod
  └── 一个共享 egress
        ├── subject A：policy A + vault A
        ├── subject B：policy B + vault B
        └── subject C：policy C + vault C
```

## fail-closed 设计

egress 的关键原则是：

> 宁可拒绝流量，也不静默放行。

例如：

- 无法安装 nft/iptables 规则 → sidecar 退出
- policy 未准备好 → subject 保持 denying
- Vault lookup 失败 → 所有被拦截流量 fail-closed
- pinned CA 缺失 → MITM addon down
- DNS 解析或安装失败 → 返回 `SERVFAIL`，而不是给出不可用的成功响应

## 不适合的场景

- 不支持与透明 service mesh sidecar（Istio/Envoy）共存
- gVisor 不支持 egress 所需的 nftables 特性，应使用 Kata
- 透明 MITM 主要覆盖 80/443；额外端口是实验性能力
- 仅 TCP 支持端口级规则，UDP/QUIC 主要依赖 DNS 租期

## 一句话总结

`components/egress` 是 OpenSandbox 的**出站安全与凭据代理层**：

> 用 DNS 和 nftables 控制沙箱能访问哪里，用透明 MITM 控制 L7 内容，用 Credential Vault 让沙箱使用凭据但永远看不到密钥。