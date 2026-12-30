---
title: runc pause 与 resume
slug: runc-pause-resume
description: 说明 runc pause/resume 如何借助 Linux cgroup v2 freezer 冻结与恢复容器内全部进程，以及典型用途。
category: runc
order: 5
draft: false
---

# runc pause 与 resume

`runc pause` 与 `runc resume` 用来整体冻结/恢复容器内所有进程，对应 OCI 生命周期的 `paused` 状态。它本身不实现冻结逻辑，而是调用 Linux 内核的 **cgroup freezer** 机制（详见 [runc 介绍](01-runc-introduction.md) 中对 cgroup freezer 的说明）。

## 命令用法

```bash
runc pause <container-id>     # running → paused
runc resume <container-id>    # paused  → running
runc state <container-id>     # 查看 "status": "paused"
```

两条命令均无额外参数，只需容器 ID；`--root`、`--systemd-cgroup` 等全局选项需与创建容器时一致。

## 内部过程

1. 读取 `<root>/<id>/state.json`，拿到容器的 `cgroupsPath`。
2. 写入 freezer 接口（cgroup v2，Linux 5.2+）：向 `<cgroup>/cgroup.freeze` 写 `1`（恢复写 `0`），接口是异步的，通过 `cgroup.events` 中的 `frozen` 字段确认生效。
3. 更新 `state.json` 为 `paused` / `running`。

冻结按 cgroup 层级生效：容器内进程 fork 出的新进程也在同一 cgroup 中，会自动被冻结，不会出现"只停住 PID 1"的漏网情况。

```mermaid
stateDiagram-v2
    running --> paused: runc pause<br/>写 cgroup.freeze = 1
    paused --> running: runc resume<br/>写 cgroup.freeze = 0
    paused --> stopped: runc kill / delete --force
```


## cgroup freezer
cgroup freezer 是 Linux cgroup 的一个控制器，用于批量挂起/恢复一个 cgroup 及其子 cgroup 中的所有进程。它常用于容器 pause/resume、CRIU checkpoint（冻结进程以减少内存页变化）以及热迁移。

==cgroup freezer不释放内存、不终止进程，只是让进程不可调度；冻结期间CPU占用归零但内存仍被占用。==
```sh
echo 1 > /sys/fs/cgroup/<id>/cgroup.freeze
cat /sys/fs/cgroup/<id>/cgroup.events     # 出现 frozen 1
echo 0 > /sys/fs/cgroup/<id>/cgroup.freeze
```

`runc pause <container-id>` → `Container.Pause()`（libcontainer/container_linux.go:761-778）调用 `cgroupManager.Freeze(cgroups.Frozen)`，容器状态转为 `Paused`；`runc resume` 则调用 `Freeze(cgroups.Thawed)` 恢复 `Running`。

## 与 SIGSTOP 的区别

| | cgroup freezer | `SIGSTOP` |
|---|---|---|
| 作用范围 | 整个 cgroup 及其后代的进程树 | 单个 PID |
| 新进程 | 冻结期间新建进程一并冻结 | 需要自己追踪 |
| 可操作性与语义 | 冻结的进程仍可被 kill、ptrace 附加；v2 允许冻结状态下迁移进程 | 与 jobctl stop 语义接近，但信号可能被干预 |
| 实现层级 | 内核 cgroup 子系统 | 信号机制 |

## 典型用途

- **配合 checkpoint/restore 或外部快照**：先冻结容器，保证内存、设备与文件状态处于一致的静止点，再执行转储（见 [runc checkpoint 与 restore](06-runc-checkpoint-restore.md)）。
- **临时释放 CPU**：把闲置容器冻结以让出计算资源，恢复时无需重启进程。
- **调试与排障**：在进程不动的状态下读取寄存器、检查 fd 与内存状态。

