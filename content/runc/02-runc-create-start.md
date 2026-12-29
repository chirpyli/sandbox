---
title: runc create 与 start
slug: runc-create-start
description: 拆解 runc 两阶段启动容器：create 如何完成 namespace、cgroup、rootfs 与 exec.fifo 同步，start 如何放行 init 执行用户进程，以及 containerd shim 为什么依赖这个间隙。
category: runc
order: 02
draft: false
---

# runc create 与 start

`runc create` 与 `runc start` 把"创建容器"和"运行用户进程"拆成两次调用，对应 OCI 生命周期中的 `created` 与 `running` 两个状态。`runc run` 则是这两步的捷径。上一篇 [runc 介绍](01-runc-introduction.md) 给出了整体定位，本文聚焦这两条命令的内部过程。

## 为什么需要拆成两步

如果一次调用就完成全部配置并 `execve` 用户程序，上层运行时就没有机会在容器 1 号进程启动前介入。而实际编排里，恰恰有若干工作必须发生在这个窗口：

- **网络配置**：containerd shim 在 `runc create` 之后拿到容器 PID，才能把 veth 另一端移入容器的 network namespace、配置 IP 与路由。
- **状态观测**：shim 记录 host PID，容器进程成为 shim 的子进程（shim 已设置 `PR_SET_CHILD_SUBREAPER`），runc 退出后仍可收集退出事件。
- **OCI hooks**：`createRuntime`、`createContainer` 在 create 阶段执行，`startContainer`、`poststart` 在 start 阶段执行。
- **资源与策略检查**：上层可以先读取 `state.json` 确认容器已建立，再决定放行或清理。

==`created` 状态是上层运行时插入网络与钩子配置的唯一同步点==。

## 命令用法

```bash
# 阶段一：创建容器，init 进程停在 exec.fifo 上等待
runc --root /run/runc create --bundle /path/to/bundle --pid-file /path/to/init.pid <container-id>

# 阶段二：放行 init，执行 config.json 中的 process.args
runc --root /run/runc start <container-id>
```

`<container-id>` 在 `--root` 指定的状态根目录下必须唯一。`--bundle` 省略时默认为当前目录；`--pid-file` 可选，用于把容器 init 进程的 host PID 写到文件，供上层（如 shim）使用。全局选项 `--systemd-cgroup`、`--rootless`、`--log` 在两次调用中必须保持一致，否则会找不到同一份状态或 cgroup。

```sh
mkdir -p /tmp/busybox/rootfs
docker export $(docker create busybox) | tar -C /tmp/busybox/rootfs -xf -
cd /tmp/busybox
runc spec      # 生成默认 config.json（默认 terminal: true、args: ["sh"]）

# 修改terminal: false
root@slpc:/tmp/busybox# runc --root /tmp/runc-root create -b /tmp/busybox/ --pid-file /tmp/init.pid mybox
root@slpc:/tmp/busybox# cat /tmp/init.pid 
147945

root@slpc:/tmp/busybox# cd /tmp/runc-root/
root@slpc:/tmp/runc-root# ls
mybox
root@slpc:/tmp/runc-root# cd mybox/
root@slpc:/tmp/runc-root/mybox# ls
exec.fifo  state.json
```

`state.json`是runc写在`<root>/<container-id>/state.json`的容器运行时状态文件，相当于无 daemon 架构下的"容器档案"：每次`runc create/start/exec/pause`等命令都是独立进程，靠读取它找回容器进程和隔离资源的位置。

查看容器状态：
```sh
root@slpc:/tmp/runc-root/mybox# runc --root /tmp/runc-root state mybox
{
  "ociVersion": "1.2.1",
  "id": "mybox",
  "pid": 147945,
  "status": "created",
  "bundle": "/tmp/busybox",
  "rootfs": "/tmp/busybox/rootfs",
  "created": "2026-12-29T13:47:07.782753144Z",
  "owner": ""
}

root@slpc:/tmp/runc-root/mybox# ps -fp "$(cat /tmp/init.pid)"
UID          PID    PPID  C STIME TTY          TIME CMD
root      147945       1  0 21:47 ?        00:00:00 runc init
```
启动容器：
```sh
root@slpc:/tmp/runc-root/mybox# runc --root /tmp/runc-root start mybox
root@slpc:/tmp/runc-root/mybox# sh: can't access tty; job control turned off
/ # 

# 查看容器状态：
root@slpc:/tmp/runc-root/mybox# runc --root /tmp/runc-root state mybox
{
  "ociVersion": "1.2.1",
  "id": "mybox",
  "pid": 147945,
  "status": "running",
  "bundle": "/tmp/busybox",
  "rootfs": "/tmp/busybox/rootfs",
  "created": "2026-12-29T13:47:07.782753144Z",
  "owner": ""
}

# 查看容器内运行的进程，默认sh
root@slpc:/tmp/runc-root/mybox# runc --root /tmp/runc-root ps mybox
UID          PID    PPID  C STIME TTY          TIME CMD
root      147945       1  0 21:47 ?        00:00:00 sh

# runc start之后，可见容器内运行的进程
root@slpc:/tmp/runc-root/mybox# ps -fp "$(cat /tmp/init.pid)"
UID          PID    PPID  C STIME TTY          TIME CMD
root      147945       1  0 21:47 ?        00:00:00 sh
```
runc start启动之后，`exec.fifo`被删除。
```sh
root@slpc:/tmp/runc-root/mybox# ls
state.json
```
最后删除容器：
```sh
runc --root /tmp/runc-root delete --force mybox
```

在 `create` 与 `start` 之间，可以观察到 PID 对应的进程尚未变成 `config.json` 中指定的命令，这正是 `created` 状态的意义。

## create 阶段拆解

下图按时序区分 `runc create` 父进程与 `runc:[2:INIT]` 子进程，以及两者之间的同步交接：

```mermaid
sequenceDiagram
    participant S as shim / 调用方
    participant R as runc create（短命）
    participant F as exec.fifo
    participant I as init 子进程（PID 1 前身）

    S->>R: runc create -b bundle --pid-file init.pid mybox
    R->>R: 解析 config.json，建状态目录（creating）
    R->>F: mkfifo（0622），保留 O_PATH 路径 fd
    R->>I: fork + /proc/self/exe init<br/>传 INITPIPE 与 FIFOFD
    Note over I: nsexec 三阶段接力<br/>建立 namespaces 与 uid/gid 映射
    I->>I: 加入 cgroup，挂载 rootfs + pivot_root<br/>应用 capabilities / seccomp / LSM
    I-->>R: 经同步管道回报就绪
    R->>R: 写 state.json = created，写 --pid-file
    R-->>S: 退出（init 由 shim 收养）
    Note over I,F: init 以 O_WRONLY 重开 exec.fifo<br/>阻塞等待 start 的读端
```

1. **解析配置**：读取 bundle 下的 `config.json`，由 `libcontainer/specconv` 转换为 libcontainer 的内部配置，并校验 `root.path`、ID、cgroup 路径等。
2. **建立状态目录**：在 `--root/<container-id>/` 下准备状态文件 `state.json`，状态置为 `creating`。
3. **创建同步 FIFO**：提前 `mkfifo` 出 `exec.fifo`（权限 `0622`，属主为宿主机 root）。runc 以 `O_PATH|O_CLOEXEC` 打开它的路径 fd，通过 `_LIBCONTAINER_FIFOFD` 传给 init，使容器内不必知道宿主机状态目录的路径。
4. **自举 init**：父进程 fork 后以 `/proc/self/exe init` 重新执行自身，并通过环境变量（`_LIBCONTAINER_INITPIPE`、`_LIBCONTAINER_STATEDIR` 等）和匿名管道传递序列化后的配置与同步信号。管道另一端的 C 代码（`nsexec`）负责在 Go runtime 启动之前完成 `clone`/`unshare`/`setns`，因为 user namespace 与 gid 映射必须早于 Go 线程的创建。
5. **建立隔离环境**：依次设置 user、mount、pid、uts、ipc、cgroup 等 namespace，加入 cgroup，随后挂载 `/proc`、`/sys`、tmpfs 与 bind mount，设置挂载传播为 `rprivate`（或 `linux.rootfsPropagation` 指定值），`pivot_root` 切换根并卸载旧根。
6. **应用安全策略**：写入 `no_new_privileges`、drop capabilities、设置 rlimits、加载 seccomp-bpf、应用 AppArmor profile 或 SELinux label。
7. **停在起点**：init 完成全部初始化后，通过 `/proc/self/fd/<n>` 把继承来的 `O_PATH` fd 以 `O_WRONLY` 重开为 FIFO 写端；由于此时还没有读端，它会阻塞在这里。父进程把状态更新为 `created`，按需写 `--pid-file`，然后退出。此时容器进程存在但尚未执行任何用户代码。

## start 阶段拆解

```mermaid
sequenceDiagram
    participant S as shim / 调用方
    participant R as runc start（短命）
    participant F as exec.fifo
    participant I as init → 容器 PID 1

    S->>R: runc start <id>
    R->>R: 读 state.json，校验状态为 created
    R->>F: O_RDONLY 打开并阻塞等待写端
    F-->>I: 写端解除阻塞
    I->>I: 写入 "0"，随后 execve(process.args)
    R->>F: 读到 "0" 后删除 exec.fifo
    R->>R: 执行 startContainer / poststart hooks
    R->>R: state.json 更新为 running
    R-->>S: 退出（PID 1 由 shim 收养）
```

`runc start` 的核心动作只有一步：以只读方式打开 `exec.fifo`（阻塞直到 init 打开写端），读到 init 写入的 `0` 字节后删除该 FIFO 并放行。FIFO 在这里充当一次性的会合点——不管 `create` 与 `start` 之间隔了多久、由哪个进程发起，两端打开时都会自动同步。此外，runc 判断容器是 `created` 还是 `running`，也是看 `exec.fifo` 是否还存在。

init 被唤醒后执行 `execve`，替换为用户指定的进程（如 `/pause`、`sh`、`sleep 60`），成为容器 PID 1。随后 runc 执行 `startContainer`、`poststart` hooks，把 `state.json` 改为 `running` 并退出。

## 状态目录里的文件

| 文件 | 作用 |
|---|---|
| `state.json` | 容器 ID、状态、PID、bundle 路径、cgroup 路径、创建的 namespace 等，每次命令都会读取和更新。 |
| `exec.fifo` | create/start 之间的同步会合点（模式 `0622`）；`runc start` 读到 `0` 后自动删除，create 失败时由 `runc delete` 清理 |
| `--pid-file` | 仅在使用该选项时写入，内容为 init 进程的 host PID |
| `--log` | 仅在使用该选项时写入，init 阶段错误也会落在这里 |

`--root` 建议放在 tmpfs（如 `/run/runc`）：容器删除后状态应随重启消失，且避免磁盘残留导致 ID 冲突或状态误判。


## 与 containerd 的对应关系

在 containerd + `containerd-shim-runc-v2` 的链路中，`TaskService.Create` 对应 `runc create --bundle ... --pid-file init.pid`，`TaskService.Start` 对应 `runc start <id>`。shim 拿到 `init.pid` 后配置网络，并作为 subreaper 收养 init；因此 runc 在两次调用中都会退出，容器的存活与 runc 进程无关。完整时序见 [runc 介绍](01-runc-introduction.md) 中的调用链图。

## 附录

`state.json`内容：
```json
root@slpc:/tmp/runc-root/mybox# cat state.json | jq .
{
  "id": "mybox",
  "init_process_pid": 147945,
  "init_process_start": 851998,
  "created": "2026-12-29T13:47:07.782753144Z",
  "config": {
    "no_pivot_root": false,
    "parent_death_signal": 0,
    "rootfs": "/tmp/busybox/rootfs",
    "umask": null,
    "readonlyfs": true,
    "rootPropagation": 0,
    "mounts": [
      {
        "source": "proc",
        "destination": "/proc",
        "device": "proc",
        "flags": 0,
        "cleared_flags": 0,
        "propagation_flags": null,
        "data": "",
        "relabel": "",
        "rec_attr": null,
        "extensions": 0
      },
      {
        "source": "tmpfs",
        "destination": "/dev",
        "device": "tmpfs",
        "flags": 16777218,
        "cleared_flags": 0,
        "propagation_flags": null,
        "data": "mode=755,size=65536k",
        "relabel": "",
        "rec_attr": null,
        "extensions": 0
      },
      {
        "source": "devpts",
        "destination": "/dev/pts",
        "device": "devpts",
        "flags": 10,
        "cleared_flags": 0,
        "propagation_flags": null,
        "data": "newinstance,ptmxmode=0666,mode=0620,gid=5",
        "relabel": "",
        "rec_attr": null,
        "extensions": 0
      },
      {
        "source": "shm",
        "destination": "/dev/shm",
        "device": "tmpfs",
        "flags": 14,
        "cleared_flags": 0,
        "propagation_flags": null,
        "data": "mode=1777,size=65536k",
        "relabel": "",
        "rec_attr": null,
        "extensions": 0
      },
      {
        "source": "mqueue",
        "destination": "/dev/mqueue",
        "device": "mqueue",
        "flags": 14,
        "cleared_flags": 0,
        "propagation_flags": null,
        "data": "",
        "relabel": "",
        "rec_attr": null,
        "extensions": 0
      },
      {
        "source": "sysfs",
        "destination": "/sys",
        "device": "sysfs",
        "flags": 15,
        "cleared_flags": 0,
        "propagation_flags": null,
        "data": "",
        "relabel": "",
        "rec_attr": null,
        "extensions": 0
      },
      {
        "source": "cgroup",
        "destination": "/sys/fs/cgroup",
        "device": "cgroup",
        "flags": 2097167,
        "cleared_flags": 0,
        "propagation_flags": null,
        "data": "",
        "relabel": "",
        "rec_attr": null,
        "extensions": 0
      }
    ],
    "devices": [
      {
        "type": 99,
        "major": 1,
        "minor": 3,
        "permissions": "rwm",
        "allow": true,
        "path": "/dev/null",
        "file_mode": 438
      },
      {
        "type": 99,
        "major": 1,
        "minor": 8,
        "permissions": "rwm",
        "allow": true,
        "path": "/dev/random",
        "file_mode": 438
      },
      {
        "type": 99,
        "major": 1,
        "minor": 7,
        "permissions": "rwm",
        "allow": true,
        "path": "/dev/full",
        "file_mode": 438
      },
      {
        "type": 99,
        "major": 5,
        "minor": 0,
        "permissions": "rwm",
        "allow": true,
        "path": "/dev/tty",
        "file_mode": 438
      },
      {
        "type": 99,
        "major": 1,
        "minor": 5,
        "permissions": "rwm",
        "allow": true,
        "path": "/dev/zero",
        "file_mode": 438
      },
      {
        "type": 99,
        "major": 1,
        "minor": 9,
        "permissions": "rwm",
        "allow": true,
        "path": "/dev/urandom",
        "file_mode": 438
      }
    ],
    "mount_label": "",
    "hostname": "runc",
    "domainname": "",
    "namespaces": [
      {
        "type": "NEWPID",
        "path": ""
      },
      {
        "type": "NEWNET",
        "path": ""
      },
      {
        "type": "NEWIPC",
        "path": ""
      },
      {
        "type": "NEWUTS",
        "path": ""
      },
      {
        "type": "NEWNS",
        "path": ""
      },
      {
        "type": "NEWCGROUP",
        "path": ""
      }
    ],
    "capabilities": {
      "Bounding": [
        "CAP_AUDIT_WRITE",
        "CAP_KILL",
        "CAP_NET_BIND_SERVICE"
      ],
      "Effective": [
        "CAP_AUDIT_WRITE",
        "CAP_KILL",
        "CAP_NET_BIND_SERVICE"
      ],
      "Inheritable": null,
      "Permitted": [
        "CAP_AUDIT_WRITE",
        "CAP_KILL",
        "CAP_NET_BIND_SERVICE"
      ],
      "Ambient": null
    },
    "networks": [
      {
        "type": "loopback",
        "name": "",
        "bridge": "",
        "mac_address": "",
        "address": "",
        "gateway": "",
        "ipv6_address": "",
        "ipv6_gateway": "",
        "mtu": 0,
        "txqueuelen": 0,
        "host_interface_name": "",
        "hairpin_mode": false
      }
    ],
    "routes": null,
    "cgroups": {
      "name": "mybox",
      "devices": [
        {
          "type": 97,
          "major": -1,
          "minor": -1,
          "permissions": "rwm",
          "allow": false
        },
        {
          "type": 99,
          "major": -1,
          "minor": -1,
          "permissions": "m",
          "allow": true
        },
        {
          "type": 98,
          "major": -1,
          "minor": -1,
          "permissions": "m",
          "allow": true
        },
        {
          "type": 99,
          "major": 1,
          "minor": 3,
          "permissions": "rwm",
          "allow": true
        },
        {
          "type": 99,
          "major": 1,
          "minor": 8,
          "permissions": "rwm",
          "allow": true
        },
        {
          "type": 99,
          "major": 1,
          "minor": 7,
          "permissions": "rwm",
          "allow": true
        },
        {
          "type": 99,
          "major": 5,
          "minor": 0,
          "permissions": "rwm",
          "allow": true
        },
        {
          "type": 99,
          "major": 1,
          "minor": 5,
          "permissions": "rwm",
          "allow": true
        },
        {
          "type": 99,
          "major": 1,
          "minor": 9,
          "permissions": "rwm",
          "allow": true
        },
        {
          "type": 99,
          "major": 136,
          "minor": -1,
          "permissions": "rwm",
          "allow": true
        },
        {
          "type": 99,
          "major": 5,
          "minor": 2,
          "permissions": "rwm",
          "allow": true
        },
        {
          "type": 99,
          "major": 10,
          "minor": 200,
          "permissions": "rwm",
          "allow": true
        }
      ]
    },
    "uid_mappings": null,
    "gid_mappings": null,
    "mask_paths": [
      "/proc/acpi",
      "/proc/asound",
      "/proc/kcore",
      "/proc/keys",
      "/proc/latency_stats",
      "/proc/timer_list",
      "/proc/timer_stats",
      "/proc/sched_debug",
      "/sys/firmware",
      "/proc/scsi"
    ],
    "readonly_paths": [
      "/proc/bus",
      "/proc/fs",
      "/proc/irq",
      "/proc/sys",
      "/proc/sysrq-trigger"
    ],
    "sysctl": null,
    "seccomp": null,
    "no_new_privileges": true,
    "Hooks": {
      "createContainer": null,
      "createRuntime": null,
      "poststart": null,
      "poststop": null,
      "prestart": null,
      "startContainer": null
    },
    "version": "1.2.1",
    "labels": [
      "bundle=/tmp/busybox"
    ],
    "no_new_keyring": false
  },
  "rootless": false,
  "cgroup_paths": {
    "": "/sys/fs/cgroup/user.slice/user-1001.slice/mybox"
  },
  "namespace_paths": {
    "NEWCGROUP": "/proc/147945/ns/cgroup",
    "NEWIPC": "/proc/147945/ns/ipc",
    "NEWNET": "/proc/147945/ns/net",
    "NEWNS": "/proc/147945/ns/mnt",
    "NEWPID": "/proc/147945/ns/pid",
    "NEWTIME": "/proc/147945/ns/time",
    "NEWUSER": "/proc/147945/ns/user",
    "NEWUTS": "/proc/147945/ns/uts"
  },
  "external_descriptors": [
    "/dev/pts/4",
    "/dev/pts/4",
    "/dev/pts/4"
  ],
  "intel_rdt_path": ""
}
```