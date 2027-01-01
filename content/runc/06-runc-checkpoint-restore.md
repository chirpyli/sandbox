---
title: runc checkpoint 与 restore
slug: runc-checkpoint-restore
description: 介绍 runc 基于 CRIU 的容器检查点与恢复：命令与选项、硬件与内核前置条件、跨主机热迁移（预拷贝与 lazy-pages）以及与虚拟机快照的差异。
category: runc
order: 6
draft: false
---

# runc checkpoint 与 restore

`runc checkpoint` / `runc restore` 借助 [CRIU（Checkpoint/Restore In Userspace）](https://criu.org/) 把运行中容器的进程状态转储为磁盘镜像，之后由新的 runc 进程在同一台或兼容主机上恢复执行。这与 [pause/resume](05-runc-pause-resume.md) 不同：pause 只是内存中的冻结，checkpoint 会把内存页、寄存器、fd、进程树等持久化为镜像文件；满足内核、CPU、挂载路径与外部资源一致等条件时，可在另一台主机上重建（热迁移）。

## 前置条件

- 编译 runc 时未启用 `runc_nocriu` 构建标签（默认启用），且宿主机安装了 `criu`。
- 内核开启 `CONFIG_CHECKPOINT_RESTORE`，并具备相应的 namespace、cgroup 支持。
- 容器所依赖的 rootfs、挂载卷与外部资源在恢复时仍能访问；跨主机恢复还要求内核版本、CPU 架构、挂载路径与设备状态基本一致，详见下文「跨主机恢复（热迁移）」。
- 需要 root 权限（或具备足够能力的 rootless 环境）。


## 命令用法

```bash
mkdir -p /tmp/busybox/rootfs
docker export $(docker create busybox) | tar -C /tmp/busybox/rootfs -xf -
runc spec
# 修改​config.json

# {
#         "ociVersion": "1.2.1",
#         //  OCI Runtime Specification 中 config.json 的进程配置对象，描述容器启动时创建的 init 进程（PID 1）
#         "process": {
#                 "terminal": false,
#                 "user": {
#                         "uid": 0,
#                         "gid": 0
#                 },
#                 "args": [  // 定义的是容器 init（PID 1）
#                         "sleep","3600"
#                 ],
#                 "env": [
#                         "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
#                         "TERM=xterm"
#                 ],
#                 "cwd": "/", // 指定进程的当前工作目录（current working directory）。"/" 指容器 rootfs 的根目录，不是宿主机的 /。可以理解为进程 execve 之前先执行了容器内的 cd /。
# // ...

# -d 分离运行时重定向 stdio，避免容器继承宿主终端 /dev/pts 导致 CRIU 无法转储
runc --root /tmp/runc-root run -d --keep --pid-file /tmp/mybox.pid mybox </dev/null >/dev/null 2>&1

runc --root /tmp/runc-root state mybox
# {
#   "ociVersion": "1.2.1",
#   "id": "mybox",
#   "pid": 218580,
#   "status": "running",
#   "bundle": "/tmp/busybox",
#   "rootfs": "/tmp/busybox/rootfs",
#   "created": "2027-01-01T13:24:31.705489255Z",
#   "owner": ""
# }

# 冻结并转储正在运行的容器
mkdir -p /var/lib/checkpoints/mybox /tmp/criu-work
runc --root /tmp/runc-root checkpoint --image-path /var/lib/checkpoints/mybox --work-path /tmp/criu-work mybox
# 查看checkpoint的输出
# runc checkpoint 输出的是 CRIU checkpoint 镜像文件，不是 OCI 镜像
# inventory.img：镜像清单和版本信息
# pstree.img：进程树结构
# core-*.img：各进程的寄存器、信号、syscall 等核心状态
# mm-*.img、vmas-*.img、pagemap-*.img、pages-*.img：地址空间、内存映射和内存页
# ids-*.img：进程的 uid/gid、namespace 等标识
# fs-*.img、files.img、fdinfo-*.img：文件描述符、打开文件、文件锁等
# mountpoints-*.img、tmpfs-dev-*.tar.gz.img：挂载点信息及 tmpfs 内容
# utsns-*.img、ipcns-var-*.img、timens-*.img、seccomp.img、cgroup.img：namespace、seccomp、cgroup 状态
# descriptors.json：runc 用于记录恢复时需要继承的外部文件描述符映射
root@slpc:/tmp/busybox# cd /var/lib/checkpoints/mybox/
root@slpc:/var/lib/checkpoints/mybox# ls
cgroup.img        fdinfo-2.img  ids-1.img         mm-1.img            pages-1.img  timens-0.img              tmpfs-dev-280.tar.gz.img  tmpfs-dev-283.tar.gz.img
core-1.img        files.img     inventory.img     mountpoints-13.img  pstree.img   tmpfs-dev-253.tar.gz.img  tmpfs-dev-281.tar.gz.img  utsns-12.img
descriptors.json  fs-1.img      ipcns-var-11.img  pagemap-1.img       seccomp.img  tmpfs-dev-271.tar.gz.img  tmpfs-dev-282.tar.gz.img
# 容器已停止运行
root@slpc:/var/lib/checkpoints/mybox# runc --root /tmp/runc-root state mybox
ERRO[0000] container does not exist

# 从镜像恢复（-d 分离运行；不加 -d 会前台等待，进程退出后销毁容器）
runc --root /tmp/runc-root restore -d --image-path /var/lib/checkpoints/mybox --work-path /tmp/criu-work -b /tmp/busybox --pid-file /tmp/mybox.pid mybox
```

## 常用选项

| 选项 | 适用命令 | 作用 |
|---|---|---|
| `--image-path <path>` | 两者 | CRIU 镜像目录，checkpoint 默认 `./checkpoint` |
| `--work-path <path>` | 两者 | CRIU 工作文件与日志目录，默认复用镜像目录 |
| `--leave-running` | checkpoint | 转储后不停止原容器 |
| `--pre-dump` / `--parent-path` | checkpoint | `--pre-dump` 仅转储内存信息并保持容器运行；`--parent-path` 指向上一轮镜像，须为相对 `--image-path` 的路径 |
| `--tcp-established` | 两者 | 支持已建立 TCP 连接的检查点与恢复 |
| `--ext-unix-sk` / `--file-locks` | 两者 | 支持外部 unix socket、文件锁 |
| `--lazy-pages` / `--page-server` / `--status-fd` | 两者 | 按需分页恢复/迁移：checkpoint 侧起 page server，就绪后向 `status-fd` 写入 `\0` |
| `--manage-cgroups-mode <mode>` | 两者 | cgroup 恢复策略：`soft`（默认）/ `full` / `strict` / `ignore` |
| `--lsm-profile <type>:<label>` | restore | 恢复时覆盖 AppArmor profile 或 SELinux label |

此外，可通过 OCI 注解 `org.criu.config` 指定 CRIU 配置文件（runc 默认额外读取 `/etc/criu/runc.conf`；置空可禁用）。

## 工作流程

```mermaid
sequenceDiagram
    participant U as 调用方
    participant R as runc
    participant C as CRIU
    participant P as 容器进程树

    Note over U,P: checkpoint
    U->>R: runc checkpoint --image-path <dir> <id>
    R->>P: 冻结容器（除非 --leave-running）
    R->>C: criu dump（进程树、内存、fd、namespaces）
    C->>C: 写入镜像文件
    R-->>U: 退出（容器通常处于 stopped）

    Note over U,P: restore
    U->>R: runc restore --image-path <dir> <id>
    R->>C: criu restore
    C->>P: 重建进程树与命名空间，恢复寄存器/内存
    R-->>U: 容器恢复运行
```

checkpoint 默认会在转储后停止容器并调用 `Container.Destroy()` 清理状态目录与 cgroup——这也是示例里转储后 `runc state` 报 `container does not exist` 的原因；加 `--leave-running` 可保留容器运行，加 `--pre-dump` 则只转储内存、容器继续运行。restore 时 runc 会按 bundle 的 `config.json` 重新准备 cgroup、namespaces 等外部环境，再由 CRIU 在其中重建进程状态。


`runc checkpoint` 输出的是 CRIU checkpoint 镜像文件，不是 OCI 镜像。`runc checkpoint` 输出的是 CRIU 私有的二进制镜像集合（inventory.img、pstree.img、pages-*.img、core-*.img、descriptors.json 等），只能由 runc restore/CRIU 读取，用来恢复进程运行状态。它不包含容器 rootfs 文件，也不符合 OCI 镜像布局。





## 跨主机恢复（热迁移）

把 checkpoint 镜像同步到另一台主机再 `runc restore`，就构成"暂停—搬家—恢复"的热迁移。难点不在命令本身，而在两台主机的环境必须等价。

迁移到其他机器时，需要同时打包 --image-path 目录、bundle 的 config.json、rootfs/卷以及必要的挂载环境，再执行 runc restore。

### 环境要求

| 条件 | 要求与说明 |
|---|---|
| 内核 | 源/目标主机内核版本与配置需兼容；CRIU 对内核版本校验严格，跨版本经常直接拒绝，目标机可先执行 `criu check` 自检 |
| CPU | 架构一致（x86_64 与 aarch64 不可混用），CPU 特性/指令集需覆盖容器进程已使用的指令 |
| bundle 与 rootfs | 目标机要有相同的 `config.json` 与 `rootfs`，且路径、挂载点、挂载传播、读写层内容一致；磁盘数据不在 CRIU 镜像内，需共享存储或 rsync/块设备同步 |
| 外部资源 | 已建立的 TCP 连接需 `--tcp-established`，外部 unix socket 需 `--ext-unix-sk`，文件锁需 `--file-locks`；GPU、设备、inotify 等不可迁移或受限 |
| 网络 | runc 不管理网络设备。带 veth 的容器跨主机恢复时，通常要把 network namespace 作为外部 namespace（`config.json` 中 network namespace 的 `path` 指向宿主机已有 netns），并在目标机按相同路径重建，否则对端 veth 不存在 |
| cgroup | 默认恢复到原 cgroup 路径；要换路径需两端都加 `--manage-cgroups-mode ignore` 并改容器 ID 或 `cgroupsPath` |
| LSM | AppArmor profile / SELinux label 需存在，或用 `--lsm-profile`、`--lsm-mount-context` 覆盖 |
| 权限 | 源机 checkpoint 与目标机 restore 都需要 root；rootless 场景 runc 会告警且未经充分验证 |

### 基本步骤

两台主机保持相同路径，以 `/tmp/busybox` 与 `mybox` 为例：

```bash
# 1. 源主机：转储（默认转储后销毁源容器）
runc --root /tmp/runc-root checkpoint \
  --image-path /var/lib/checkpoints/mybox --work-path /tmp/criu-work mybox

# 2. 同步镜像目录与 bundle 到目标主机
rsync -a /var/lib/checkpoints/mybox/ target:/var/lib/checkpoints/mybox/
rsync -a /tmp/busybox/ target:/tmp/busybox/

# 3. 目标主机：恢复（-d 后台运行；不加 -d 会前台等待容器退出）
ssh target 'runc --root /tmp/runc-root restore -d \
  --image-path /var/lib/checkpoints/mybox --work-path /tmp/criu-work \
  -b /tmp/busybox mybox'
```

镜像目录里的 `descriptors.json`、`mountpoints-*.img` 等记录了源主机的路径与 fd 信息，因此目标机的 bundle、挂载路径、工作目录必须与源机一致，否则 restore 会直接失败。


常见失败点

- **`runc state` 报 container does not exist**：checkpoint 成功后 runc 默认清理了状态目录与 cgroup，属正常现象；需要保留现场时用 `--leave-running` 或 `--pre-dump`。
- **内核版本不一致**：目标机先执行 `criu check`，并尽量保持与源机相同的内核版本与配置。
- **挂载/路径不一致**：rootfs 路径、bind mount 源路径、挂载传播标志不同都会导致恢复失败。
- **持有宿主终端或已删除文件**：pty 无法转储（示例用 `-d` 并重定向 stdio 规避），已 unlink 的文件需 `--link-remap`。
- **网络连接或外部命名空间**：已建立 TCP 需 `--tcp-established`，外部 socket 需 `--ext-unix-sk`，外部 network namespace 需在目标机按相同路径重建。

## 与虚拟机快照的区别

| | runc checkpoint（CRIU） | Firecracker / VM 快照 |
|---|---|---|
| 粒度 | 进程级：内存、fd、进程树、cgroup。普通 rootfs 的文件内容不会被复制进 checkpoint 镜像。镜像里的 fs-*.img、mountpoints-*.img 只是描述挂载和文件元数据，恢复时仍要求原来的 rootfs、挂载点和外部卷可访问且结构一致。 | 整机级：vCPU 寄存器、KVM 状态、guest 内存 |
| 依赖 | 内核与用户态资源需高度一致，对内核文件系统、设备支持有限制 | 要求相同 host kernel / CPU 模型；与 guest 内部进程无关 |
| 恢复内容 | 不保存 rootfs，需原卷仍可用。 | 不保存磁盘文件，需外部磁盘镜像仍在 |
| 输出物 | CRIU 私有的二进制镜像集合， CRIU 镜像目录：`inventory.img`、`pstree.img`、`core-*.img`、`pages-*.img`、`fs-*.img`、`descriptors.json` 等；不是 OCI 镜像，也不包含 rootfs。 | VM 快照状态文件与 guest 内存文件（如 Firecracker 的 snapshot 与 mem 文件）；磁盘镜像需另行保存 |

==CRIU 快照属于进程级冻结与重建，而非像 microVM 那样保存整台虚拟硬件的状态==，因此对内核版本、挂载拓扑和某些内核特性（如部分文件系统、GPU 设备）更敏感。如果要在 checkpoint 中保存容器可写层，需要额外做文件系统备份或同步，例如对 rootfs/overlay upperdir 做 tar、rsync，或使用共享存储/卷快照；CRIU 本身不负责这件事。

## 适用边界

适合长运行任务休眠后恢复、调试现场保全，以及内核与路径严格对齐的同构集群内热迁移；在 Kubernetes 中 CRI 层面的 checkpoint/restore 仍是实验特性，生产环境更常见的是用容器重建或 microVM 快照来实现暂停-恢复与池化预热。
