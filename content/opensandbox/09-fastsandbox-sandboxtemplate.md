---
title: 沙箱模板
slug: fastsandbox-sandboxtemplate
description: 在OpenSandbox的FastPath中，存在沙箱模板的概念。
category: opensandbox
order: 9
draft: false
---

# 沙箱模板

在OpenSandbox的FastPath中，存在沙箱模板的概念。

沙箱模板，模板的存在有如下意义：
- 方便管理： 同一类沙箱只需要创建一次模板，方便复用，沙箱只需要从沙箱模板进行恢复即可。
- 避免冷启动：避免所有同类沙箱都进行一次冷启动。并且先创建模板，而后续创建沙箱，直接使用该模板，这样避免了创建沙箱热路径中进行冷启动。


## 模板构建

模板构建过程：拉取OCI镜像、解包成rootfs、真实启动一次guest、跑init、等待业务进程就绪，做完整快照（rootfs + vmstate + memory）。这样就将沙箱就绪状态制成了沙箱模板，恢复后，不用重跑init，直接从快照恢复。

```
SandboxTemplate (same namespace)
  └── Pod <template>-build-<generation>   [controller ownerRef]
        labels: sandbox.fast.io/sandboxtemplate=<name>
                sandbox.fast.io/template-namespace=<ns>
                sandbox.fast.io/generation=<gen>
        SA: sandbox-template-builder  (+ Role/RoleBinding: pods/patch)
        nodeSelector: sandbox.fast.io/kvm=true
```


沙箱模板构建过程：
1. 通过osb cli或sdk等发起创建模板的请求。
```sh
osb template create \
  --image swr.cn-north-4.myhuaweicloud.com/ddn-k8s/docker.io/library/python:3.12 \
  --publish s3://sandbox-images/publish \
  --format native \
  --entrypoint=tail \
  --entrypoint=-f \
  --entrypoint=/dev/null \
  --resource cpu=1 \
  --resource memory=256Mi \
  --resource disk=1Gi \
  --metadata purpose=fast-sandbox-smoke \
  -o json
{
  "template_id": "tpl-cf6d119b-4ecb-4559-a662-63e599dce451",
  "image": "swr.cn-north-4.myhuaweicloud.com/ddn-k8s/docker.io/library/python:3.12",
  "status": "Pending"
}
```
2. opensandbox-server收到创建沙箱模板的请求，由`FastSandboxTemplateService.create_template`进行处理。
    - 向PostgreSQL数据库中插入一条沙箱模板记录
    - 向k8s发起请求，创建一个SandboxTemplate 
```python
class FastSandboxTemplateService:
    """Template catalog + SandboxTemplate CRD orchestration for fsb."""
    def create_template(self, request: CreateFsbTemplateRequest) -> FastSandboxTemplateRecord:
        template_id = f"tpl-{uuid.uuid4()}"
        record = FastSandboxTemplateRecord(
            template_id=template_id,
            namespace=namespace,
            crd_name=template_id,
            spec=spec,
            metadata=dict(request.metadata or {}),
            phase=FastSandboxTemplatePhase.PENDING,
            created_at=now,
            updated_at=now,
        )
        self._repo().create(record)
        try:
            # 创建SandboxTemplate CR，向k8s发起创建请求
            # 剩下的交给fast-sandbox controller调谐处理
            self._kubernetes().create_custom_object(
                GROUP, VERSION, namespace, PLURAL, self._build_crd(record)
            )
```
沙箱模板示例：
```yaml
apiVersion: sandbox.fast.io/v1alpha2
kind: SandboxTemplate
metadata:
  name: ai-office-sandbox
  namespace: fast-sandbox
spec:
  image: registry.example.com/sandbox:v1.0.21
  kernel: vmlinux.bin
  machine:
    vcpu: "2"
    memory: "2Gi"
  entrypoint:
    - /opt/gem/run.sh
  execd: ghcr.io/opensandbox/execd:v1.0.21
  init: /usr/local/sbin/sandbox-init
  envs:
    - name: SANDBOX_MODE
      value: office
  readiness:
    probe: tcp://127.0.0.1:44772
    warmupSeconds: 60
  output:
    rootfsSize: "30Gi"
    format: native
    # 配置了平台 Artifact 存储时，publish 是可选的
    publish: s3://sandbox-images/publish
    publishSecretRef:
      name: sandbox-images-readwrite
```


3. k8s fast-sandbox controller对`SandboxTemplate`进行调谐处理。`SandboxTemplateReconciler` 是 golden-image 构建的声明式控制器：它把`SandboxTemplate` CR 收敛为一个特权 build Pod，由`sandboxtemplate-builder` Pod 执行实际构建，然后只读取 Pod 自报告的 annotation，把 manifestRef、artifactDigest、构建阶段和 condition 投影回模板状态。控制器本身不构建镜像，也不拉取 artifact。

```text
SandboxTemplate CR（spec）
  → 控制器在 KVM 节点上创建一个特权构建 Pod
  → convert：OCI 层 → 稀疏 ext4 rootfs + 运行时注入（execd/init/envs）
  → validate-boot：冷启动 + guest 就绪状态
  → snapshot：暂停 → 完整快照（vmstate.snap + memory.snap）→ 恢复校验
  → manifest.json + SHA256SUMS（内容寻址）
  → publish：s3://<publish>/<sha256(manifest)[:16]>/… + index/<sha256(image)>.json
  → 在 CR 上记录 status.manifestRef / status.artifactDigest
  → runtime-agent PullImage/PinImage 解析 SandboxSpec.Image → 恢复
```


### 前置条件

| 项目 | 要求 |
|------|-------------|
| KVM 构建节点 | 带有 `sandbox.fast.io/kvm=true` 标签、暴露 `/dev/kvm` 和 `/dev/net/tun` 的节点；构建 Pod 通过 nodeSelector 固定到这些节点 |
| 对象存储 | S3 兼容存储桶（MinIO/OSS/S3）；构建器可访问 |
| 发布凭据 Secret | 位于**模板所在 Namespace** 中、样式类似 `imagePullSecrets` 的 Secret，包含键 `accessKeyId`、`secretAccessKey`、`endpoint`、`region` |
| Builder RBAC | 自动配置：首次构建时，控制器在模板所在 Namespace 中创建 `sandbox-template-builder` ServiceAccount + Role（`pods/patch`）+ RoleBinding |
| Pod 安全 | 模板所在 Namespace 必须允许**特权** Pod（例如 PodSecurityAdmission `allow` privileged），以便构建器挂载 `/dev/kvm` 和 `/dev/net/tun` |
| 控制器 | SandboxTemplate Reconciler 必须正在运行（它驱动构建 Pod 和状态） |

构建器镜像为 `build/Dockerfile.sandboxtemplate-builder`（oci2rootfs、firecracker v1.16.1、内嵌 guest 内核、OverlayBD 工具链、aws CLI v2）。

使用 `make images COMPONENT=sandboxtemplate-builder` 构建它。Builder 和 runtime-agent 从同一个 Artifact 镜像复制 OCI 工具；请为两者将 `OCI_TOOLS_IMAGE` 设置为相同的已发布 digest。相关命令请参见 [OCI 镜像构建](overlaybd-oci-sandboxes.md#1-准备-pool)。


### 字段参考

#### `spec.image`

必填。要转换的 OCI 镜像引用，例如 `registry.example.com/sandbox:v1.0.21`。该字符串原样成为**消费侧寻址键**：`SandboxSpec.Image` 必须逐字节一致（不添加默认 tag、不固定 digest、不做裁剪）——发布的索引以 `sha256(image)` 原样为键，两侧都会拒绝空引用。

#### `spec.kernel`

必填。嵌入构建器镜像中的 guest 内核名称（`/usr/local/share/firecracker/<name>`，默认 `vmlinux.bin`；`KERNEL_NAME`/`KERNEL_URL` 构建参数会固定它）。该内核是**构建时资产**：节点从不预装它，恢复过程也不会启动内核。其 digest 记录在 manifest 中，用于兼容性匹配。

#### `spec.machine`

黄金镜像的参考机器配置——即创建快照时使用的 CPU/内存。恢复要求内存与快照相同（Firecracker 会拒绝不同的 `mem_size_mib`），因此请求内存必须 ≥ 此值。两者都是 Kubernetes 资源数量。

| 字段 | 默认值 | 含义 |
| --- | --- | --- |
| `machine.vcpu` | `"1"` | 快照 VM 的 vCPU 数 |
| `machine.memory` | `"2Gi"` | 快照 VM 的 guest 内存 |

#### `spec.entrypoint`

可选。guest 业务命令，以 argv 列表形式给出；为空时默认为 `["tail", "-f", "/dev/null"]`（Sandbox 作为环境保持存活，工作通过 execd/SDK 驱动）。显式值会完全替换默认值。运行时 `CreateSandboxRequest.entrypoint` 会覆盖模板中的值。

#### `spec.execd`

可选。OpenSandbox execd 镜像，其运行时文件会在构建时注入 guest rootfs。设置后，guest init 会将 execd 的 `/ping` 作为默认就绪状态门控。

#### `spec.init`

可选。注入的 guest PID 1 在 rootfs 内的路径；为空时默认为 `/usr/local/sbin/sandbox-init`。init 脚本携带就绪状态标记（`SANDBOX_READY`）、心跳循环（`SANDBOX_HEARTBEAT`）、挂载、环境变量和入口点。它在快照恢复后**不会**重新运行——这就是就绪状态和网络被烘焙进快照的原因。

#### `spec.envs`

可选。逐字写入 `/etc/sandbox-init.env` 的字面量 `EnvVar` 数组。不支持 `valueFrom`。源镜像自身的 OCI `Config.Env`（合并后的 Dockerfile `ENV`）会像容器 Runtime 那样被继承；此处同名环境变量会覆盖继承的值。请勿在此放置机密信息——它们会原样发布到 manifest 中；凭据请使用 `publishSecretRef`。

#### `spec.egressMitmCertificate`

可选。将 **egress MITM 代理 CA 证书**烘焙进黄金镜像（OSEP-0022），使 guest 从首次启动起就针对固定的 CA 校验 HTTPS——Sandbox 创建时不会交付任何内容。

```yaml
spec:
  egressMitmCertificate:
    secretRef:
      name: opensandbox-mitm-ca   # 模板所在 Namespace 中的 Secret
    key: ca.crt                   # 默认值；仅包含证书条目
```

| 字段 | 默认值 | 含义 |
| --- | --- | --- |
| `egressMitmCertificate.secretRef.name` | —（必填） | 承载证书的 Secret；必须位于模板所在 Namespace |
| `egressMitmCertificate.key` | `ca.crt` | 保存 PEM 证书的 Secret 数据条目；**仅此键**会被挂载到构建 Pod |

行为：

- 控制器将配置的单个键（volume `Items`）投射到构建 Pod；Secret 的其余部分（例如 CA 私钥）绝不会进入构建。构建器只接受完全由 PEM `CERTIFICATE` 块组成的条目——私钥、其他 PEM 块以及尾部非 PEM 数据都会被拒绝——并对其进行重新编码（规范化 PEM）后烘焙，因此发布的字节正是 lineage 指纹所覆盖的内容。它不会校验 CA 约束（`BasicConstraints CA:TRUE`），因此该条目必须持有正确签发的 CA 证书。
- 构建器将证书写入 rootfs 的 `/opt/opensandbox/mitmproxy-ca-cert.pem`（execd 引导脚本监听的路径），并在 `spec.envs` 之后设置信任门控（`OPENSANDBOX_EGRESS_MITMPROXY_TRANSPARENT=true`）和 `MITM_CA_STABILIZE_WINDOW=0`，以确保它们优先生效（CA 是静态烘焙进 VM rootfs 的，而非由 sidecar 动态导出，因此无需等待默认的 15 秒稳定窗口）。
- 构建器将烘焙的 CA 公钥身份记录到 manifest 的 lineage 中（`platform.egressMitmCA`）：针对每个 `CERTIFICATE` 块，记录 `certSha256`（证书 DER 的 SHA-256——与 `/healthz` 上暴露的 egress 固定 CA 指纹逐字节匹配，这正是模板↔Pool 固定不匹配变得可校验的方式）、`spkiSha256`（密钥身份，在使用同一密钥重新签发时保持稳定）以及 `notAfter`。仅记录指纹——绝不记录 Secret 引用、私钥或证书字节；未设置此字段时该记录缺失（消费方将其视为“未知”并跳过比较）。请参见 [Artifact manifest 参考](artifact-manifest-reference.md)。
- 在构建的快照启动阶段，引导程序会将 CA 安装到 guest 信任存储（`update-ca-certificates` / `update-ca-trust`，以及 NSS 和 JDK keystore），构建合并的 bundle（根证书 + MITM CA），并导出 `NODE_EXTRA_CA_CERTS`、`REQUESTS_CA_BUNDLE`、`SSL_CERT_FILE`。这些 rootfs 写入和进程环境变量都是黄金镜像的一部分，因此恢复后的 Sandbox 在 egress 重启和暂停/恢复期间都信任该 CA。
- 该 CA 是集群级的（每次部署一个 Secret）：一个烘焙好的模板适用于每个 Pool 的 egress——该字段与 Pool 无关。
- 要求设置 `spec.execd`（信任安装逻辑位于引导脚本中）；缺少它时构建会失败——证书虽然可以烘焙，但永远不会被信任。

#### `spec.readiness`

定义何时认为 guest 已为快照做好准备。

| 字段 | 默认值 | 含义 |
| --- | --- | --- |
| `readiness.probe` | empty | 自定义门控，最先检查：`tcp://host:port` 或 `cmd://<command>` |
| `readiness.warmupSeconds` | `60` | 基于时间的回退预热（最小为 0） |
| `readiness.healthCheck` | empty | 回退健康检查命令；为空时使用源镜像的 `CMD-SHELL` |

优先级：自定义 `probe` → execd `/ping`（注入 execd 时）→ `warmupSeconds` + `healthCheck`。

#### `spec.output`

| 字段 | 必填 | 默认值 | 含义 |
| --- | ---: | --- | --- |
| `output.rootfsSize` | Yes | `"30Gi"` | 生成的 `rootfs.ext4` 的逻辑容量（Kubernetes quantity）。对 oci2rootfs 会向**上**取整到 SI GiB（`30Gi` → 33G → 约 30.7 GiB 稀疏文件） |
| `output.format` | Yes | `overlaybd` | S3 兼容存储使用 `native`；`overlaybd` 要求显式的 `oci://` 目标 |
| `output.mode` | No | `Full` | 与 `format: native` 一起设置为 `RootfsOnly`，可启动并探测转换后文件系统的私有副本，然后发布原始磁盘而不包含 RAM 或 VM 状态。构建成功时报告 `status.mode: RootfsOnly`。 |
| `output.publish` | No for native; yes for OCI | platform store for native | `format: native` 的 S3 兼容目标，例如 `s3://sandbox-images/publish`。OverlayBD 要求 `oci://registry/repository`（不带 tag 或 digest，系统为每次构建生成 UUID）以及注册表凭据 Secret。对于 native 输出，为空时默认为平台 Artifact 存储（`fast-sandbox-artifact-store` ConfigMap）；非空值必须等于该存储，否则构建会以 `InvalidOutput` 条件失败，从而避免模板静默发布到没有节点 agent 读取的位置。按 digest 寻址发布；除非设置 `SANDBOX_TEMPLATE_ALLOW_NO_PUBLISH=1`，否则构建器本身会拒绝在目标为空时运行 |
| `output.publishSecretRef` | No | — | 模板所在 Namespace 中写入凭据 Secret 的名称（`accessKeyId`/`secretAccessKey`/`endpoint`/`region`）；控制器将其挂载到构建 Pod，构建器以文件形式读取这些键（绝不通过环境变量注入）。缺少它时，构建依赖平台级凭据（IRSA/节点元数据）。Runtime 节点使用**独立的**只读凭据读取——写入密钥绝不会到达它们 |
| `output.prime` | No | — | 预留：构建成功后对种子节点缓存进行预热；尚未实现 |

平台存储来自 `fast-sandbox-artifact-store` ConfigMap（`store`/`endpoint`，请参见[配置参考](../reference/configuration.md#artifact-存储)），控制器会挂载它（每次构建时读取）并注入构建 Pod：构建端点与 `spec.output.publish` 不会再与节点 agent 拉取的内容发生偏差。

### 沙箱模板构建执行器sandboxtemplate-builder
`cmd/sandboxtemplate-builder`是`SandboxTemplate`的构建执行器——一个在特权 Pod 中一次性运行的离线流水线，把 OCI 源镜像烘焙成可直接恢复的 golden image artifact 集合，发布到对象存储或 OCI registry，并把结果回报给控制器。它不在 Sandbox 创建路径上，而是创建前的“制镜像”阶段。


#### builder 侧的 native 流水线：
构建沙箱模板发布到对象存储。
1. 选择 Firecracker/内核，读取注入的 `SANDBOX_TEMPLATE_SPEC`。
2. ==拉取源 OCI 镜像==，得到 source digest。
3. ==用 oci2rootfs 把层转换为稀疏 ext4 rootfs，并注入 execd、init、envs==、可选 MITM CA。
4. ==冷启动 VM，等待配置的就绪条件。==
5. 执行 freeze/thaw guest-control 探测，==创建 vmstate.snap 与 memory.snap==，并做恢复后心跳校验。
6. 生成 manifest.json 和 SHA256SUMS。
7. 上传顺序必须是：artifact + checksums → manifest → image index，避免消费者看到半发布产物。
8. patch 自身 Pod 的三个注解：sandbox.fast.io/manifest-ref、sandbox.fast.io/artifact-digest 和 artifact mode。

交付产物：
- Full 模式： 在`s3://<publish>/<sha256(manifest)[:16]>/`下应包含：rootfs.ext4、vmstate.snap、memory.snap、SHA256SUMS、
manifest.json。
```text
s3://sandbox-images/publish/
├── <sha256(manifest)[:16]>/          # 每次构建的 digest 命名空间
│   ├── rootfs.ext4                   # 稀疏 ext4（native 文件名：rootfs.img）
│   ├── vmstate.snap
│   ├── memory.snap
│   ├── SHA256SUMS                    # 审计副本
│   └── manifest.json                 # 最后上传（提交点）
└── index/<sha256(image)>.json        # 镜像 → 最新的 manifestRef，最后写入者胜出
```
- RootfsOnly 模式： 只发布 rootfs.ext4、SHA256SUMS 和 manifest.json，不包含快照文件。


#### builder 侧的 OCI/OverlayBD 流水线

1. 校验仓库格式、准备 .dockerconfigjson、解析源镜像 digest、注入 runtime。
2. 调用 fsb-vm build 完成磁盘转换、冷启动、就绪等待、guest-control 探测和快照。
3. 调用 fsb-vm push 发布，并要求返回完整的 manifestRef 和 artifactDigest，否则不能写 status。见 cmd/sandboxtemplate-builder/oci_template.go:61、cmd/sandboxtemplate-builder/oci_template.go:179。
4. 每次构建生成 UUID，发布 <uuid>_rootfs 和 <uuid>_snapfiles 两个 tag；status.manifestRef 指向不可变 snapfiles 引用。








## 构建生命周期

- **状态机**：`Pending` → `Building` → `Succeeded` / `Failed`。成功时会记录 `status.manifestRef`（发布的 manifest URI）和 `status.artifactDigest`（manifest 文档的 sha256），以及 `LastBuildTime` 和 `BuildSucceeded=True` 条件。
- **重建**：编辑 spec —— generation 递增会触发新构建。构建过程中的 spec 变更会立即删除旧的构建 Pod（并发的特权构建不会堆叠）。重新应用未更改的 spec 不会启动另一次构建。对于 OCI 输出，每个新构建 Pod 都会在声明的仓库中发布一个新的 UUID 模板对；控制器重试会复用该 Pod 中已存储的 UUID。构建成功后请使用新的 `status.manifestRef`；之前发布的模板对保持不变。
- **构建 Pod** 在模板自身的 Namespace 中以 `<template>-build-<generation>` 运行，归模板所有（删除模板会通过垃圾回收器级联删除其 Pod），固定到 `sandbox.fast.io/kvm=true` 节点并透传 `/dev/kvm` 和 `/dev/net/tun`；其截止期限为 2 小时，Pending 超时为 10 分钟（缺少 KVM 节点时构建会失败，而不会永远挂起）。完成的 Pod 会保留 24 小时以供检查注解，随后由控制器回收。
- **诊断**：构建失败会在条件中显示容器退出原因/消息；Pod 日志（`kubectl -n <namespace> logs <build-pod>`）带有各阶段耗时（`pullMs`、`bootToReadyMs`、`snapshotCreateMs`、`restoreToHeartbeatMs`、`manifestMs`……）。