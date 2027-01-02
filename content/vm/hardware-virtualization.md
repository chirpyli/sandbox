---
title: "硬件虚拟化"
slug: hardware-virtualization
description: "从 CPU 特权级、敏感指令截获与地址转换出发，讲清楚硬件辅助虚拟化为什么出现，以及 Intel VT-x、AMD-V 如何支撑虚拟机监控器。"
category: vm
order: 2
tags: [cpu, virtualization, x86]
draft: false
---

# 硬件虚拟化

## VMM

![image](../assets/vm/vmm.png)


![image](../assets/vm/system-virtual.png)


![image](../assets/vm/linux-kvm.png)

![image](../assets/vm/kvm.png)

## 硬件虚拟化在不同平台的实现

![image](../assets/vm/CPU硬件虚拟化的本质.png)


有一篇比较好的文档：[硬件虚拟化在不同平台的实现：X86、ARM 和 RISC-V](../assets/vm/硬件虚拟化在不同平台的实现.pdf)

> 文档《硬件虚拟化在不同平台的实现：X86、ARM 和 RISC-V》从此处下载：https://gitee.com/tinylab/riscv-linux/blob/master/ppt/linux-qemu-kvm-virt-x86-armv8-riscv.pdf 


## CPU虚拟化

![image](../assets/vm/vcpu.png)

![image](../assets/vm/CPU虚拟化的分类.png)


![image](../assets/vm/CPU虚拟化方式对比.png)

- CPU支持模式切换：硬件支持
    - Host CPU <-> Guest CPU：CPU运行环境的隔离，CPU虚拟化的基础
- 模式切换过程：
    - vm entry：从Host CPU进入到Guest CPU
    - vm exit：从Guest CPU退出到Host CPU
- 切换过程的上下文的保存和恢复：注意，都是在Host CPU模式下操作。
    - vm entry前：保存Host CPU State，恢复Guest CPU state
    - vm exit后：保存Guest CPU state，恢复Host CPU State
- 模式切换方法：
    - vm entry：特殊指令实现
    - vm exit：执行特定指令；中断；异常

![image](../assets/vm/x86-vcpu.png)

![image](../assets/vm/inter-VT-x.png)

![image](../assets/vm/arm-vm.png)

[龙芯KVM虚拟化概览-陈华才-bilibili](https://www.bilibili.com/video/BV1up4y1k7eM/?share_source=copy_web&vd_source=99b0a39d761569961fff788a64be9022)

[23-虚拟化：CPU虚拟化 [中山大学 操作系统原理] bilibili](https://www.bilibili.com/video/BV1C4421Q73d/?share_source=copy_web&vd_source=99b0a39d761569961fff788a64be9022)


[24-虚拟化：内存、设备虚拟化 [中山大学 操作系统原理]](https://www.bilibili.com/video/BV1ry411q7k3/?share_source=copy_web&vd_source=99b0a39d761569961fff788a64be9022)

## 内存虚拟化

![image](../assets/vm/virtual-memory-intro.png)

![image](../assets/vm/virtual-memory-x86.png)


## 中断虚拟化

中断处理流程：
- 中断触发：中断源发生中断事件，向CPU发送中断信号
- 检测中断：CPU检测到中断，停止当前执行流程，跳转到中断向量
- 处理中断：CPU保存上下文，调用和执行中断处理函数，然后返回原有执行流程

中断来源不同，导致虚拟化方式不同
- IPI：inter-processor interrupt
- timer中断
- external 中断：包括MSI


### 虚拟化方式1：发生vm exit和中断注入

虚拟化方式1：发生vm exit和中断注入
- 如果中断发生在当前pCPU上：如果vCPU处于运行状态，Guest CPU会发生vm exit进入Host
CPU；
- 如果中断发生在其他pCPU，需要向当前pCPU发送IPI
- 在Host CPU检测到中断发生，把相关中断信息写入Guest CPU State，然后在vm entry后，触发Guest CPU发生中断，完成中断注入
- vCPU在Guest CPU模式下完成处理中断

特点：
- 中断发生时，vCPU会发生vm exit，效率较低
- 在没有中断控制器的特殊支持时，大多数硬件都支持此种中断虚拟化

### 中断虚拟化 - 虚拟化方法2
虚拟化方式2：中断直接投递给vCPU
- 如果中断发生在当前pCPU上：如果vCPU处于运行状态，Guest CPU不会发生vm exit，中断直
接投递给vCPU；如果vCPU处于等待状态，调用kvm_kick_cpu, 唤醒vCPU的线程，把中断信息
投递到Guest CPU State，让vCPU进入Guest CPU模式
- 如果中断发生在其他pCPU，需要向当前pCPU发送IPI
- vCPU在Guest CPU模式下完成处理中断

特点：
- 需要中断控制器的特殊支持
- vCPU不需要产生vm exit，效率高


APIC（Advanced Programmable Interrupt Controller） ，高级可编程中断控制器。它解决的问题是：现代多核/多CPU系统里，中断应该送给谁、怎么送、如何避免混乱。主要组成：
- Local APIC
  - 每个 CPU 一个。
  - 接收发给本 CPU 的中断。
  - 发送 IPI（Inter-Processor Interrupt，处理器间中断）。
  - 提供本地定时器中断。
  - 参与中断优先级仲裁。
- I/O APIC
  - 通常主板上有一个或多个。
  - 负责接收外设 IRQ，比如网卡、磁盘、USB。
  - 通过重定向表把中断投递到指定 CPU 的 Local APIC。

![image](../assets/vm/x86-apic.png)



## IO虚拟化

设备虚拟化要解决的核心问题：让 Guest 能访问外设（MMIO/PIO、DMA、中断），同时保证多个 VM/容器之间的隔离与复用，并尽量降低 vm exit 开销。常见实现从软件模拟到硬件直通依次为：

| 方式 | 原理 | 特点 |
|---|---|---|
| 全模拟 | VMM 截获 Guest 的 MMIO/PIO 和 DMA，软件模拟设备寄存器、中断与数据通路 | 对 Guest 透明、兼容性好；访问可能触发 vm exit，性能最差 |
| 半虚拟化（virtio） | Guest 使用 virtio 前端驱动，VMM/宿主提供后端，通过共享 virtqueue 批量提交 I/O | Guest 感知虚拟设备，vm exit 少；常见 vhost/vhost-user/vdpa 加速 |
| 设备直通（VFIO） | 将物理设备直接分配给 VM，Guest 使用原生驱动 | 性能接近原生；设备独占，依赖 IOMMU 做 DMA/中断隔离 |
| SR-IOV | 物理功能 PF 虚拟出多个虚拟功能 VF，各 VF 直通给不同 VM | 硬件级复用、扩展性好；仍需 IOMMU 保证 VF 间隔离 |

### IOMMU

IOMMU（Input-Output Memory Management Unit）是**面向设备的 MMU**：CPU 通过 MMU 把虚拟地址转换为物理地址，设备则通过 IOMMU 把 I/O 虚拟地址（IOVA）转换为宿主机物理地址（HPA）。

![image](../assets/vm/IOMMU-intruduction.png)

没有 IOMMU 时，设备 DMA 直接使用物理地址，直通给 VM 的设备可以读写任意宿主内存；有了 IOMMU，DMA 请求必须先经过地址翻译和权限检查，才能访问目标内存。主要能力：

- **DMA 重映射**：把设备发出的 IOVA 翻译为 HPA，为每个设备/IOMMU domain 维护独立页表；直通场景下可把 Guest 的 DMA 地址映射到该 VM 对应的物理内存，防止跨 VM 越界访问。
- **内存保护**：对 DMA 读写做权限检查，阻止设备访问未授权的物理内存。
- **中断重映射**：对 MSI/MSI-X 中断的地址和数据做重映射，把中断正确投递给目标 vCPU/APIC，并防止设备伪造中断。
- **共享页表与翻译缓存**：部分硬件支持 PASID、ATS 等能力，让设备与 CPU 共享地址空间或缓存翻译结果，降低翻译开销。
- **IOMMU Group**：Linux 按 IOMMU 隔离边界给设备分组；同一 Group 内的设备无法单独隔离，通常需要整组直通，或依赖 ACS 支持拆分。

典型硬件实现包括 Intel VT-d、AMD-Vi 和 ARM SMMU；Linux 中设备直通一般通过 VFIO + IOMMU 驱动完成。==设备直通和 SR-IOV 的隔离能力都建立在 IOMMU 之上==。

![image](../assets/vm/VFIO-设备虚拟化-设备透传.png)


---

参考资料：
- [硬件虚拟化在不同平台的实现：X86、ARM 和 RISC-V 【bilibili】](https://www.bilibili.com/video/BV1Zs4y1L7KZ/?share_source=copy_web&vd_source=99b0a39d761569961fff788a64be9022)
