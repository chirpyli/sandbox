---
title: runc exec
slug: runc-exec
description: 拆解 runc exec 如何让附加进程加入已有容器的 namespace、cgroup 与安全上下文，以及与 docker exec、nsenter 的区别。
category: runc
order: 4
draft: false
---
# runc exec

`runc exec` 在**已经运行**的容器内启动一个新进程，使其加入该容器的 namespaces、cgroup 以及安全策略上下文。它是 `docker exec`、`podman exec`、`kubectl exec`（经 containerd shim）背后的底层动作。

## 命令用法

```bash
runc exec [options] <container-id> [--] <command> [args...]
runc exec [options] -p process.json <container-id>
```

常用选项：

| 选项                                                                                       | 作用                                                      |
| ------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| `--cwd <path>`                                                                           | 在容器内切换工作目录                                      |
| `-e`, `--env <name>=<value>`                                                           | 设置环境变量，可重复                                      |
| `-u`, `--user <uid>[:<gid>]`                                                           | 以指定用户/组运行                                         |
| `-g`, `--additional-gids <gid>`                                                        | 附加组，可重复                                            |
| `-t`, `--tty`                                                                          | 分配伪终端                                                |
| `-d`, `--detach`                                                                       | 不等待 exec 进程结束                                      |
| `--pid-file <path>`                                                                      | 记录 exec 进程的 host PID                                 |
| `-p`, `--process <file>`                                                               | 用 OCI `process.json` 描述进程参数，替代命令行选项      |
| `--cap <cap>`、`--no-new-privs`、`--apparmor <profile>`、`--process-label <label>` | 覆盖 capabilities、no_new_privileges 与 LSM 标签          |
| `--cgroup <path>`                                                                        | 把进程放入容器 cgroup 下的子 cgroup                       |
| `--ignore-paused`                                                                        | 允许在 paused 容器中 exec（默认报错，需 resume 才能完成） |

## 执行过程

```mermaid
flowchart TD
    A[读 state.json 获取 namespace / cgroup 路径] --> B[检查容器状态为 running]
    B --> C[fork 后 setns 加入各 namespace]
    C --> D[加入容器 cgroup 或指定子 cgroup]
    D --> E[设置 user / capabilities / rlimits<br/>seccomp / AppArmor / SELinux]
    E --> F[execve 用户命令]
```

`runc exec` 不会像创建容器那样重新挂载 rootfs。它先从 `state.json` 找到容器 init 进程的 PID，打开 `/proc/<pid>/ns/*` 下各 namespace 的句柄，再通过 `setns` 逐个加入——包括 mount namespace，因此新进程一进来就看到容器已经挂好的文件系统。由于 `setns` 要求单线程环境，这一步由 runc 在 Go runtime 启动前先运行的一段 C 引导代码完成。加入 namespace 后，runc 再通过 cgroup manager 的 `Apply(pid)` 把进程放进容器 cgroup，并重新设置 capabilities、seccomp、LSM 等安全策略。

==exec 进程与容器 init 属于同一组 namespace 和 cgroup，但并不是 init 的子进程==：在容器 PID namespace 中，它的父进程通常是 0（由 subreaper 收养）。因此 exec 进程退出不会导致容器退出，init 退出也不会等待 exec 进程结束；但二者共享 cgroup 资源上限，且 exec 进程消失后容器可能变成僵尸进程等待回收。

> `int setns(int fd, int nstype);`是Linux用来让调用线程加入一个已存在namespace的系统调用。

## 示例

准备`OCI bundle`的rootfs与状态根目录

```bash
mkdir -p /tmp/busybox/rootfs
docker export $(docker create busybox) | tar -C /tmp/busybox/rootfs -xf -
```

修改`config.json`:

```json
{
        "ociVersion": "1.2.1",
        //  OCI Runtime Specification 中 config.json 的进程配置对象，描述容器启动时创建的 init 进程（PID 1）
        "process": {
                "terminal": false,
                "user": {
                        "uid": 0,
                        "gid": 0
                },
                "args": [  // 定义的是容器 init（PID 1）
                        "sleep","3600"
                ],
                "env": [
                        "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                        "TERM=xterm"
                ],
                "cwd": "/", // 指定进程的当前工作目录current working directory. "/" 指容器 rootfs 的根目录，不是宿主机的 /。可以理解为进程 execve 之前先执行了容器内的 cd /。
// ...
```

创建容器：

```sh
root@slpc:/tmp/busybox# runc --root /tmp/runc-root run -d --keep --pid-file /tmp/mybox.pid mybox
root@slpc:/tmp/busybox# runc --root /tmp/runc-root state mybox
{
  "ociVersion": "1.2.1",
  "id": "mybox",
  "pid": 99069,
  "status": "running",
  "bundle": "/tmp/busybox",
  "rootfs": "/tmp/busybox/rootfs",
  "created": "2026-12-30T13:38:41.604513562Z",
  "owner": ""
}
```

在容器内运行单条命令

```sh
root@slpc:/tmp/busybox#runc --root /tmp/runc-root exec mybox sh -c 'echo hello; id''
hello
uid=0(root) gid=0(root)
```

交互式 shell

```sh
root@slpc:/tmp/busybox# runc --root /tmp/runc-root exec -t -u 1000:1000 --cwd /tmp   mybox sh
/tmp $ pwd
/tmp
/tmp $ ls
/tmp $ ps
PID   USER     TIME  COMMAND
    1 root      0:00 sleep 3600
   13 1000      0:00 sh
   19 1000      0:00 ps
```

用 OCI process.json 指定完整进程配置，编辑`process.json`：

```json
{
  "terminal": false,
  "user": { "uid": 0, "gid": 0 },
  "args": ["sh", "-c", "echo hello; id"],
  "env": ["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"],
  "cwd": "/"
}
```

执行命令：

```sh
root@slpc:/tmp/busybox# runc --root /tmp/runc-root exec -p process.json mybox
hello
uid=0(root) gid=0(root)x
```
