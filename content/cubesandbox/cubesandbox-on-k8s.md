---
title: CubeSandbox 部署到 Kubernetes 集群
slug: cubesandbox-on-k8s
description: CubeSandbox 从 v0.6.0 起的 Kubernetes 部署形态：控制面与计算面组件、混合部署建议、双调度器的资源视图冲突与规避方案。
category: cubesandbox
order: 110
draft: false
---

# 部署CubeSandbox到k8s集群

实际上，并不推荐将CubeSandbox部署到k8s集群中，更推荐直接部署到裸金属服务器中，由CubeSandbox直接进行多机集群部署。当前CubeSandbox自v0.6.0版本开始支持k8s部署，这一版起，Cube的控制面组件与计算节点均可通过Helm Chart直接部署到K8s集群。但存在一些问题。

> [Cube Sandbox v0.6.0：K8s 部署、Volume 框架领衔，六大能力全面走向生产](https://cubesandbox.com/zh/blog/posts/2026-07-24-cubesandbox-v0.6.0-release#k8s-%E9%83%A8%E7%BD%B2-%E6%8E%A7%E5%88%B6%E9%9D%A2%E7%BB%84%E4%BB%B6%E5%8F%8A%E8%AE%A1%E7%AE%97%E8%8A%82%E7%82%B9%E5%9D%87%E6%94%AF%E6%8C%81)
> [2026.07.24 Release v0.6.0](https://cubesandbox.com/zh/changelog/v0.6.0#k8s-%E9%83%A8%E7%BD%B2-%E6%94%AF%E6%8C%81%E5%9C%A8-k8s-%E4%B8%AD%E9%83%A8%E7%BD%B2-cube-%E7%9A%84%E6%8E%A7%E5%88%B6%E9%9D%A2%E7%BB%84%E4%BB%B6%E5%8F%8A%E8%AE%A1%E7%AE%97%E8%8A%82%E7%82%B9)

k8s无法感知沙箱资源占用，沙箱的调度由CubeMaster决定，由cubelet在本节点进行创建MicroVM沙箱，k8s调度器并不会进行沙箱调度。k8s调度的是数据节点cubelet，实际部署时，cubelet是DaemonSet。沙箱也不由kubelet进行管理。实际上，只是将CubeSandbox的各组件部署到k8s集群中，沙箱的调度创建与管理并不由k8s进行管理。


## 混合部署

如果考虑将CubeSandbox部署到k8s集群中，当前还是preview。建议的方式是[混合部署（K8s 控制面 + 物理机 / 虚拟机数据面）](https://cubesandbox.com/zh/guide/hybrid-deploy)。采用混合部署架构运行 CubeSandbox：控制面通过 Helm Chart 部署在 Kubernetes 集群中，数据面（计算节点）以独立宿主机模式部署在物理机、裸金属服务器或普通虚拟机（支持原生 KVM 或 PVM）上，并接入K8s控制面接受统一编排与代理。

**为什么选择混合部署？**

- 控制面云原生运维：cube-master、cube-templatecenter、cube-api、cube-ops、cube-proxy、cube-lifecycle-manager、cube-webui 等控制面与入口组件运行在 Kubernetes 中，天然获得多副本、滚动升级、自愈、监控与标准 Ingress/LB 接入能力。
- 数据面零 K8s 耦合：==计算节点直接运行在物理机或虚拟机上（不运行在Pod中）==，无需向 K8s 引入特权 cube-node DaemonSet，避免宿主机网络与 CNI（如 Cilium eBPF）或 Pod Security Admission 的冲突，也不受 kubelet 驱逐或 Pod 重建影响存量沙箱。

![image](https://cubesandbox.com/assets/hybrid-deploy-arch-zh.B8x50kuh.svg)

## Kubernetes部署

具体部署方法参考官方文档[Kubernetes 部署](https://cubesandbox.com/zh/guide/kubernetes/)，在已有Kubernetes集群上，用Helm Chart安装CubeSandbox（控制面 + 计算面）。这里不再赘述。区别于上面的混合部署方式，更建议采用混合部署，仅Kubernetes部署方式存在如下已知问题：

**已知问题：** 计算节点资源紧张时，Pod可能被K8s控制面错误驱逐，导致沙箱中断。

CubeSandbox沙箱调度流程： Cubelet启动时向CubeMaster注册为Cube节点（上报自身资源等） ——> CubeMaster维护自己的节点列表 ——> 创建沙箱请求到达时根据调度策略从Cube节点列表中选出一个 ——> 下发给该节点的Cubelet执行创建沙箱

把CubeSandbox部署在k8s后，k8s调度器决定cube-node Pod（Cubelet DaemonSet）调度到哪个k8s物理节点。 CubeMaster调度器决定沙箱调度到哪个Cube节点，Cubelet在本节点创建MicroVM沙箱。k8s不感知沙箱资源占用，节点资源紧张时k8s只看到cube-node Pod（看不到沙箱，沙箱不是Pod，是直接在宿主机上创建的MicroVM虚机），节点资源压力下可能错误被kubelet驱逐cube-node Pod而导致该节点的所有沙箱中断。两个调度器对同一台机器的资源视图不一致。

k8s调度器中的资源视图来自Pod spec，而CubeMaster调度器资源视图来自Cubelet节点上报的资源信息，两者不一致。


**规避方案：** K8s调度限制在"节点级"，沙箱交给CubeSandbox。建议计算面Pod的CPU/内存limit给足或不限，把装箱交给Cube自己的overcommit和物理负载保护；K8s只负责这个节点是否运行Cubelet。


### 架构说明

#### 总体分层

| 层级                 | 组件                     | Kubernetes 形态                                    | 主要职责                                                                              |
| -------------------- | ------------------------ | -------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 控制面               | CubeMaster               | Deployment + Service + Secret + PVC/hostPath       | 节点注册、模板/rootfs artifact、内置 DB migration、调度/元数据                        |
| 控制面 API           | CubeAPI                  | Deployment + Service                               | 对外 E2B 兼容 HTTP API；读写 MySQL；访问 CubeMaster                                   |
| 运维后端             | CubeOps                  | Deployment + Service                               | JWT 运维 API + WebUI SDK；监听 `0.0.0.0:3010`；读写 MySQL；访问 CubeMaster          |
| 管理入口             | WebUI                    | Deployment + Service + ConfigMap                   | 静态控制台；`/opsapi/`、`/cubeapi/v1/` 反代到 CubeOps（依赖 `cubeOps.enabled`） |
| 运维入口             | cubemastercli            | Deployment                                         | `kubectl exec` 用 CLI；注入本 Release 的 CubeMaster endpoint                        |
| 依赖存储             | MySQL / Redis / MinIO    | 内置 StatefulSet 或第三方                          | 业务数据 / Proxy 与 lifecycle 状态 / S3 Volume 后端                                   |
| 计算面 · 运行时     | `cube-node`（Big Pod） | 原生 `apps/v1` DaemonSet                         | `wait-node-prep` init + 内嵌 network runtime 的 cubelet + 可选 egress / s3lvol      |
| 计算面 · 产物       | `cube-node-installer`  | 原生 `apps/v1` DaemonSet                         | 将 shim / kernel / guest 安装到宿主机 toolbox                                         |
| 计算面 · 节点引导   | `cube-node-bootstrap`  | 原生 `apps/v1` DaemonSet                         | `wait-pvm-host`、`cube-node-init`、写 `node-prep-ready`                         |
| 计算面 · PVM 宿主机 | `cube-node-pvm`        | 原生 `apps/v1` DaemonSet（仅 `placement.pvm`） | PVM host kernel 安装（可 reboot）；管理 L0 污点并写指纹                               |
| 数据面入口           | CubeProxy + 集群 DNS     | Deployment；可选改写 CoreDNS                       | HTTP/HTTPS sandbox 入口；`*.domain` 泛解析                                          |
| 生命周期             | cube-lifecycle-manager   | Deployment + ClusterIP                             | sandbox pause/resume；经 Redis 发现 Proxy 副本                                        |

默认完整部署：

```mermaid
flowchart TB
  subgraph CP["Control Plane · placement.controlPlane"]
    CM["cube-master"]
    API["cube-api"]
    OPS["cube-ops"]
    WEB["cube-webui"]
    CLI["cubemastercli"]
    MYSQL[("MySQL")]
    REDIS[("Redis")]
    MINIO[("MinIO")]
    PROXY["cube-proxy"]
  end

  subgraph CLUSTER["Cluster DNS"]
    KDNS["CoreDNS · *.cube.app → Proxy Service"]
  end

  subgraph PVMN["PVM nodes · placement.pvm"]
    PVMDS["cube-node-pvm"]
    PVMREADY["pvm-host-ready fingerprint"]
  end

  subgraph COMPUTE["Compute · placement.compute"]
    subgraph BOOT["cube-node-bootstrap"]
      WAITPVM["init: wait-pvm-host"]
      NINIT["init: cube-node-init"]
      READY["write node-prep-ready"]
    end
    subgraph INST["cube-node-installer"]
      ART["shim / kernel / guest → toolbox"]
    end
    subgraph NODE["cube-node Big Pod"]
      WAIT["init: wait-node-prep（就绪后退出）"]
      RUN["cubelet + embedded network runtime"]
      EG["cube-egress + cube-egress-net"]
      S3L["optional cube-s3lvol"]
    end
  end

  WEB -->|"/opsapi /cubeapi/v1"| OPS
  WEB -->|"/sandbox/"| PROXY
  CLI --> CM
  OPS --> CM
  OPS --> MYSQL
  API --> CM
  API --> MYSQL
  CM --> MYSQL
  CM --> REDIS
  CM --> MINIO
  RUN --> MINIO
  PROXY --> REDIS
  PROXY --> CM
  KDNS --> PROXY
  PVMDS --> PVMREADY
  PVMREADY --> WAITPVM
  WAITPVM --> NINIT
  NINIT --> READY
  READY --> WAIT
  WAIT --> RUN
  ART --> RUN
  RUN --> CM
  EG --> RUN
```

#### 资源与镜像职责

##### 控制面

| 资源                    | Chart 模板                                                                                                       | 说明                                                                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `cube-master`         | `templates/master.yaml`                                                                                        | `images.master`；挂载 Chart 渲染的 `conf.yaml`；内置 schema migration                                                   |
| `cube-master-config`  | `templates/master-config-secret.yaml`                                                                          | `files/cube-master/conf.yaml` 渲染结果                                                                                    |
| `cube-master-storage` | `master.yaml` / `master-pvc.yaml`                                                                            | 默认 PVC；可选 existingClaim / hostPath / emptyDir                                                                          |
| `cube-api`            | `templates/api.yaml`                                                                                           | `images.api`（外部 E2B）                                                                                                  |
| `cube-ops`            | `templates/ops.yaml`                                                                                           | `images.ops`；ClusterIP；bind `0.0.0.0:3010`                                                                            |
| `cubemastercli`       | `templates/cubemastercli.yaml`                                                                                 | `images.cubemastercli`                                                                                                    |
| `cube-webui`          | `templates/webui.yaml`                                                                                         | `images.webui` + nginx ConfigMap（上游 CubeOps）                                                                          |
| `cube-secret`         | `templates/secret.yaml`                                                                                        | MySQL / Redis / Proxy / MinIO 等密码                                                                                        |
| `volume-cos`（可选）  | `templates/volume-cos-secret.yaml`                                                                             | COS 凭证（`volume-cos.conf`）；`volumeCos.enabled` 时挂到 Master + Cubelet                                              |
| `volume-s3`           | `templates/secret.yaml`（内置 MinIO 自动填充）/ `templates/volume-s3-secret.yaml`（用户设置 `volumeS3.*`） | S3 凭证（`volume-s3.conf`）；启用内置 MinIO 或设置了 `volumeS3.endpoint` / `existingSecret` 时挂载到 Master + Cubelet |

##### MySQL / Redis / MinIO

| 模式         | 行为                                                                                                                                                                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 内置 MySQL   | `mysql.host=""` → StatefulSet + Headless Service；可配 `mysql.persistence.hostPath`                                                                                                                                                               |
| 第三方 MySQL | `mysql.host` 非空 → 不装内置 MySQL                                                                                                                                                                                                                  |
| 内置 Redis   | `redis.host=""` 且控制面或 Proxy 需要时安装                                                                                                                                                                                                          |
| 第三方 Redis | `redis.host` 非空 → 不装内置 Redis                                                                                                                                                                                                                  |
| 内置 MinIO   | `minio.enabled=true` → 部署 StatefulSet + Headless Service（`minio.*` 只负责部署 MinIO 本身；`rootPassword` 留空则自动生成）。若未设置 `volumeS3.endpoint` / `existingSecret`，Chart 从内置 MinIO 自动生成 S3 配置并写出 `volume-s3.conf` |
| 外部 S3      | `minio.enabled=false` 且设置 `volumeS3.endpoint` / `volumeS3.existingSecret` → 不部署内置 MinIO；`volume-s3.conf` 从 `volumeS3.*` 生成                                                                                                      |

##### 计算面：四个 DaemonSet

`cube-node` / `cube-node-installer` / `cube-node-bootstrap` 用 `placement.compute`（**不含** `allow-pvm-bootstrap`）。`cube-node-pvm` 用 `placement.pvm`（含 `allow-pvm-bootstrap`），因此非 PVM 节点不会拉取 `cube-pvm-host-bootstrap` 大镜像。

四条计算面（Big Pod / installer / bootstrap / PVM）均为原生 `apps/v1` DaemonSet。无状态控制面（master/api/ops/webui/proxy/lifecycle/cubemastercli）为原生 Deployment；MySQL/Redis/MinIO 继续使用原生 StatefulSet。

###### Big Pod：`cube-node`

- `hostNetwork: false`（Pod 网络）；原生 `apps/v1` DaemonSet。
- **initContainer**：`wait-node-prep`（指纹匹配后 **exit 0**，不作为常驻 sidecar）。
- 镜像 / 资源 / Pod template 变更会 **recreate** Big Pod（PodIP/netns 变化，存量沙箱中断）。详见 [升级](./upgrade.md)。
- **NodeID** = `spec.nodeName`；**Endpoint** = `status.podIP`。
- toolbox **整树** hostPath：`/usr/local/services/cubetoolbox`。

| 容器                                  | 镜像                    | 职责                                                                   |
| ------------------------------------- | ----------------------- | ---------------------------------------------------------------------- |
| `wait-node-prep`（init）            | `images.waitNodePrep` | 只读 hostPath `node-prep-ready` 自描述指纹；匹配后退出，主容器才启动 |
| `cubelet`                           | `images.cubelet`      | self-stage 后启动；包含内嵌 network runtime 和 CubeVS 工具             |
| `cube-egress` / `cube-egress-net` | 对应镜像                | 可选；透明出站 / TPROXY                                                |
| `cube-s3lvol`                       | `images.cubeS3lvol`   | 可选；SPDK NVMe/TCP target，用于 S3 CoW / 跨机快照                     |

**容器名 / volumeMount / securityContext / imagePullPolicy 变更同样 recreate**。

###### Installer：`cube-node-installer`

- 容器：`cube-shim-install` / `cube-kernel-install` / `cube-guest-install`。
- 把镜像里的 shim / kernel / guest **整目录换到** 宿主机 toolbox；换目录期间版本矩阵会短暂标「未完成」，成功后恢复正常。
- 可独立 RollingUpdate；日常升产物 **只 bump Installer 镜像**。

###### Bootstrap：`cube-node-bootstrap`

- init：`wait-pvm-host` → `cube-node-init`；主容器写 `node-prep-ready`。
- `wait-pvm-host`：看节点有没有 `allow-pvm-bootstrap`——有则等 PVM 宿主机就绪并记「本节点用 PVM guest」；没有则记「本节点用 bm guest」。
- 哨兵目录：`/var/lib/cube-node-bootstrap`（与 Big Pod 的 `wait-node-prep` / PVM DS 共享）。
- `hostPID: true`（`nsenter --target 1`）；低频变更；升 node-init **只 bump Bootstrap / nodeInit 镜像**。

###### PVM：`cube-node-pvm`

- 原生 `apps/v1` DaemonSet；仅当 `bootstrap.pvmHostKernel.enabled=true` 时创建；仅调度到 `placement.pvm`。
- `startupGate` 默认开启：目标节点指纹未就绪时，Helm pre-install/pre-upgrade Hook 写入 `cube.tencent.com/pvm-not-ready=true:NoSchedule`，再逐节点探针 CNI；指纹已匹配则不写该污点。
- 安装/升级前另有 cubevs CIDR Hook（weight `-110`）：`cubeNode.network.cidr`（默认 `172.16.0.0/18`）与集群 Service CIDR / ClusterIP 重叠则 fail-fast。
- init：`pvm-host-bootstrap`；mutate 严格按 ensure taint → 删除本 namespace/本 release/本节点依赖 Pod → invalidate → Lease → mutate/reboot。
- 成功路径按 write ready → verify live fingerprint → clear taint；主容器每 30 秒 reconcile 分裂态。
- 只有 PVM DaemonSet 容忍临时门闩。CNI、kube-proxy 须以 `Exists` 或显式 key 容忍门闩。PVM 保持 Pod 网络。
- 升 PVM 镜像 **只 bump `images.pvmHostBootstrap`**，不 recreate Big Pod。

为何拆成四个：产物安装与可 reboot 的 PVM 引导分离；非 PVM compute 节点不拉 PVM 大镜像；只升 Installer / Bootstrap / PVM 时可不碰 Big Pod template。

##### 节点上你会看到的标记

| 标记                           | 含义                                                                                                            |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| `pvm-host-ready`             | 宿主机 PVM 内核已按预期装好；内容带指纹，换核后必须对上当前 `uname` 才算就绪                                  |
| `effective-pvm`              | 本节点 guest 该用 PVM（`1`）还是 bm（`0`）；有 `allow-pvm-bootstrap` 且 host 就绪 → `1`，否则 → `0` |
| `node-prep-ready`            | bootstrap 预检通过，Big Pod 可以启动                                                                            |
| `/run/wait-node-prep.ready`  | 本轮 Pod 内临时标记，重启即没                                                                                   |
| toolbox 下「组件已就绪」标记   | 该组件 stage 成功，产物可被版本矩阵采集                                                                         |
| toolbox 下「组件正在替换」标记 | 正在换目录；矩阵会标未完成；成功后清除，失败会留下直到下次成功                                                  |

Guest 选核：先看 `effective-pvm`；没有则尽量保持节点上一次已在用的内核；再没有才用 Chart 首次安装默认（`cubeNode.pvmGuestKernel.enabled`）。

##### 数据面入口

| 资源                       | Chart 模板                                      | 职责                                                     |
| -------------------------- | ----------------------------------------------- | -------------------------------------------------------- |
| `cube-proxy`             | `templates/proxy.yaml`                        | sandbox HTTP/HTTPS；`placement.controlPlane`；Pod 网络 |
| `cube-lifecycle-manager` | `templates/lifecycle-manager.yaml`            | pause/resume；Proxy 经 Redis 发现副本                    |
| `cube-proxy-certs`       | `proxy.yaml`                                  | TLS：selfSigned / inline / existingSecret / certManager  |
| Service / Ingress          | `proxy-service.yaml` / `proxy-ingress.yaml` | ClusterIP；Ingress SSL passthrough，TLS 在 Proxy 终结    |
| cluster DNS                | `templates/cluster-dns.yaml`                  | 启用时把 `*.cubeProxy.domain` rewrite 到 Proxy Service |

CubeProxy 经 Redis 中的 owner 元数据转发到目标 compute 节点 sandbox。

##### cube-lifecycle-manager 高可用

chart 默认 `lifecycleManager.replicas=2` 且 `leaderElection.enabled=true`，以主备方式运行：每个副本都消费生命周期事件、处理恢复回调，由 Redis 租约选出的 leader 执行空闲扫描/销毁和过期注册清理；共享的沙箱状态只有 leader 会写。`replicas` 大于 1 却关闭选主会在 Helm 校验阶段失败。Terraform 一键部署默认同样是双副本主备。

leader 故障切换后，新 leader 按保守策略恢复共享状态：状态记录不一致的沙箱按安全的一侧记为 `paused`，下次请求照常 auto-resume。用户可见的影响见 [FAQ](faq.md)。

#### DNS

Chart **不**部署自有 CoreDNS。Proxy 启用且 `configureClusterDNS=true`（默认）时：

- Helm hook 将 `domain` / `*.domain` rewrite 到 `<release>-proxy.<ns>.svc.cluster.local`。
- `cubeNode.dns.sandbox.followNodeDns=true`：guest 跟随节点/集群 DNS。

```mermaid
sequenceDiagram
  participant Guest as sandbox guest
  participant CN as cube-node Pod
  participant KDNS as cluster CoreDNS
  participant PX as cube-proxy Pod

  CN->>KDNS: ClusterFirst
  Guest->>KDNS: followNodeDns
  KDNS-->>Guest: *.cube.app → CubeProxy Service
  Guest->>PX: HTTP/HTTPS
```

- 域名：`cubeProxy.domain`（默认 `cube.app`）。
- 平台禁止改 `kube-system/coredns` 时设 `cubeProxy.configureClusterDNS=false`。
- 外部客户端仍需自配公网/Private DNS 或 LB。

