---
title: runc run
slug: runc-run
description: 基于源码拆解 runc run 如何把 create、start 与退出后的清理合并为一次调用，--detach 与 --keep 的行为差异，以及为什么 containerd 不走这条捷径。
category: runc
order: 03
draft: false
---

# runc run

`runc run` 是 `create` + `start` 的便捷命令：一次调用完成容器创建、启动用户进程，默认在前台等待其结束并透传退出码。

## 命令用法

```bash
runc run [options] <container-id>

选项：
   --bundle value, -b value  bundle 目录的根路径，默认为当前目录
   --console-socket value    AF_UNIX socket 路径，用于接收指向控制台 pseudoterminal master 端的文件描述符
   --pidfd-socket value      AF_UNIX socket 路径，用于接收指向 init 进程的文件描述符（pidfd）
   --detach, -d              与容器进程分离（后台运行）
   --keep                    容器退出后不删除
   --pid-file value          指定写入进程 ID 的文件
   --no-subreaper            禁用 subreaper，它用于回收被重新父级化（reparented）的进程
   --no-pivot                不使用 pivot_root 将进程限制在 rootfs 内；当 rootfs 位于 ramdisk 上时应使用此选项
   --no-new-keyring          不为容器创建新的 session keyring，使其继承调用者的 session keyring
   --preserve-fds value      向容器额外传递 N 个文件描述符（总计 stdio + $LISTEN_FDS + N）（默认：0）
```


## 核心函数调用栈

以下按实际调用顺序展开：

```text
main()                                               // 注册 CLI 命令；app.Before 处理 --root / cgroup-manager / log
└─ runCommand.Action                                 // 入口：startContainer(cmd, CT_ACT_RUN, nil)
   └─ startContainer()                               // create / run / restore 共用的编排函数
      ├─ revisePidFile()                             // --pid-file 转绝对路径，避免 chdir 到 bundle 后写错位置
      ├─ setupSpec()                                 // 加载 bundle/config.json
      ├─ createContainer()                           // specconv.CreateLibcontainerConfig → libcontainer.Create
      │                                              //   建立 <root>/<id> 状态目录与 cgroup manager
      └─ (*runner).run()                             // 核心调度：IO、信号、退出清理
         ├─ checkTerminal()                          // 校验 terminal 与 --console-socket 的合法组合
         ├─ setupIO() / setupPidfdSocket()           // 建立 tty/pipes；按需传递 pidfd（内核 ≥ 5.3）
         ├─ (*Container).Run()                       // CT_ACT_RUN 的分派点
         │  ├─ (*Container).start()                  // createExecFifo + newParentProcess + CloseExecFrom
         │  │  └─ (*initProcess).start()
         │  │     ├─ cmd.Start()                     // fork/exec /proc/self/exe init（nsexec 先于 Go runtime）
         │  │     ├─ manager.Apply(pid)              // 同步前加入 cgroup，防止子进程逃逸
         │  │     ├─ initSockParent ← bootstrapData  // 经 init pipe 发送 namespace/uid_map 等 netlink 引导数据
         │  │     └─ parseSync()                     // sync socket 握手：procReady / procMountPlease / ...
         │  └─ (*Container).exec()                   // start() 返回后立即调用，放行 init
         │     ├─ handleFifo()                       // waitForInitWrite → 读 "0" → 删除 exec.fifo
         │     └─ (*Container).postStart()           // 执行 poststart hooks
         ├─ tty.waitConsole() / createPidFile()      // 等 console 就绪；原子写 --pid-file
         ├─ notifySocket.forward()                   // 存在 NOTIFY_SOCKET 时通知 systemd
         └─ (*signalHandler).forward()               // 非 detach：转发信号并返回容器退出码
   [defer] (*runner).destroy()                       // shouldDestroy 为真 → (*Container).Destroy()
```



## `Container.Run()`：同进程内的两阶段会合

`libcontainer/container_linux.go:204` 揭示了 `runc run` 的本质：

```go
func (c *Container) Run(process *Process) error {
    c.m.Lock()
    defer c.m.Unlock()
    if err := c.start(process); err != nil {
        return err
    }
    if process.Init {
        return c.exec()
    }
    return nil
}
```

==`Container.Run()` 与 `Container.Start()` 的差别，仅在于 `start()` 之后是否立即调用 `c.exec()`==（且只在 `process.Init == true` 时，因此 `runc exec` 复用 `CT_ACT_RUN` 却不会去等 FIFO）。`c.exec()` 阻塞在 `handleFifo()` 上，与 init 通过 `exec.fifo` 会合：

- `c.start()` 调用 `createExecFifo()` 以 `0622` 创建 `<stateDir>/exec.fifo`，并以 `O_PATH|O_CLOEXEC` 打开为路径 fd，经 `_LIBCONTAINER_FIFOFD` 传给 `runc init`（容器内无需知道宿主机状态目录路径）；
- `init` 完成 namespace/cgroup/rootfs 与安全策略后，在 `standard_init_linux.go:272` 用 `pathrs.Reopen()` 将 `O_PATH` fd 重开为 `O_WRONLY`，写入一个字节 `"0"`，再 `execve` 用户程序；
- 父进程 `handleFifo()`（`container_linux.go:263`）以 `O_RDONLY|O_NONBLOCK` 打开 FIFO，经 `waitForInitWrite()` 等待可读后读走 1 字节，并删除 `exec.fifo`。

`waitForInitWrite()`（`libcontainer/init_wait_linux.go:63`）并不只是简单阻塞：它每 `100ms` 轮询一次 fd，同时检查 `/proc/<pid>/stat` 中 init 是否为 `Zombie`/`Dead`。这是为了应对 seccomp `SCMP_ACT_KILL` 只杀死线程组 leader、其余 Go runtime 线程仍持有 FIFO fd 导致永远看不到 EOF 的情况；检测到 `errInitDead` 后 `c.exec()` 会调用 `killDeadInit()` 清理残留，避免父进程永久挂死。

整个 create/start 时序发生在**同一次 CLI 调用、同一个父进程**内，因此不存在 `runc create` 与 `runc start` 之间那段跨进程的 `created` 窗口。



## 与 `create` + `start` 的对比

| 维度 | `runc run` | `runc create` + `runc start` |
|---|---|---|
| 调用次数 | 1 次 | 2 次（中间可插入其他操作） |
| `created` 窗口 | 不存在 | 存在，init 停在 `exec.fifo` |
| 网络注入时机 | 只能在启动前完成 | 可在 `created` 阶段按 PID 配置 veth/IP |
| 状态可见性 | 默认退出即清理 | 每个状态都可 `runc state` 观察 |
| runc 进程角色 | 前台模式下是 init 的父进程与信号转发者 | 两次调用均短命退出，init 由 shim 收养 |
| 上层接入 | 本地 CLI、systemd unit | containerd shim、CRI-O conmon 等 |
| 退出清理 | 默认自动 delete | 需显式 `runc delete` |

==containerd 不选 `runc run` 的根本原因是缺少 `created` 窗口==：shim 必须先用 `--pid-file` 拿到 host PID、把 veth 另一端移入容器 network namespace 并配好 IP/路由，才能放行用户进程；同时 shim 需要作为 subreaper 收养 init，而不是让 runc 一直占着父进程位置。详见 [runc create 与 start](02-runc-create-start.md)。


