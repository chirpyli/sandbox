---
title: Runc 介绍
slug: runc-introduction
description: 介绍 runc 作为 OCI 运行时参考实现的定位、bundle 与 config.json、Linux 隔离原语、容器生命周期以及 containerd → shim → runc 的调用链。
category: runc
order: 01
draft: false
---

# Runc 介绍

runc 是 [OCI Runtime Specification](https://github.com/opencontainers/runtime-spec) 的参考实现，是一个命令行工具。它是一个底层容器运行时：给定 OCI runtime 配置（`config.json`）和 root 文件系统，它会创建并配置 Linux 的隔离原语（namespaces、cgroups、capabilities、seccomp、devices、mounts、`pivot_root`、AppArmor 和 SELinux labels），然后执行容器进程。其核心还以 Go 库（`libcontainer`）的形式提供。

runc 不是容器引擎或 daemon（Docker、containerd、CRI-O、Podman），不是镜像构建器或拉取器，不是编排器，不是 hypervisor，也不是网络或存储管理器。它由引擎调用，以 root 用户或非特权用户（rootless）身份运行。

==runc 是短命进程：每次调用只完成一个动作（create、start、exec、kill…）就退出==，容器进程的实际父进程是调用方（通常是 shim），因此 runc 本身不持有容器的 lifetime。


## 定位与边界

| 层次 | 代表组件 | 职责 |
|---|---|---|
| 编排 | Kubernetes、kubelet | Pod 调度、CRI 调用 |
| 容器引擎 / 高层运行时 | containerd、CRI-O、Docker、Podman | 镜像拉取与解包、卷与网络、快照管理、调用 OCI 运行时 |
| OCI 运行时 | **runc**、crun、youki | 按 `config.json` 创建隔离环境并启动进程 |
| 强隔离运行时 | Kata Containers、gVisor | 用轻量虚拟机或用户态内核替代共享宿主机内核 |

runc与宿主机共享同一个内核，它依赖的 Linux 内核特性主要包括：namespaces、cgroups（v1/v2）、seccomp-bpf、capabilities、LSM（AppArmor/SELinux）、`pivot_root` 与文件挂载 propagation。

> crun是C语言实现的OCI运行时，快且低内存。youki为Rust实现。

## OCI bundle 与 config.json

容器通过 bundle 进行配置。容器的 bundle 是一个目录，其中包含名为 `config.json` 的规范文件和 root 文件系统。root 文件系统包含容器的内容。典型结构：

```text
bundle/
├── config.json          # OCI runtime spec，描述进程、挂载、隔离和资源限制
└── rootfs/              # 解包后的容器根文件系统
    ├── bin/
    ├── etc/
    └── ...
```

`runc spec` 可以生成一份默认的 `config.json` 作为模板，再按业务需要修改。关键字段如下：

| 字段 | 作用 |
|---|---|
| `ociVersion` | 遵循的 OCI runtime spec 版本 |
| `process` | 容器 1 号进程的 `args`、`env`、`cwd`、`user`、`terminal`、`capabilities`、`rlimits`、`noNewPrivileges`、`apparmorProfile`、`selinuxLabel` |
| `root` | rootfs 路径（`path`）与是否只读（`readonly`） |
| `mounts` | 启动前挂载的 proc、sysfs、tmpfs、bind mount 等 |
| `hooks` | `prestart`、`createRuntime`、`createContainer`、`poststart`、`poststop` 等生命周期钩子 |
| `linux.namespaces` | 要创建或加入的 namespace 类型及路径 |
| `linux.cgroupsPath` | cgroup 路径；启用 `--systemd-cgroup` 时形如 `system.slice:runc:<id>` |
| `linux.resources` | CPU、内存、blkio、pids、devices 等 cgroup 限制 |
| `linux.seccomp` | seccomp-bpf 过滤器；未显式配置时 runc 会应用内置默认 profile |
| `linux.devices` | 设备 cgroup allow/deny 规则 |
| `linux.maskedPaths`、`linux.readonlyPaths` | 屏蔽（挂载 `/dev/null`）或只读挂载的路径，如 `/proc/kcore`、`/sys/firmware` |
| `annotations` | 附加元数据，由上层运行时写入 |

## 核心隔离原语

| 隔离维度 | Linux 机制 | 对应配置 |
|---|---|---|
| 进程视图 | PID namespace | `linux.namespaces` 中的 `pid` |
| 文件系统视图 | Mount namespace + `pivot_root` | `mount`、`root` |
| 主机名 / IPC / 网络 | UTS、IPC、Network namespace | `linux.namespaces`；网络由上层运行时准备 veth 等并 `setns` 注入 |
| 用户与权限 | User namespace + capabilities drop | `process.user`、`process.capabilities`、`noNewPrivileges` |
| 资源上限 | cgroups v1/v2 | `linux.resources`、`linux.cgroupsPath` |
| 系统调用面 | seccomp-bpf | `linux.seccomp` |
| 强制访问控制 | AppArmor / SELinux | `process.apparmorProfile`、`process.selinuxLabel` |

`runc init` 启动时会通过内嵌的 `nsexec` 自举代码完成 clone/unshare/setns 的顺序编排（user namespace 与映射通常要先建立，才能设置其他 namespace 和 uid/gid），随后挂载 rootfs、`pivot_root` 切换根、应用 capabilities/seccomp/LSM，最后 `execve` 用户的 1 号进程。

## 生命周期与状态

OCI 定义的状态包括 `creating`、`created`、`running`、`paused`、`stopped`，状态目录（由 `--root` 指定，默认 `/run/runc` 或 rootless 下的 `$XDG_RUNTIME_DIR/runc`）中以 `<container-id>/state.json` 持久化，同时保存用于同步的 `exec.fifo`。

```mermaid
stateDiagram-v2
    [*] --> creating: runc create
    creating --> created: init 阻塞等待 exec.fifo
    created --> running: runc start 打开 exec.fifo 读端放行 init
    running --> paused: runc pause（cgroup freezer）
    paused --> running: runc resume
    running --> stopped: 主进程退出 / runc kill
    created --> stopped: runc delete --force
    stopped --> [*]: runc delete
```

`create` 与 `start` 分离是 runc 的关键设计：`create` 完成全部命名空间、挂载、cgroup 配置后让 init 进程停在 `exec.fifo` 上；上层运行时（如 containerd shim）此时可以拿到 PID、挂载网络、准备 hooks，再由 `start` 放行 init 执行用户进程。`runc run` 只是把 `create` + `start` 合并为一次调用。

常用命令：

| 命令 | 说明 |
|---|---|
| `runc spec` | 生成默认 `config.json` 模板 |
| `runc create` / `runc start` | 两阶段创建并启动容器 |
| `runc run` | 创建并直接运行容器（`create` + `start`） |
| `runc exec` | 进入已有容器的命名空间/cgroup 执行附加进程 |
| `runc list` / `runc state` / `runc ps` | 查看容器列表、状态、内部进程 |
| `runc kill` | 向容器 init 进程发送信号（默认 `SIGTERM`） |
| `runc delete` | 删除容器状态与资源，常配合 `--force` |
| `runc pause` / `runc resume` | 通过 cgroup freezer 冻结/恢复容器内全部进程 |
| `runc update` | 动态更新 cgroup 资源限制 |
| `runc events` | 订阅 OOM、CPU/内存/IO 统计等事件 |
| `runc checkpoint` / `runc restore` | 基于 CRIU 保存/恢复容器 |
| `runc features` | 输出当前二进制与内核支持的 OCI 特性 |

## runc 的使用

以下为 `runc 1.3.4` 的帮助输出，展示全部子命令与全局选项：

```text
容器通过 bundle 进行配置。容器的 bundle 是一个目录，其中包含名为 "config.json" 的规范文件和 root 文件系统。
root 文件系统包含容器的内容。

要启动一个新的容器实例：

    # runc run [ -b bundle ] <container-id>

其中 "<container-id>" 是你要启动的容器实例的名称。你为容器实例提供的名称必须在主机上唯一。
使用 "-b" 提供 bundle 目录是可选的。"bundle" 的默认值为当前目录。

用法:
   runc [global options] command [command options] [arguments...]

版本:
   1.3.4

命令:
   checkpoint  对正在运行的容器创建检查点
   create      创建一个容器
   delete      删除容器持有的所有资源，常用于 detached 容器
   events      显示容器事件，例如 OOM 通知、CPU、内存和 IO 使用统计
   exec        在容器内执行新进程
   kill        向容器的 init 进程发送指定信号（默认：SIGTERM）
   list        列出由 runc 使用指定 root 启动的容器
   pause       暂停容器内的所有进程
   ps          显示容器内运行的进程
   restore     从之前的检查点恢复容器
   resume      恢复之前暂停的所有进程
   run         创建并运行容器
   spec        创建新的规范文件
   start       执行已创建容器中用户定义的进程
   state       输出容器状态
   update      更新容器资源限制
   features    显示已启用的特性
   help, h     显示命令列表或某个命令的帮助

全局选项:
   --debug             启用调试日志
   --log value         设置写入 runc 日志的日志文件（默认为 '/dev/stderr'）
   --log-format value  设置日志格式（'text'（默认）或 'json'）（默认："text"）
   --root value        用于存储容器状态的根目录（应位于 tmpfs 中）（默认："/run/user/1001/runc"）
   --systemd-cgroup    启用 systemd cgroup 支持，要求 cgroupsPath 采用 "slice:prefix:name" 形式，例如 "system.slice:runc:434234"
   --rootless value    忽略 cgroup 权限错误（'true'、'false' 或 'auto'）（默认："auto"）
   --help, -h          显示帮助
   --version, -v       打印版本
```

## runc 的典型调用链

containerd --> shim(containerd-shim-runc-v2) --> runc --> 容器。

以 Kubernetes 创建 Pod 为例，containerd 负责写 bundle 与 `config.json`，真正 fork/exec runc 的是常驻的 `containerd-shim-runc-v2`：

```mermaid
sequenceDiagram
    participant C as containerd (daemon)
    participant L as shim launcher<br/>(短命)
    participant S as containerd-shim-runc-v2<br/>(常驻)
    participant R as runc (短命)
    participant I as runc init → 容器 PID 1

    C->>C: 写 bundle: config.json (OCI spec)
    C->>L: fork/exec `...shim-runc-v2 start -id -bundle -address -publish-binary`
    L->>S: fork/exec + setsid 脱离会话 (daemonize)
    L-->>C: stdout 输出 shim 的 ttrpc socket 地址
    L->>L: 退出
    C->>S: ttrpc 连接 + TaskService.Create
    S->>S: prctl(PR_SET_CHILD_SUBREAPER, 1)
    S->>R: fork/exec `runc create --bundle ... --pid-file init.pid <id>`
    R->>I: 再 fork/exec `/proc/self/exe init` (nsexec 自举)
    I->>I: clone/unshare namespaces, cgroups, mounts, seccomp
    I->>I: O_WRONLY 打开 exec.fifo，等 start 读端
    R-->>S: 写 init.pid (host PID)，runc 退出
    Note over S,I: runc 已死，孤儿 init 被 subreaper(shim) 收养
    C->>S: TaskService.Start
    S->>R: fork/exec `runc start <id>`（打开 exec.fifo 读端）
    R-->>S: 退出
    I->>I: execve 用户进程（/pause、bash…）
    S-->>C: 事件 TaskStart / 后续 TaskExit（publish-binary）
```

shim 存在的意义在于把容器与 daemon 解耦：containerd 重启或升级时，shim 仍持有容器 init 进程并持续收集 stdout/stderr 与退出事件；同时 shim 通过 `PR_SET_CHILD_SUBREAPER` 收养容器进程树，避免 runc 退出后产生孤儿进程无人回收。

## rootless 与安全模型

- **rootless 模式**：普通用户可以借助 user namespace 与 rootlesskit/slirp4netns 等工具运行容器；`--rootless=auto` 会在缺少 cgroup 权限时自动忽略对应错误，而不是直接失败。
- **默认 seccomp profile**：即使 `config.json` 未声明 `linux.seccomp`，runc 也会应用内置过滤器，裁剪大量危险系统调用（如 `kexec_load`、`bpf`、`ptrace` 等在默认策略中的高危调用）。
- **最小权限**：默认 drop 非必要 capabilities、设置 `noNewPrivileges`、屏蔽 `/proc` 与 `/sys` 下的敏感路径，并结合 AppArmor/SELinux 限制文件访问。
- **自执行防护**：`runc init` 会通过 memfd 重新执行自身，避免被容器内恶意进程通过 `/proc/self/exe` 覆盖宿主机上的 runc 二进制（CVE-2019-5736）。

因此，runc 的隔离强度等同于 Linux 内核的隔离能力：==所有容器共享宿主机内核==，一旦内核出现提权或逃逸漏洞，runc 层的配置无法阻止；这也是 Kata Containers、gVisor 等强隔离运行时出现的原因。
