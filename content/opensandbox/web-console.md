---
title: OpenSandbox 控制台
slug: web-console
description: OpenSandbox 开发者控制台：React SPA + FastAPI BFF，提供租户与管理员的 sandbox 管理、日志、终端与平台状态视图。
category: opensandbox
order: 120
draft: false
---

# OpenSandbox 控制台

`console` 是 OpenSandbox 的**开发者控制台**，用于通过 Web UI 管理 sandbox，而不是直接调用 SDK 或修改 Lifecycle API。

它的定位是：

> **React SPA + FastAPI BFF** 的独立控制台，面向租户开发者和平台管理员。

## 组成

| 目录 | 作用 |
|---|---|
| `web/` | 前端 React SPA，基于 Vite + Ant Design |
| `bff/` | 后端 BFF，基于 FastAPI |
| `k8s/` | Kubernetes 示例 Deployment / Service / Ingress / Secret / RBAC |
| `docs/` | 架构、配置、API、部署、功能矩阵文档 |
| `scripts/` | 辅助脚本，例如从 ConfigMap 提取 `tenants.toml` |

## 核心功能

### 1. 租户开发者功能

租户使用 tenant API key 登录 BFF，只能看到自己 namespace 的 sandbox。

支持：

- sandbox 列表、筛选、详情
- 创建 sandbox
- 续期、删除
- 查看 endpoint
- 查看 runtime logs
- 彩色日志展示
- pause / resume
- snapshots 查看与删除
- runtime / TTL summary
- Web Shell / PTY

### 2. 管理员功能

管理员使用独立的 `BFF_ADMIN_TOKEN` 登录，不复用 tenant key。

支持：

- 跨租户 sandbox 列表
- runtime stats
- admin sandbox 操作
- snapshots 管理
- diagnostics logs / events
- Pools 查看
- K8s workloads / events（需开启 `BFF_K8S_PROBE_ENABLED` 和 RBAC）
- component health
- platform summary
- version 信息

## BFF 的作用

BFF 是控制台的核心安全边界。

它负责：

- tenant/admin 登录
- 维护 httpOnly session
- 解析当前 tenant
- 在服务端保存 tenant API key
- 代理 Lifecycle API 请求
- 为响应添加 `runtimeSummary`
- 聚合管理员跨租户列表
- 代理 execd PTY / Shell
- 可选读取 node-agent / OSS archive logs
- 可选读取 Kubernetes 只读信息

浏览器端不会拿到 Lifecycle API key。

## 认证模型

```text
租户开发者
  tenant API key
    ↓
  BFF tenant session
    ↓
  Lifecycle API（使用该 tenant 的 key）

平台管理员
  BFF_ADMIN_TOKEN
    ↓
  BFF admin session
    ↓
  按 tenant key 服务端轮换 / 聚合
```

这是 BFF session auth，不是让浏览器直接持有 API key，也不是 OSEP Phase 1 server RBAC 方案。

## 与 Lifecycle Server 的关系

console 不替代 Lifecycle Server。

```text
Web SPA
  ↓
Console BFF
  ↓
Lifecycle Server /v1
  ↓
Sandbox runtime
```

Lifecycle Server 仍是：

- sandbox 生命周期的 source of truth
- 权限与 tenant context 的校验方
- 创建、删除、续期、pause/resume 的执行方

BFF 只是服务端代理和聚合层。

## 重要边界

- **Pool API 不是 tenant-isolated**：UI 中明确标注为平台级能力。
- 启用 `[tenants]` 后，没有全局 `server.api_key`。
- tenant key 不进入前端 bundle 或 `localStorage`。
- admin token 不进入前端构建产物。
- console MVP 不包含 PostgreSQL history / usage / image stats。
- console MVP 不改 Lifecycle Server 的认证体系。
- Helm chart 尚未作为 umbrella chart 的 subchart 打包，目前以独立 Deployment 形式交付。

## 总结

`console` 是 OpenSandbox 的**运维和管理界面**：

> 前端提供可视化操作，BFF 在服务端安全代理 Lifecycle API 并执行 tenant/admin 权限边界，管理员还能查看平台级和 Kubernetes 层面的状态。

它适合用于本地演示、平台内部管理界面，以及作为后续更完整控制台 MVP 的基础。