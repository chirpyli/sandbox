---
title: Fast Sandbox
slug: fast-sandbox
description: Fast Sandbox 是一个运行时后端，将 OpenSandbox 连接到外部的 fast-sandbox 平台。它在预热的 Fastlet pod 内提供基于模板的 Firecracker microVM 沙箱，从而把每沙箱的 Kub…
category: opensandbox
order: 8
draft: false·
---
# Fast Sandbox

Fast Sandbox 是一个运行时后端，将 OpenSandbox 连接到外部的 [fast-sandbox](https://github.com/opensandbox-group/fast-sandbox) 平台。它在预热的 **Fastlet** pod 内提供基于模板的 **Firecracker microVM** 沙箱，从而把每沙箱的 Kubernetes 调度、watch 传播和 kubelet 路径从创建热路径中移除。

## 架构

**Fast Sandbox是构建在Kubernetes之上的高性能Sandbox运行时，基于Firecracker microVM。**

![image](../assets/opensandbox/system-overview.svg)

Fast Sandbox是依赖k8s的，实现中需要fast-sandbox-controller控制器。负责：运行 sandbox.fast.io 的 reconciler/controller，把 CRD 中的期望状态落成现实：模板构建、Fastlet pool、沙箱放置、快照完成等。

Fast Sandbox 将 Firecracker microVM 的虚拟机隔离与快照启动能力带到Kubernetes，面向需要频繁创建和回收执行环境的场景：AI Agent、代码解释器，以及按需开发和测试沙箱。

Kubernetes 管理资源容量和生命周期期望状态。预热的 **Fastlet Pod** 承载多个 Sandbox，Firecracker 运行时从预先构建的快照恢复每个实例。创建 Sandbox 时直接复用已有容量，无需为每次请求重新调度和启动一个 Kubernetes Pod。

设计思想：Kubernetes 负责持久意图（durable intent）；Fastlet 负责原子准入（atomic admission）。

## 部署拓扑

```mermaid
flowchart LR
  Client["fastctl / Go SDK / Python SDK"]
  API["Kubernetes API<br/>Sandbox 与 SandboxPool CRD"]
  FP["Fast-Path Server<br/>多活"]
  RC["Reconciler<br/>Leader 选举"]
  SP["Sandbox Proxy<br/>多活"]
  FPOD["Fastlet Pod<br/>Fastlet + Fastlet Proxy"]
  Driver["RuntimeDriver"]
  Runtime["runc / gVisor / Kata / Firecracker"]
  Infra["私有网络<br/>Infra Components"]
  Janitor["NodeJanitor<br/>每节点"]

  Client -->|"命令式创建"| FP
  Client -->|"声明式对象"| API
  FP -->|"持久化意图"| API
  RC <-->|"监听并协调"| API
  FP -->|"经过认证的原子创建"| FPOD
  RC -->|"经过认证的检查 / 删除 / 排空"| FPOD
  Client -->|"组件协议"| SP
  SP -->|"经过认证的路由"| FPOD
  FPOD --> Driver --> Runtime --> Infra
  Janitor -->|"孤儿资源清理"| Runtime
```

### 部署单元

| 单元                    | 可用性                   | 职责                                                    |
| ----------------------- | ------------------------ | ------------------------------------------------------- |
| Fast-Path Server        | 多活 Deployment          | gRPC API、幂等创建、本地 Registry、Top-K 放置、路由凭据 |
| Sandbox 和池 Reconciler | Leader 选举的 Deployment | 声明式生命周期、池扩缩容与排空、恢复、状态投影          |
| Sandbox Proxy           | 多活 Deployment          | 经过认证的透明 HTTP 与流式代理                          |
| Fastlet Pod             | 池管理的 Pod             | 原子准入、Runtime/网络/Infra 编排、本地 Fastlet Proxy   |
| NodeJanitor             | 每节点 DaemonSet         | 执行失联 Fastlet 已无法完成的代际隔离清理               |

一个 `controller` 二进制文件提供三种部署角色：

- `--role=fastpath` 在不进行 Leader 选举的情况下运行 Fast-Path；
- `--role=controller` 运行通过 Leader 选举产生的 Reconciler；
- `--role=all`  开发使用，两者合并。生产环境不建议。

一体化角色不是生产环境的高可用拓扑。

```sh
# 开发可以--role=all，生成环境不推荐这么使用
postgres@slpc:~/works/opensource/fast-sandbox$ kubectl exec -it -n opensandbox-system fast-sandbox-controller-5694d9499b-nhfbw -- ps -ef 
PID   USER     TIME  COMMAND
    1 root      0:15 ./controller --role=all --metrics-bind-address=:9091 --health-probe-bind-address=:5758 --fastpath-bind-address=:9090 --sandboxtemplate-builder-image=
   20 root      0:00 ps -ef
```

生产环境推荐拆分为controller和fastpath

```sh
postgres@slpc:~/works/opensource/OpenSandbox$ kubectl exec -it  -n opensandbox-system fast-sandbox-controller-5c598477c4-ccq89 -- ps
PID   USER     TIME  COMMAND
    1 root      0:00 ./controller --role=controller --metrics-bind-address=:9091 --health-probe-bind-address=:5758 --sandboxtemplate-builder-image=opensandbox/fsb-sandbox
   14 root      0:00 ps

postgres@slpc:~/works/opensource/OpenSandbox$ kubectl exec -it  -n opensandbox-system fast-sandbox-fastpath-698b87bbf8-6z5w6 -- ps
PID   USER     TIME  COMMAND
    1 root      0:00 ./controller --role=fastpath --metrics-bind-address=:9091 
   19 root      0:00 ps
```

安装部署后：

```sh
postgres@slpc:~/works/opensource/OpenSandbox$ kubectl get pods -n opensandbox-system 
NAME                                              READY   STATUS    RESTARTS         AGE
fast-sandbox-controller-5c598477c4-ccq89          1/1     Running   0                83s
fast-sandbox-controller-5c598477c4-wlkbm          1/1     Running   0                83s
fast-sandbox-fastpath-698b87bbf8-6z5w6            1/1     Running   0                8m5s
fast-sandbox-fastpath-698b87bbf8-dfckx            1/1     Running   0                8m5s
fast-sandbox-fastpath-698b87bbf8-m54wg            1/1     Running   0                8m5s
firecracker-runtime-7bpxp                         2/2     Running   25 (7h36m ago)   7d3h
firecracker-runtime-7fjpg                         2/2     Running   10 (7h36m ago)   7d3h
firecracker-runtime-9lffk                         2/2     Running   10 (7h36m ago)   7d3h
firecracker-runtime-tz5zt                         2/2     Running   10 (7h36m ago)   7d3h
opensandbox-console-bff-f4f49c58-ggl85            1/1     Running   0                20h
opensandbox-console-web-58447b465d-kfsrr          1/1     Running   2 (7h35m ago)    20h
opensandbox-controller-manager-646fd5bc6f-wj76k   1/1     Running   0                20h
opensandbox-ingress-gateway-84bf86dbc7-hdkzk      1/1     Running   2 (7h35m ago)    20h
opensandbox-ingress-gateway-84bf86dbc7-ns6tk      1/1     Running   2 (7h35m ago)    20h
opensandbox-server-6498585c9b-s9jc8               1/1     Running   9 (7h17m ago)    20h
opensandbox-server-docker-5495fd468f-q49dp        1/1     Running   66 (7h18m ago)   2d21h
```

## 动机

Kubernetes运行时的每沙箱路径包含一次API写入、scheduler和watch传播、kubelet reconcile、运行时启动，以及可能的镜像拉取。OpenSandbox已通过BatchSandbox **pool**（`extensions.poolRef`）缓解这一点，它去掉了pod启动，但仍保留K8s API写入和watch传播。对于需要快速供应的 AI agent 和 serverless 工作负载，==fast-sandbox进一步从每沙箱热路径中去掉scheduler/watch/kubelet工作==，同时仍通过同步CRD写入提交持久化意图。其放置是一个内存 Top-K 注册表（先镜像缓存亲和性，再归一化负载，再 stable-hash tiebreak），配合原子 Fastlet admission；运行时通过预热Fastlet pod内的直接containerd socket创建。==K8s保留用于它擅长的事——Fastlet Pod资源核算、集群管理和pool粒度调度==。

Fast Sandbox 在预热的 **Fastlet** pod 内将众多沙箱作为隔离运行时（container / gVisor / Kata / Firecracker）运行，通过 fast-sandbox 的 gRPC Fast-Path 控制面及其带认证的代理数据面访问。该架构把每沙箱的 K8s scheduler、watch 传播和 kubelet 路径从创建热路径中移除；对于需要快速供应的 AI agent 和 serverless 工作负载，fast-sandbox 进一步从每沙箱热路径中去掉 scheduler/watch/kubelet 工作，同时仍通过同步 CRD 写入提交持久化意图。

## 核心工作原理

FastSandbox由控制面和数据面组成，其中控制面包括如下组件：

- **Fast-Path Server**： gRPC Server，多活Deployment，面向OpenSandbox等，接收OpenSandbox的创建沙箱等请求，并调用Fastlet Pod的Fastlet，创建沙箱。
- **Fast Sandbox Controller**： FastSandbox控制器，依赖K8S，声明了Sandbox、SandboxPool、SandboxTemplate、SandboxSnapshot等CRD。

数据面：

- **Fastlet**：每个 Fastlet Pod 内的 sidecar，接收 Fastlet 发布的路由，再次校验物理隔离与代际，并把请求转发到 Sandbox 的私有 IP。

### 面临的问题

#### 物理节点资源管理

沙箱平台面临物理节点资源管理的问题，我们构建的是一个大规模的沙箱平台，是由非常多的物理节点构成的。如何管理这些物理节点资源就是沙箱平台必须要解决的问题。

同时，为了缩短创建沙箱的启动时间，我们需要尽量避免一些的冷启动过程。当我们创建沙箱，最终需要将沙箱调度到具体的物理节点上，我们不应该在热路径上还在构建沙箱的运行环境，而是应该在已预热好的环境（Fastlet Pod）中创建沙箱。即这个节点已经为我们构建好了沙箱运行所需的所有环境。

在fast-sandbox中，物理节点资源的管理交给了K8S，由k8s为fast-sandbox提供与管理运行沙箱所需的物理节点资源。fast-sandbox创建了CRD `SandboxPool`。这个SandboxPool，并非是agent-sandbox中的预热沙箱池，而是一个沙箱节点资源池。`SandboxPool`中会创建一定数量的Pod，在Pod内部创建众多沙箱。

`SandboxPool`中，声明了沙箱池的数量，资源要求，运行时（firecracker,kata,...），fastlet容器镜像，即创建了多个Pod，Pod中运行fastlet容器。后续由fastlet在Pod中创建多个沙箱。

```yaml
apiVersion: sandbox.fast.io/v1alpha2
kind: SandboxPool
metadata:
  name: firecracker-pool
  namespace: fast-sandbox-system
spec:
  fastletTemplate:
    spec:
      containers:
      - name: fastlet
        image: fast-sandbox/fastlet:dev
        imagePullPolicy: IfNotPresent
        env:
        - name: FAST_SANDBOX_RUNTIME_AGENT_SOCKET
          value: /run/fast-sandbox/firecracker/runtime.sock
        # VM 暂停期间，Live-snapshot dump 先落到这个快速 spill 区域，
        # resume 后再移动到 StateRoot：业务可见的 pause 窗口承担的是 spill
        # 区域的带宽，而不是（网络后端）StateRoot 的带宽。sizeLimit 必须覆盖
        # 最大 sandbox 内存及额外开销（经验法则：2 × memory + 1Gi）。
        # 这种 Memory-backed emptyDir 适合测试集群；生产环境应优先使用本地
        # NVMe 的 hostPath —— RAM-backed 方案会占用与 dump 等量的节点内存。
        # 参见 docs/guides/sandbox-snapshots.md。
        - name: FAST_SANDBOX_SNAPSHOT_SPILL_DIR
          value: /spill
        volumeMounts:
        - name: agent-socket
          mountPath: /run/fast-sandbox/firecracker
        - name: snapshot-spill
          mountPath: /spill
      volumes:
      - name: agent-socket
        hostPath:
          path: /run/fast-sandbox/firecracker
          type: DirectoryOrCreate
      - name: snapshot-spill
        emptyDir:
          medium: Memory
          sizeLimit: 2Gi
      nodeSelector:
        fast-sandbox.io/firecracker-node: "true"
      # P2P 是标准拓扑：每个节点只保留一个 fastlet
      #（podAntiAffinity 将 poolMin=2 的 fastlet 分散到两个 firecracker 节点上），
      # 因此每个节点上的 warmImages 预热都会通过另一个节点的节点级 DART peer 拉取 ——
      # 第二次拉取就是 stage-2 断言所测量的 P2P 事件。在单节点环境下这是 no-op
      #（只有一个符合条件的节点）。
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  app: sandbox-fastlet
              topologyKey: kubernetes.io/hostname
  capacity:
    poolMin: 2
    poolMax: 2
    bufferMin: 0
    bufferMax: 0
  maxSandboxesPerPod: 5
  runtime: firecracker
  # 不声明 infraComponents：execd 已由 SandboxTemplate builder（spec.execd）
  # 烘焙进 golden snapshot，因此无需 GuestCopy 投递（也无需 containerd 拉取）。
  # proxy e2e 通过 PORT 路由探测 execd 的 /ping
  #（ResolveEndpoint port 44772 -> sandbox-proxy -> fastlet-proxy -> guest），
  # 该路由不要求声明 component。
  sandboxResources:
    cpu: "1"
    memory: 512Mi
    pids: 128
  # warmImages 查找是逐字节精确的（agent 解析 index/<sha256(image)>，
  # 不做 normalization），因此该条目必须与构建出的模板的 spec.image 完全一致。
  # integration 环境会在应用前将其渲染为（可能被镜像改写过的）SBX_IMAGE；
  # 手工应用该 sample 时，请保持默认值同步。
  warmImages:
  - alpine:3.19
```

fast-sandbox会对SandboxPool进行调谐：

```
# SandboxPool 协调流程

Pool 控制器不负责单个 Sandbox 的放置，而是维持“可接收新实例的容量”：

	Reconcile(SandboxPool)
	  │
	  ├─ 解析 Pool 模板、runtime 能力与环境配置
	  ├─ 计算期望副本数（slot 上限或 ResourceAware 有效容量）
	  ├─ 创建/替换 Fastlet Pod（注入 proxy、认证锚点、资源策略）
	  ├─ 排水与缩容（drain annotation、等待实例清空、再删除 Pod）
	  └─ 聚合 Fastlet 心跳与 Pod 状态，更新 Pool conditions
```

#### 沙箱调度问题

创建沙箱时会面临一个问题，在哪个节点创建沙箱？具体一点，就是在SandboxPool中的哪个Pod创建沙箱？调度时需要考虑哪些点：

- 资源是否满足，负载情况
- 节点亲和性，优先选择已有镜像的节点

```go
// FastPathCandidates 刻意只访问注册表：它不会发出 Kubernetes API 请求，从而把首次创建的快路径控制在两次 IO 以内。
func (o *Orchestrator) FastPathCandidates(sandbox *apiv1alpha2.Sandbox, stableKey string) ([]placement.FastletInfo, error) {
	return o.FastPathCandidatesMatching(sandbox, stableKey, RuntimeParameters{}, nil)
}

// FastPathCandidatesMatching 在 Top-K 之前过滤候选且不增加 Kubernetes IO。
// 排除集合只作用于本次创建，不改变注册表自身的准入结果。
func (o *Orchestrator) FastPathCandidatesMatching(sandbox *apiv1alpha2.Sandbox, stableKey string, parameters RuntimeParameters, excluded map[placement.FastletID]struct{}) ([]placement.FastletInfo, error) {
	if sandbox == nil {
		return nil, errors.New("Sandbox is required")
	}
	candidates := o.topK(placement.CandidateRequest{
		Namespace: sandbox.Namespace, PoolName: sandbox.Spec.PoolRef,
		Image: sandbox.Spec.Image, StableKey: stableKey, RequiredCapability: requiredCreateCapability(sandbox),
		RuntimeName: parameters.RuntimeName, RuntimeProfileHash: parameters.RuntimeProfileHash,
		ResourceProfileHash: parameters.ResourceProfileHash, InfraRevision: parameters.InfraRevision,
		FastletRevision: parameters.FastletRevision, ExcludedFastlets: excluded,
		ResourceMode: o.EffectivePlacementMode(parameters.ResourceMode), Demand: parameters.ResourceDemand,
	})
	if len(candidates) == 0 {
		return nil, ErrNoCandidate
	}
	return candidates, nil
}
```

`CandidateRequest`：描述一次放置的硬性要求与排序偏好，包括SandboxPool名称，Image，Runtime，资源需求等。

`TopK(request CandidateRequest, k int)`函数，根据请求，返回至多k个后续fastlet节点（Pod）。

- 对每个节点施加硬过滤（身份、就绪、新鲜度、容量、runtime/profile/能力），只保留真的可用的候选。
- 对剩余候选排序：判断节点是否已有请求镜像的本地缓存，镜像命中优先，其次主导资源负载桶。排序：镜像命中 → 负载桶 → server seed → 请求稳定键

沙箱调度时，需要知晓每个fastlet节点信息，对此需要维护一个注册表`InMemoryRegistry`。对此，需要通过心跳周期性等方式获取fastlet节点信息，每次心跳并不获取全部节点信息，而是指选择一部分，降低对业务的影响。具体源码参见`fastletcontrol`模块。因为内存缓存中的信息滞后与fastlet，所以最终沙箱调度到fastlet时，可能并不能满足沙箱创建条件，需要由fastlet原子准入兜底，此时需要重新进行沙箱调度，再调度到其他fastlet节点。（此种情况发生的概率较低，这也是内存注册表存在的意义，在沙箱创建的关键路径上，不要同步请求fastlet节点信息，交给后台异步进行维护）。

```go
// InMemoryRegistry 是单个控制面副本的调度缓存，不持久化、不做跨副本复制。每个副本
// 独立收敛到同一份 Kubernetes 与 Fastlet 事实，因此无需分布式锁；代价是瞬时视图
// 可能不同，但这只影响候选顺序，最终由 Fastlet 原子准入兜底。
type InMemoryRegistry struct {
	mu         sync.RWMutex
	fastlets   map[FastletID]*fastletSlot
	staleAfter atomic.Int64
	clock      func() time.Time
	serverSeed string
}
type fastletSlot struct {
	mu   sync.RWMutex
	info FastletInfo
}
```

这个注册表中是每个fastlet节点信息及资源占用情况等。这个信息是后台会异步的进行心跳同步。是供调度使用的缓存视图，滞后于fastlet的真实状态。

```go
type FastletInfo struct {
	ID        FastletID
	Namespace string
	PodName   string
	PodUID    string
	PodIP     string
	NodeName  string
	PoolName  string

	RuntimeName         apiv1alpha2.RuntimeName
	RuntimeProfileHash  string
	ResourceProfileHash string
	InfraRevision       string
	FastletRevision     string
	InfraReady          bool
	PreparedArtifacts   []string
	WarmImages          []fastletapi.WarmImageState
	// Capabilities 是心跳通告的功能能力（fastletapi.CapabilityXxx）。派发点据此
	// 把关，使一个会被旧 Fastlet 静默忽略的请求永远不会到达该 Fastlet；列表缺失
	// 表示只有基线行为。
	Capabilities   []string
	PodReady       bool
	RuntimeReady   bool
	DrainRequested bool
	Draining       bool

	Admission fastletapi.AdmissionStatus
	// ResourceCapacity 是 Controller 解析出的、投射在被 watch 的 Pod 上的 Sandbox
	// 承诺容量。ResourceReceivedAt 是带版本的 Fastlet 资源准入快照的本地接收时间。
	// 账本分三部分：Capacity 是上限，Committed 是 Fastlet 已确认的占用，InFlight 是
	// 本副本已选中但尚未收到响应的草稿；调度只看 Committed+InFlight，避免在 RTT 内
	// 把同一份余量重复分配。ResourceReceivedAt 而非心跳时间参与新鲜度判断，因为账本
	// 可能因版本冲突而落后于心跳。
	ResourceCapacity   ResourceDemand
	ResourceCommitted  ResourceDemand
	InFlightResources  ResourceDemand
	InFlightSlots      int
	ResourceReceivedAt time.Time
	resourceFence      resourceRevision

	// 缓存清单只用于软性亲和（优先选择已有镜像的节点），因此必须要求 CacheComplete：
	// 增量心跳中的未补全清单不能当作"镜像不存在"或"镜像存在"的权威结论。
	Images          []string
	CacheEpoch      string
	CacheRevision   uint64
	CacheComplete   bool
	SandboxStatuses map[string]fastletapi.SandboxStatus

	// 新鲜度与退避字段：LastHeartbeat 决定观测是否过期，RejectedUntil 记录一次容量类
	// 拒绝后的冷却窗口，避免失败后立即重试同一节点。
	HeartbeatSequence uint64
	LastHeartbeat     time.Time
	PodObservedAt     time.Time
	RejectedUntil     time.Time
}
```

### 控制面

控制面包括如下组件：

- fastpath server：负责响应上层OpenSandbox发送的创建沙箱等请求的gRPC Server
- fast-sandbox-controller： 负责管理沙箱池等自定义资源的controller

#### Fast-Path Server

fast-path server是一个gRPC Server，负责接收上层OpenSandbox发送的创建沙箱等请求，并调用Fastlet Pod的Fastlet，创建沙箱。

```go
type Server struct {
	K8sClient client.Client

	// FastPath 与“节点选择 + Fastlet 执行”之间唯一的依赖通道
	// Server 不必自己持有 placement 注册表、也不必自己发 Fastlet RPC
	// Server 自己只负责 gRPC 语义、幂等、CRD 持久化和错误映射
	Orchestrator *orchestration.Orchestrator
  // ...
}
```

具体rpc服务接口如下。核心是提供沙箱生命周期具体实现，例如创建/暂停/恢复/删除沙箱，沙箱快照的创建/删除等实现。

```go
service FastPathService {
  rpc CreateRootfsSandbox(CreateRootfsSandboxRequest) returns (CreateSandboxResponse);
  rpc CreateSandbox(CreateSandboxRequest) returns (CreateSandboxResponse);
  rpc DeleteSandbox(DeleteRequest) returns (DeleteResponse);
  rpc UpdateSandbox(UpdateSandboxRequest) returns (UpdateSandboxResponse);
  rpc ListSandboxes(ListSandboxesRequest) returns (ListSandboxesResponse);
  rpc GetSandbox(GetSandboxRequest) returns (GetSandboxResponse);
  rpc GetSandboxDiagnostics(SandboxDiagnosticsRequest) returns (SandboxDiagnosticsResponse);
  rpc ResolveEndpoint(ResolveEndpointRequest) returns (ResolveEndpointResponse);
  rpc GetPool(GetPoolRequest) returns (PoolInfo);
  rpc ListPools(ListPoolsRequest) returns (ListPoolsResponse);
  // CreateSandboxSnapshot 对运行中的 Sandbox 执行 snapshot，并将 artifact 集合
  // 发布到原生 artifact store 或 OCI registry。
  // 该方法在 intent 已持久化且 snapshot 已触发后返回；
  // 完成情况通过 GetSandboxSnapshot 观察。
  rpc CreateSandboxSnapshot(CreateSandboxSnapshotRequest) returns (CreateSandboxSnapshotResponse);
  rpc GetSandboxSnapshot(GetSandboxSnapshotRequest) returns (GetSandboxSnapshotResponse);
  rpc DeleteSandboxSnapshot(DeleteSandboxSnapshotRequest) returns (DeleteSandboxSnapshotResponse);
  // PauseSandbox 将处于 Ready 的 Sandbox checkpoint 到 artifact store，
  // 并释放其 runtime。该方法在 desired state 持久化后返回；
  // 完成情况（runtime_state 为 PAUSED 且 checkpoint 已持久化）通过
  // GetSandbox 观察。Pause 是一种 desired state，而非一次性对象：
  // 以相同效果重放该调用是幂等的。
  rpc PauseSandbox(PauseSandboxRequest) returns (PauseSandboxResponse);
  // ResumeSandbox 将 desired state 切回 Running，并重新调度已 checkpoint 的
  // Sandbox，可能调度到另一台 Fastlet。完成情况（runtime_state 为 READY）
  // 通过 GetSandbox 观察。
  rpc ResumeSandbox(ResumeSandboxRequest) returns (ResumeSandboxResponse);
  // InvokeHandlerAction 通过承载该 Sandbox 的 Fastlet，将 opaque payload 转发给
  // Sandbox 所属 Pool 中声明的 Action Handler，并将 handler 的 HTTP status 与 body
  // 原样作为该 handler 的 result 返回。
  // control plane 会校验 tenant 范围的 sandbox 所有权以及 handler 声明，
  // 但绝不解析 payload 或 handler 的响应：handler 的响应即同步 ack。
  rpc InvokeHandlerAction(InvokeHandlerActionRequest) returns (InvokeHandlerActionResponse);
}
```

很多具体的沙箱任务还是由fastlet去完成的，因此需要有fast-path server去调用fastlet去完成沙箱的创建等任务。`Server.Orchestrator`相当于是fastlet的客户端，去向fastlet发起请求。

```go
// FastletClient 是编排器发起 Fastlet 节点 RPC 的契约；目标节点由调用方传入的 Pod IP 指定。
type FastletClient interface {
	// Heartbeat 拉取节点的容量、缓存游标与本地 Sandbox 视图；必须无副作用，重复调用只用于收敛注册表观测。
	Heartbeat(context.Context, string, *fastletapi.HeartbeatRequest) (*fastletapi.HeartbeatResponse, error)
	// CreateSandbox 在目标 Fastlet 上执行原子准入；相同的 RequestID 重试必须得到幂等结果（Created 或 Existing），不能产生第二个实例。
	CreateSandbox(context.Context, string, *fastletapi.CreateSandboxRequest) (*fastletapi.CreateSandboxResponse, error)
	// InspectSandbox 读取 Fastlet 的本地权威状态，用于在 CRD 投影滞后时判断实例是否真实存活。
	InspectSandbox(context.Context, string, *fastletapi.InspectSandboxRequest) (*fastletapi.InspectSandboxResponse, error)
	// DeleteSandbox 清理实例并回传准入快照；调用方把它当作可重试的幂等操作，仅在明确 NotFound 时才认定运行时已消失。
	DeleteSandbox(context.Context, string, *fastletapi.DeleteSandboxRequest) (*fastletapi.DeleteSandboxResponse, error)
	// CreateSnapshot 在实例所属节点上创建快照/检查点；身份绑定当前分配代际，避免误操作替换后的实例。
	CreateSnapshot(context.Context, string, *fastletapi.CreateSnapshotRequest) (*fastletapi.CreateSnapshotResponse, error)
	// InspectSnapshot 查询快照任务的节点侧进度与结果，供协调器投影 CRD 状态。
	InspectSnapshot(context.Context, string, *fastletapi.InspectSnapshotRequest) (*fastletapi.InspectSnapshotResponse, error)
	// DeleteSnapshot 尽力回收节点上的快照产物，不负责删除已发布到存储的对象。
	DeleteSnapshot(context.Context, string, *fastletapi.DeleteSnapshotRequest) (*fastletapi.DeleteSnapshotResponse, error)
}
```

##### 沙箱创建

沙箱创建核心处理过程：

- 参数校验，确保创建沙箱请求中`request.Image`与`request.PoolRef`不同时为空
- 通过请求中的`request.PoolRef`获取`SandboxPool`
- 

```go
// createSandbox 执行完整的创建状态机：校验请求、解析 Pool 与资源、持久化 intent、
// 选择候选并调用 Fastlet。rootfsDigest 非空时走 Firecracker rootfs 覆盖路径。
func (s *Server) createSandbox(ctx context.Context, request *fastpathv2.CreateSandboxRequest, rootfsDigest, overrideIntentHash string, replayUID types.UID) (_ *fastpathv2.CreateSandboxResponse, resultErr error) {

	// 参数校验先于任何 I/O：request ID、过期时间、失败策略或 binding 非法时，
	// 不应产生 CRD、assignment 或 Fastlet 副作用。
	s.validateCreateRequest(request);

	// Pool 是 runtime、资源契约与 handler 声明的唯一来源；后续候选过滤、binding
	// 校验与资源解析都基于这一次读取，避免请求内看到不同 revision。
	pool, err := s.getPool(ctx, request.Namespace, request.PoolRef)

	// binding 必须先用 Pool 声明的 handler 集合校验：未声明、重复或超长的 handler
	// 在这里就被拒绝，而不是等到 Fastlet 侧才失败。
	bindings, err := buildActionBindings(request, pool)
	if err != nil {
		return nil, err
	}
	// nil 表示有意继承 Pool 的 sandboxResources 默认值；显式覆盖随后由
	// fastPathRuntimeParameters 按 ResourceAware 策略解析。
	resources, err := apiSandboxResourceRequirements(request.Resources)
	if err != nil {
		return nil, status.Error(codes.InvalidArgument, err.Error())
	}
	// 在任何下游日志之前注入身份。该路径上的 helper 都通过 ctx logger
	// 记录日志，必须携带 request_id/namespace。
	ctx = observability.WithIdentity(ctx, observability.Identity{RequestID: request.RequestId, Namespace: request.Namespace, SandboxName: request.RequestId})
	// createSpecHash 是幂等恢复的 spec fence：同一 request ID 但 spec 不同时不能
	// 复用既有 intent（见 loadExistingCreateIntent）。所以必须在写 CRD 之前计算。
	createSpecHash, err := CreateSpecHash(request)
	if err != nil {
		return nil, status.Errorf(codes.InvalidArgument, "hash create request: %v", err)
	}
	// orchestrator 负责候选选择、assignment CAS 与 Fastlet RPC；未配置时直接失败，
	// 避免请求进入“intent 已写但没有 runtime 能力”的半完成状态。
	orchestrator, err := s.orchestrator()
	if err != nil {
		return nil, status.Error(codes.FailedPrecondition, err.Error())
	}
	// rootfsDigest 参与资源解析，只有启用 ResourceAware placement 的 Firecracker Pool
	// 才能保证本次覆盖与候选排序使用同一资源视角。
	if rootfsDigest != "" && (pool.Spec.Runtime != apiv1alpha2.RuntimeFirecracker || orchestrator.EffectivePlacementMode(pool.Spec.SandboxResources.ResourceMode()) != apiv1alpha2.SandboxResourceModeResourceAware) {
		return nil, status.Error(codes.InvalidArgument, "rootfs resource overrides require active ResourceAware placement on a Firecracker pool")
	}
	// CRD 在 Create 之前就带有 finalizer 与初始 assignment annotation（见
	// sandboxFromCreateRequest），因此对象一旦可见就具备清理保护与 durable fence。
	sandbox := newSandboxCRD(request, bindings, resources, createSpecHash)
	// replay 时预置原 UID，使 Create 以 UID 冲突而非“同名新建”失败，从而进入幂等
	// 恢复路径；新请求为空，由 API server 分配 UID。
	sandbox.UID = replayUID
	// rootfs 覆盖把 digest 与覆盖意图 hash 一并写进 spec hash，确保“同一 request ID
	// 但不同 rootfs/覆盖参数”不会被误判为同一次 intent。
	if rootfsDigest != "" {
		sandbox.Annotations[assignment.AnnotationRootfsBootDigest] = rootfsDigest
		sandbox.Annotations[assignment.AnnotationCreateSpecHash] = createSpecHash + ":" + rootfsDigest + ":" + overrideIntentHash
	}
	// 在 intent 持久化前声明 RPC 所有权。本进程内的 reconciler 可以投影 status，
	// 但不能并发发起 runtime 调用；跨进程仍由 durable assignment CAS 隔离。
	releaseCreate := orchestrator.BeginFastPathCreate(client.ObjectKeyFromObject(sandbox))
	defer releaseCreate()
	// 资源契约只解析一次：LegacySlot 只产出 limits，ResourceAware 还推导 request
	// 与 placement demand；后续候选排序与 Fastlet 调用必须复用同一结果。
	parameters, err := fastPathRuntimeParameters(pool, sandbox)
	if err != nil {
		return nil, status.Errorf(codes.InvalidArgument, "resolve Sandbox resources: %v", err)
	}
	// 解析结果写入 annotation 而非 status：创建阶段还没有 status 可写，reconciler
	// 也需要通过 annotation 看到与本次 Create 相同的资源视角。
	assignment.ProjectResolvedResourceAnnotations(sandbox, pool.Spec.SandboxResources.Hash(), parameters.ResolvedResources)
	// 候选按稳定 key 排序，并把首个候选写成 durable assignment annotation；这一步
	// 只选择目标，不产生 runtime 副作用。
	rankedFastlets, envelope, selectionErr := s.selectFastletsForPool(ctx, orchestrator, sandbox, request.RequestId, parameters)
	// ResourceExhausted 不立即失败：可能是更早的模糊尝试已经持久化 intent，需要按
	// request ID 恢复它；其他错误（如候选配置非法）无法幂等处理，直接返回。
	if selectionErr != nil && status.Code(selectionErr) != codes.ResourceExhausted {
		return nil, selectionErr
	}
	// 失败的 Create 不能留下新的 intent 供 Controller 执行。capacity 耗尽仍可能与
	// 更早的模糊尝试竞态，因此只按相同 request ID 恢复已经 durable 的身份。
	if selectionErr != nil || replayUID != "" {
		// loadReplayCandidate 按 UID、request ID 与 spec hash 查找既有 intent；找不到时
		// 原样返回 selectionErr，而不是新建同名 Sandbox。
		accepted, err := s.loadReplayCandidate(ctx, plannedCreate{sandbox: sandbox, candidates: rankedFastlets, assignment: envelope, parameters: parameters}, selectionErr)
		if err != nil {
			return nil, err
		}
		// replay 仍要真正执行（或重放）runtime 创建，调用方才能拿到可用实例。
		observeCreateAccepted("idempotent", started, nil)
		acceptedObserved = true
		runtimeStarted := time.Now()
		observed, provisionErr := s.provisionRuntime(ctx, accepted, completion.fastlet)
		if provisionErr != nil {
			return nil, provisionErr
		}
		klog.FromContext(ctx).Info("fastpath sandbox create retry completed",
			"total", time.Since(started).String(), "runtime", time.Since(runtimeStarted).String())
		return &fastpathv2.CreateSandboxResponse{
			Sandbox: sandboxInfoFromFastlet(accepted.sandbox, observed), Generation: accepted.sandbox.Generation, Completion: completion.api,
		}, nil
	}
	// Create 冲突只有在相同身份和 spec 已持久化时才可幂等恢复，这里不能新建 intent。
	accepted, err := s.acceptCreateIntent(ctx, plannedCreate{
		sandbox: sandbox, candidates: rankedFastlets, assignment: envelope, parameters: parameters,
	})
	if err != nil {
		return nil, err
	}
	// created 表示本次调用是否真正写入了 CRD：只有这种 intent 在候选全部拒绝时
	// 允许回滚；复用他人 intent 时必须保留给原调用方或 Controller。
	if accepted.created {
		observeCreateAccepted("crd", started, nil)
	} else {
		observeCreateAccepted("idempotent", started, nil)
	}
	acceptedObserved = true
	prepDur := time.Since(prepStarted)
	// intent 已持久化但 assignment 投影尚未就绪时返回 Unavailable，让调用方用
	// 相同 request ID 重试，而不是回退为另一个 Sandbox。
	if len(accepted.candidates) == 0 {
		return nil, status.Error(codes.Unavailable, "Sandbox intent is persisted but assignment is not ready")
	}

	// 到这里 intent 已 durable，剩余步骤只产生 runtime 副作用。确定性拒绝可能回滚
	// 本次新建的 intent（见 finishRejectedCreate）；其余失败保留 assignment，由调用方
	// 用同一 request ID 重试或由 Controller 接管。
	runtimeStarted := time.Now()
	observed, err := s.provisionRuntime(ctx, accepted, completion.fastlet)
	runtimeDur := time.Since(runtimeStarted)
	if err != nil {
		return nil, err
	}
	klog.FromContext(ctx).Info("fastpath sandbox created",
		"total", time.Since(started).String(),
		"prep", prepDur.String(),
		"runtime", runtimeDur.String(),
	)
	return &fastpathv2.CreateSandboxResponse{
		Sandbox: sandboxInfoFromFastlet(accepted.sandbox, observed), Generation: accepted.sandbox.Generation, Completion: completion.api,
	}, nil
}
```

##### 沙箱暂停

##### 沙箱恢复

##### 沙箱快照

#### Fast Sandbox Controller

fastsandbox控制器，负责调谐如下CRD：

- SandboxPool
- SandboxTemplate
- Sandbox
- SandboxSnapshot

需要注意的是，在fastsandbox中，沙箱的元数据信息是保存在k8s的etcd中的，并不是外部PostgreSQL数据库，外部数据库中保存的是快照以及模板数据。

##### SandboxPool

首先创建沙箱池，构建沙箱运行所需的fastlet节点资源Pod。

```mermaid
flowchart LR
    A[解析 Pool 配置] --> B[算需求]
    B --> C[算期望 Pod 数]
    C --> D{对比现状}
    D -- 不够 --> E[建 Pod]
    D -- 多余 --> F[drain 空后删 Pod]
    D -- 版本旧 --> G[先建新 Pod，再 drain 旧 Pod]
    E --> H[回写 status]
    F --> H
    G --> H
```

> 为了加快沙箱的启动速度，还可以在`SandboxPool`中直接指定`warmImages`，Pool级的镜像预热清单，声明每个Fastlet应当提前拉取哪些镜像。

##### SandboxTemplate

##### Sandbox

##### SandboxSnapshot

### 数据面

fastlet-proxy

## Fastlet Pod

```mermaid
flowchart TB
  subgraph Pod["Fastlet Pod"]
    Control["Fastlet<br/>生命周期控制"]
    Proxy["Fastlet Proxy<br/>数据流量"]
    Driver["RuntimeDriver<br/>runc / gVisor / Kata / Firecracker"]
    Sandboxes["Sandbox 1 ... N"]

    Control --> Driver --> Sandboxes
    Proxy --> Sandboxes
  end
```

`Fastlet Pod`包含：

- `Fastlet`控制服务器；
- 一个原子准入存储；
- Runtime、网络、Infra和缓存管理器；
- 一个`Fastlet Proxy` sidecar。

Fastlet Pod UID是物理所有权隔离。重用Pod名称永远不会使旧的Runtime或路由重新有效。

我们查看一个具体的沙箱示例：

```sh
postgres@slpc:~/works/opensource/OpenSandbox$ kubectl get sandboxes.sandbox.fast.io -A
NAMESPACE               NAME                                       AGE
opensandbox-dataplane   fsb-254f675b-b3bd-4103-8956-0982188fb552   4m30s
postgres@slpc:~/works/opensource/OpenSandbox$ kubectl describe sandboxes.sandbox.fast.io -A
Name:         fsb-254f675b-b3bd-4103-8956-0982188fb552
Namespace:    opensandbox-dataplane
Labels:       sandbox.fast.io/created-by=fastpath
Annotations:  sandbox.fast.io/assignment:
                {"version":"v1","fastletName":"default-pool-fastlet-6mp65","fastletPodUID":"c686f8bb-81d6-4843-ae6c-7a06a807cada","nodeName":"node2","atte...
              sandbox.fast.io/create-spec-hash: 2334c813471f3d99083d359bcb605de062334fc650af7da457070983647c5f09
              sandbox.fast.io/request-id: fsb-254f675b-b3bd-4103-8956-0982188fb552
API Version:  sandbox.fast.io/v1alpha2
Kind:         Sandbox
Metadata:
  Creation Timestamp:  2026-12-03T09:19:14Z
  Finalizers:
    sandbox.fast.io/cleanup
  Generation:        1
  Resource Version:  13193108
  UID:               ea4bc5cf-c9dc-4beb-9e20-70c52d43bdea
Spec:
  Action Bindings:
    Handler:  egress
    Input:    {"defaultAction": "allow", "egress": []}
  Command:
    tail
    -f
    /dev/null
  Expire Time:               2026-12-05T11:19:14Z
  Failure Policy:            Manual
  Image:                     tpl-3bb08948-0b3e-410b-b405-e96cd1578602
  Pool Ref:                  default-pool
  Recovery Timeout Seconds:  60
  State:                     Running
Status:
  Action Bindings:
    Handler:               egress
    Last Transition Time:  2026-12-03T09:19:15Z
    State:                 Ready
  Conditions:
    Last Transition Time:  2026-12-03T09:19:14Z
    Message:               Sandbox resources are admissible under the Pool policy
    Observed Generation:   1
    Reason:                Resolved
    Status:                True
    Type:                  ResourceResolved
    Last Transition Time:  2026-12-03T09:19:15Z
    Message:               Runtime, data plane, Infra Components, and Action Bindings are Ready
    Observed Generation:   1
    Reason:                Ready
    Status:                True
    Type:                  Ready
  Data Plane:
    Last Transition Time:  2026-12-03T09:19:15Z
    Route Generation:      1
    State:                 Ready
  Infra Components:
    Last Transition Time:  2026-12-03T09:19:15Z
    Name:                  egress
    State:                 Ready
  Observed Generation:     1
  Placement:
    Attempt:          1
    Fastlet Name:     default-pool-fastlet-6mp65
    Fastlet Pod UID:  c686f8bb-81d6-4843-ae6c-7a06a807cada
  Runtime:
    Generation:            1
    Last Transition Time:  2026-12-03T09:19:15Z
    State:                 Ready
Events:                    <none>
```

继续创建一个沙箱:

```sh
postgres@slpc:~/works/opensource/OpenSandbox$ osb sandbox list
                                                                    Sandboxes                                                                  
╭──────────────────────────────────────────┬───────────┬──────────────────────────────────────────┬──────────────────────┬──────────────────────╮
│ ID                                       │ STATUS    │ IMAGE                                    │ CREATED_AT           │ EXPIRES_AT           │
├──────────────────────────────────────────┼───────────┼──────────────────────────────────────────┼──────────────────────┼──────────────────────┤
│ fsb-c7c95dba-aa87-4489-b876-6c16eb3b4e72 │ ● Running │ tpl-3bb08948-0b3e-410b-b405-e96cd1578602 │ 2026-12-03T09:30:24Z │ 2026-12-05T21:30:24Z │
│ fsb-254f675b-b3bd-4103-8956-0982188fb552 │ ● Running │ tpl-3bb08948-0b3e-410b-b405-e96cd1578602 │ 2026-12-03T09:19:14Z │ 2026-12-05T11:19:14Z │
╰──────────────────────────────────────────┴───────────┴──────────────────────────────────────────┴──────────────────────┴──────────────────────╯
postgres@slpc:~/works/opensource/OpenSandbox$ kubectl get sandboxes.sandbox.fast.io -A
NAMESPACE               NAME                                       AGE
opensandbox-dataplane   fsb-254f675b-b3bd-4103-8956-0982188fb552   11m
opensandbox-dataplane   fsb-c7c95dba-aa87-4489-b876-6c16eb3b4e72   12s

# Pod内2个firecracker沙箱
postgres@slpc:~/works/opensource/OpenSandbox$ kubectl exec -it -n opensandbox-dataplane default-pool-fastlet-6mp65 -- ps -ef
Defaulted container "fastlet" out of: fastlet, egress, fastlet-proxy
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 01:16 ?        00:00:33 /workspace/fastlet
root          38       1  0 09:19 ?        00:00:02 /firecracker --id ea4bc5cf-c
root         115       1  1 09:30 ?        00:00:00 /firecracker --id 8c2fd5fe-4
```

## NodeJanitor

`NodeJanitor`运行在受信节点上，清理孤儿containerd资源、网络命名空间和规则、Infra实例状态以及残留的Runtime进程。它在删除前会重新执行Kubernetes所有权检查和孤儿资源存留时长检查。
