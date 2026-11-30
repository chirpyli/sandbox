---
title: Agent 如何使用 Sandbox
slug: deepagent
description: 以 LangChain 与 Deep Agents 为例，梳理 Agent 运行时、Context Engineering、可插拔存储后端与沙箱执行的关系。
category: agent
order: 100
draft: false
---

# Agent如何使用Sandbox

我们需要理解Agent是如何使用Sandbox，首先要理解Agent是如何运行的。当前Agent的开发，已有非常多成熟的框架，这里我们以LangChain为例，介绍Agent是如何使用Sandbox的。

> 关于DeepAgent的深入学习，可参考https://github.com/datawhalechina/deepagents-in-action


## LangChain技术栈

在 LangChain 的技术栈中，Agent 开发被划分为三个层次。

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/01-framework-three-layer-architecture.png)

**底层：Agent Runtime（运行时层）— LangGraph**
Agent Runtime 是整个技术栈的基座，它解决的是“Agent 怎么可靠地运行”的问题：
- 持久化执行（Durable Execution）：Agent 运行到一半崩溃了，能从断点恢复
- 流式输出（Streaming）：让用户实时看到 Agent 的思考和操作过程
- 人机协作（Human-in-the-Loop）：在关键操作前暂停，等待人工审批
- 状态管理（Persistence）：跨对话保存上下文

LangGraph 就是这个底层运行时。它提供了一个基于图（Graph）的执行引擎，支持上面所有这些生产级特性。

**中间层：Agent Framework（框架层）— LangChain**

Agent Framework 构建在 Runtime 之上，提供更高层次的开发体验：模型抽象、工具接口、Agent 循环、中间件（Middleware）等。


**上层：Agent Harness（工具层）— Deep Agents**

Agent Harness 是一个开箱即用的Agent套件，它在Runtime和Framework 的基础上，预置了一整套经过验证的工具接口和中间件框架。Deep Agents就是这样一个 Harness。它利用 LangChain 的核心构建块（模型、工具接口），运行在 LangGraph 的运行时之上，提供以下能力；其中一部分默认装配，一部分需要应用按需配置：

> [从 Agent Framework 到 Agent Harness — Deep Agents 的诞生逻辑](https://datawhalechina.github.io/deepagents-in-action/chapters/ch01-agent-harness/)

### DeepAgent

#### DeepAgent核心设计理念：Context Engineering
Deep Agents 的技术核心可以用一个概念概括：Context Engineering（上下文工程）。

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/02-comparison-context-engineering.png)

传统的Agent开发中，所有信息都塞在prompt里，这会导致：
- 上下文窗口溢出：LLM 有 token 上限，文件一多就装不下
- 注意力稀释：信息越多，LLM 对关键信息的关注度越低
- 不可扩展：无法处理任意规模的项目

Deep Agents 的解决方案是引入一个虚拟文件系统，让 Agent 像人类一样工作：
- 需要读文件时，调用 read_file 按需读取
- 需要记录中间结果时，调用 write_file 写到文件里
- 需要搜索时，调用 grep 或 glob 查找
- 大文件只读取需要的部分（offset / limit 参数）

这样，Agent 的上下文里只保留当前步骤真正需要的信息，其余的都存在文件系统中，需要时再取。更巧妙的是，这个”文件系统”是虚拟的、可插拔的：
- 可以是内存中的临时存储（开发调试用）
- 可以是本地磁盘（处理真实文件）
- 可以是持久化数据库（跨会话保持记忆）
- 可以是远程沙箱（安全执行代码）
- 甚至可以混合使用（不同路径路由到不同后端）

这就是 Context Engineering——不是把所有信息都喂给 LLM，而是为 LLM 构建一个高效获取和管理信息的基础设施。

#### DeepAgent整体架构

Deep Agents 在 LangChain 的 Agent 循环周围装配 Middleware，最终由 LangGraph 执行。 Middleware 可以提供工具、扩展状态，也可以在模型调用和工具执行等环节介入处理。它们的 hooks 运行在编译后的执行图中。
![image](https://datawhalechina.github.io/deepagents-in-action/imgs/04-framework-deepagents-architecture.svg)

从上到下读这张图，可以分成四步：
1. 应用提供业务配置：选择模型，注册自定义工具，定义系统提示词，并配置 Backend、Skills、记忆文件等。
2. `create_deep_agent()`装配Harness：根据参数和当前Harness profile，组装内置与自定义Middleware，并准备工具和状态定义。
3. LangChain构建Agent循环：`create_deep_agent()`内部调用`create_agent()`，把模型、工具、中间件和运行配置交给框架。
4. LangGraph执行编译后的图：返回的Agent支持`invoke()`/`stream()`；配置Checkpointer和Store后，可以分别保存线程状态和跨线程数据。LangSmith用于观察、调试和评测运行过程。

          
[Context Engineering与竞品对比](https://datawhalechina.github.io/deepagents-in-action/pdfs/ch01-2.pdf)


当调用`agent.invoke()`后，开始执行，模型收到当前上下文，决定调用工具还是直接回答；工具执行结果返回上下文，再交给模型决定下一步。

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/05-flowchart-agent-loop.svg)

Middleware 让这个循环具备 Harness 能力：模型调用前可以整理上下文、注入技能索引或记忆内容，工具执行阶段可以检查权限、等待审批，或处理大体积结果。文件读写、计划维护和子任务委派，都是这个循环里可选择的工具动作。如果配置了人工审批，相关工具调用可以暂停；应用提交审批决定后，从中断处继续执行。

正常完成时，模型不再请求工具调用，生成最终回复。如果发生异常或达到运行限制，也可能提前结束；如果触发审批中断，则等待恢复。invoke() 不意味着底层只调用一次模型。


#### 虚拟文件系统
DeepAgent提供了内置文件工具，当前版本更新比较快，且尚未发布1.0版本，后续可能不止如下6种工具

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/07-infographic-six-tools.png)

之所以是虚拟文件系统，是因为只是借鉴了文件系统的相关概念，并不是真正的传统意义上的文件系统。

举个例子：当工具调用的输入或输出超过超过一定的限制是，DeepAgent会自动将完整内容写入虚拟文件系统，在对话历史种替换为文件路径引用，Agent需要时可以按需读回。

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/08-flowchart-context-management.png)

##### 可插拔的存储后端Backend

后端是智能体文件工具背后的存储与执行边界。具体的文件存到哪里，由后端（Backend）决定。DeepAgents的后端是可插拔的——你可以根据场景选择不同的存储策略。

这里Backend的概念，是解决智能体以为自己在操作的文件系统，物理上是什么？虚拟文件系统是一个抽象概念。例如宿主的真实磁盘（LocalShellBackend）还是远程Agent沙箱，还是其他的。当然在很多实际场景中是组合使用的，例如CompositeBackend：混合路由，沙箱做默认，执行命令等，文件操作State/Store做路由。还可以自定义存储后端Backend。

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/09-comparison-backends.png)


###### StateBackend（默认）：临时存储
文件存在 LangGraph 的 Agent State 中。特点：
- 同一个对话线程内持久化（多轮对话不丢失）
- 对话结束后丢失（换一个 thread 就没了）
- 主 Agent 和子 Agent 共享文件

适合场景：大多数情况下的默认选择，Agent 的”草稿纸”。
```python
from deepagents import create_deep_agent

# 默认就是 StateBackend，不需要显式指定
agent = create_deep_agent(model=model)
```


###### FilesystemBackend：本地磁盘

文件直接读写本地文件系统。特点：
- root_dir 指定 Agent 可访问的根目录；相对路径会被解析为绝对路径（Path(root_dir).resolve()），"." 即当前工作目录
- virtual_mode=True 启用路径沙箱（阻止 ..、~ 及越界的绝对路径），强烈建议开启；若为默认的 virtual_mode=False，即使设了 root_dir 也不提供任何越界保护
- 文件修改是永久的、不可逆的

```python
from deepagents.backends import FilesystemBackend

agent = create_deep_agent(
    model=model,
    backend=FilesystemBackend(root_dir=".", virtual_mode=True)
)
```

###### LocalShellBackend：本地 Shell 执行

LocalShellBackend是FilesystemBackend的扩展，在文件系统工具之外额外提供execute工具，可直接在宿主机运行Shell命令。特点：
- 命令通过 subprocess.run(shell=True) 执行，无任何沙箱隔离
- 支持 timeout（默认 120 秒）、max_output_bytes（默认 100,000）、env 等参数
- root_dir 作为命令的工作目录，但命令可访问系统上任意路径

```python
from deepagents.backends import LocalShellBackend

agent = create_deep_agent(
    model=model,
    backend=LocalShellBackend(root_dir=".", virtual_mode=True, env={"PATH": "/usr/bin:/bin"})
)
```

适合场景：本地开发环境的编程助手、你完全信任Agent行为的个人开发机。Agent可执行任意 Shell 命令，包括删除文件、外传数据、消耗资源。绝对不要在生产环境或多用户系统中使用。

###### StoreBackend：跨会话持久化

文件存在 LangGraph 的 Store 中。特点：
- 跨线程持久化——不同对话都能访问同一份文件
- namespace 参数控制数据隔离：lambda rt: (rt.server_info.user.identity,) 按用户隔离，防止数据混用
- 开发用 InMemoryStore，部署到 LangSmith 时省略 store 参数（平台自动配置）

```python
from langgraph.store.memory import InMemoryStore
from deepagents.backends import StoreBackend

agent = create_deep_agent(
    model=model,
    backend=StoreBackend(
        namespace=lambda rt: (rt.server_info.user.identity,),  # 按用户隔离数据
    ),
    store=InMemoryStore()  # 开发用；部署到 LangSmith 时可省略，平台自动提供
)
```

适合场景：长期记忆、跨会话的用户偏好、累积的知识库。

###### CompositeBackend：混合路由

不同路径走不同后端：
```python
from deepagents import create_deep_agent
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
from langgraph.store.memory import InMemoryStore

agent = create_deep_agent(
    model=model,
    backend=CompositeBackend(
        default=StateBackend(),            # 默认：临时存储
        routes={
            "/memories/": StoreBackend(
                namespace=lambda rt: (rt.server_info.user.identity,),
            ),
        }
    ),
    store=InMemoryStore()
)
```

###### 沙箱后端：安全代码执行
当使用沙箱后端（Modal、Daytona、Runloop 等）时，除了文件系统工具外，Agent 还会获得一个额外的 execute 工具，可以在隔离环境中执行 Shell 命令：
```python
# 沙箱后端自动提供 execute 工具
agent = create_deep_agent(
    model=model,
    backend=sandbox  # 沙箱实例
)
# Agent 现在可以运行: execute("pip install pandas && python analyze.py")
```
deepagent框架定义了沙箱后端的协议，需要agent开发者，根据选择的沙箱产品（SDK）去对接。
```python
BackendProtocol            (protocol.py:404)   文件语义契约，全部方法 raise NotImplementedError
   └── SandboxBackendProtocol (protocol.py:892)  + id 属性 + execute/aexecute
          └── BaseSandbox     (sandbox.py:1587)   用 execute() 反向实现所有文件操作
```
源码：
```python
class SandboxBackendProtocol(BackendProtocol):
    """Extension of `BackendProtocol` that adds shell command execution.

    Designed for backends running in isolated environments (containers, VMs,
    remote hosts).

    Adds `execute()`/`aexecute()` for shell commands and an `id` property.

    See `BaseSandbox` for a base class that implements all inherited file
    operations by delegating to `execute()`.
    """

    @property
    def id(self) -> str:
        """Unique identifier for the sandbox backend instance."""
        raise NotImplementedError

    def execute(
        self,
        command: str,
        *,
        timeout: int | None = None,
    ) -> ExecuteResponse:
        """Execute a shell command in the sandbox environment.

        Simplified interface optimized for LLM consumption.

        Args:
            command: Full shell command string to execute.
            timeout: Maximum time in seconds to wait for the command to complete.

                If None, uses the backend's default timeout.

                Callers should provide non-negative integer values for portable
                behavior across backends. A value of 0 may disable timeouts on
                backends that support no-timeout execution.

        Returns:
            `ExecuteResponse` with combined output, exit code, and truncation flag.
        """
        raise NotImplementedError

    async def aexecute(
        self,
        command: str,
        *,
        # ASYNC109 - timeout is a semantic parameter forwarded to the sync
        # implementation, not an asyncio.timeout() contract.
        timeout: int | None = None,  # noqa: ASYNC109
    ) -> ExecuteResponse:
        """Async version of execute."""
        # The middleware layer validates timeout support before calling, so
        # this guard only protects direct callers bypassing the middleware.
        if timeout is not None and execute_accepts_timeout(type(self)):
            return await asyncio.to_thread(self.execute, command, timeout=timeout)
        return await asyncio.to_thread(self.execute, command)


class BaseSandbox(SandboxBackendProtocol, ABC):
    """Base sandbox implementation with `execute()` as the core abstract method.

    This class provides default implementations for all protocol methods.
    File listing, grep, and glob use shell commands via `execute()`. Read uses
    a server-side Python script via `execute()` for paginated access. Write
    delegates content transfer to `upload_files()`. Edit uses a server-side
    script for small payloads and uploads old/new strings as temp files with
    a server-side replace for large ones.

    !!! note

        `BaseSandbox` does not reduce or partition the trust boundary of
        `execute()`. Its helper methods are convenience wrappers built on top of
        the subclass-provided command-execution primitive and assume callers who
        can use `BaseSandbox` already have whatever shell-execution capability
        that backend exposes.

    Subclasses must implement `execute()`, `upload_files()`, `download_files()`,
    and the `id` property.
    """

    grep_exclude_dirs: tuple[str, ...] = (".git",)
    """Directory names `grep` skips at any depth while searching.

    `.git` is skipped by default: it holds compressed object packs that cannot
    hold a useful literal match yet make up most of a repository's bytes, so
    searching a checkout reads it in full. Subclasses can extend the tuple (for
    example with `node_modules`) or set it to `()` to search everything. A
    search rooted at one of these directories still searches it.
    """

    enable_capture_offload: bool = False
    """Whether `FilesystemMiddleware` may use capture-at-source offload for `execute`.

    When `True`, large `execute` output is captured to a file in the sandbox and
    only a preview is returned, avoiding a round-trip back through the agent
    process. Defaults to `False` (opt-in) because the capture wrapper's shell and
    coreutils assumptions are not guaranteed on every sandbox image; subclasses
    known to be compatible set it to `True`. When `False`, `execute_with_offload`
    runs the command unwrapped and the middleware falls back to inline execution
    plus generic eviction.
    """

    @abstractmethod
    def execute(
        self,
        command: str,
        *,
        timeout: int | None = None,
    ) -> ExecuteResponse:
        """Execute a command in the sandbox and return `ExecuteResponse`.

        Args:
            command: Full shell command string to execute.
            timeout: Maximum time in seconds to wait for the command to complete.

                If `None`, uses the backend's default timeout.

        Returns:
            `ExecuteResponse` with combined output, exit code, and truncation flag.
        """
       # ... 
```


###### 实现自定义后端

如果内置后端不满足需求（比如要接入 S3 或 Postgres），可以实现`BackendProtocol`接口进行自定义。


#### 任务规划
write_todos可以帮助Agent拆解任务、追踪进度；write_todos的底层实现是LangChain的TodoListMiddleware。TodoListMiddleware会同时注入 write_todos 工具、todos状态和规划提示词。
```python
from deepagents import create_deep_agent
from langchain.agents.middleware import TodoListMiddleware

agent = create_deep_agent(
    model=model,
    middleware=[TodoListMiddleware()],
)
```



![image](https://datawhalechina.github.io/deepagents-in-action/imgs/10-flowchart-todo-workflow.png)

这里write_todos是一个注册给LLM的工具，具体的任务如何分解规划，是由LLM在推理过程中自主决定，即具体的规划逻辑是由模型填写的，并不是人工输入或提前程序写好的。这个工具相当于是给模型的一个提示词，意思是你可以在合适的时候通过任务规划分解的方式进行解决。

可以按配置方式理解 create_deep_agent() 组装的中间件
![image](https://datawhalechina.github.io/deepagents-in-action/imgs/11-framework-middleware-assembly.png)


![image](https://datawhalechina.github.io/deepagents-in-action/imgs/12-infographic-middleware.png)


[虚拟文件系统 — Deep Agents 的 Context Engineering 核心](https://datawhalechina.github.io/deepagents-in-action/chapters/ch03-virtual-filesystem/)


#### 子Agent委派与上下文隔离
子 Agent 的核心设计动机：Context Quarantine（上下文隔离）

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/13-comparison-context-quarantine.png)

子Agent可以自己定义
```python
from deepagents import create_deep_agent

# 定义一个研究型子 Agent
research_subagent = {
    "name": "researcher",                # 必填：唯一标识符
    "description": "深入研究特定主题，搜索多个信息源并整理成摘要",  # 必填：主 Agent 靠它决定何时委派
    "system_prompt": """你是一位专业的研究员。你的任务是：
1. 把研究问题拆解为多个搜索查询
2. 用 internet_search 搜索相关信息
3. 整理发现，写成简洁摘要
4. 列出关键发现和信息来源

注意：返回结果控制在 500 字以内，只返回核心发现。""",  # 必填：子 Agent 自己的指令
    "tools": [internet_search],          # 可选，默认继承；显式指定后完全替换（不合并）
    "skills": ["/skills/research/"],     # 可选，不继承主 Agent；指定后独立运行 SkillsMiddleware
}

agent = create_deep_agent(
    model="google_genai:gemini-3.1-pro-preview",
    skills=["/skills/main/"],            # 主 Agent 和 general-purpose 子 Agent 继承此处
    subagents=[research_subagent],       # researcher 只获得 /skills/research/，不获得 /skills/main/
)
```

如果没有自定义，则Deep Agents也自带一个general-purpose子Agent。它继承主Agent显式传入的tools、model和skills。
```python
# 不传 subagents 参数，也能用子 Agent
agent = create_deep_agent(
    model=model,
    tools=[internet_search],
    system_prompt="你是一位研究助手。",  # 只配置主 Agent，不会传给默认子 Agent
)

# 主 Agent 可以这样委派：
# task(subagent_type="general-purpose", description="搜索量子计算的最新进展")
```

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/14-framework-multi-subagent.png)

异步子任务
![image](https://datawhalechina.github.io/deepagents-in-action/imgs/15-comparison-sync-vs-async.png)

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/17-sequence-async-protocol.png)

#### 记忆

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/26-comparison-memory-types.png)

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/28-arch-scoped-memory.png)

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/27-flowchart-cross-thread.png)



#### Human-in-the-Loop
Agent在执行特定操作前暂停，等待人类审批、修改、拒绝或直接响应，然后再继续执行。Deep Agents通过interrupt_on参数配置哪些工具需要人工审批。设置后，Deep Agents 会在默认中间件栈中加入 HumanInTheLoopMiddleware；如果运行在工具返回前被中断或取消，同一栈里的 PatchToolCallsMiddleware 会自动修复消息历史。

```python
import os
from langchain_openai import ChatOpenAI
from langchain.tools import tool
from deepagents import create_deep_agent
from langgraph.checkpoint.memory import MemorySaver

model = ChatOpenAI(
    model=os.environ.get("MODEL_NAME", "zai-org/GLM-5.2"),
    api_key=os.environ["SILICONFLOW_API_KEY"],
    base_url="https://api.siliconflow.cn/v1",
)

@tool
def delete_file(path: str) -> str:
    """删除指定文件。"""
    return f"已删除 {path}"

@tool
def read_file(path: str) -> str:
    """读取文件内容。"""
    return f"{path} 的内容..."

@tool
def send_email(to: str, subject: str, body: str) -> str:
    """发送邮件。"""
    return f"邮件已发送至 {to}"

# Checkpointer 是 HITL 的必要条件
checkpointer = MemorySaver()

agent = create_deep_agent(
    model=model,
    tools=[delete_file, read_file, send_email],
    interrupt_on={
        "delete_file": {"allowed_decisions": ["approve", "edit", "reject"]},
        "read_file": False,    # 无需中断
        "send_email": {"allowed_decisions": ["approve", "reject"]},  # 只能审批或拒绝，不能修改
    },
    checkpointer=checkpointer,  # 必须配置！
)
```
执行流程：
1. Agent 正常运行，直到调用敏感工具
2. 执行暂停，返回中断信息
3. 用户检查中断内容，做出决策
4. 用相同的 thread_id 恢复执行

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/17-flowchart-hitl-flow.png)


#### 沙箱

在 Deep Agents 中，沙箱是一种 Backend。普通 Backend（StateBackend、FilesystemBackend、StoreBackend 等）只实现文件读写；沙箱 Backend 还实现 execute()，因此 Agent 能在隔离环境里运行 Shell 命令。传入沙箱 Backend 后，Deep Agents 会在每次模型调用前检查它是否实现了 SandboxBackendProtocol；只有满足该协议，模型才会看到 execute 工具。

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/30-flowchart-code-execution.png)

沙箱运行的是代码；Agent 自身可以在沙箱内，也可以在宿主服务中。两种模式的差别决定了凭证、状态和部署成本的边界。

| 模式 | Agent 在哪里 | 优点 | 代价与适用条件 |
| --- | --- | --- | --- |
| Agent in sandbox | Agent 框架和工具都在沙箱内 | 与本地环境接近；运行时与 Agent 紧密耦合 | 需要构建镜像、提供 HTTP/WebSocket 通信层，API Key 会处于沙箱内；仅在 Provider 已妥善处理通信且必须复现本地运行环境时考虑 |
| Sandbox as tool | LLM 循环、记忆和调度在宿主；执行工具调用远程沙箱 | Agent 逻辑可即时迭代；密钥和 Agent 状态留在沙箱外；可并行多个沙箱；故障不丢 Agent 状态 | 每次工具调用有网络延迟；多数 Deep Agents 应用的首选 |

![image](https://datawhalechina.github.io/deepagents-in-action/imgs/31-framework-sandbox-file-planes.png)


## Agent demo

核心流程（下面以"模型生成脚本、框架写入沙箱并执行"为例；查询列信息这类问题通常直接调用数据库工具，不必落文件）：

0. 构建 Agent：`create_deep_agent()` 把模型、系统提示词、工具和后端装配成一张 LangGraph 图。工具由中间件注入：`FilesystemMiddleware` 提供 `ls`、`read_file`、`write_file`、`edit_file`、`delete`、`glob`、`grep`，仅当 backend 实现 `SandboxBackendProtocol`（或 CompositeBackend 的默认 backend 支持执行）时才额外提供 `execute`；`SubAgentMiddleware` 提供 `task`；`write_todos` 自 0.7.0 起不在默认栈中，需要显式传 `middleware=[TodoListMiddleware()]`。
1. 用户输入问题，例如"表 user 有哪些列？"，作为一条 HumanMessage 进入 `state.messages`。
2. LangGraph 的 model 节点调用 LLM。表面上只向模型输入了用户问题，实际请求里还有系统提示词、工具的 JSON Schema（bind_tools）和历史消息，模型因此知道自己能调哪些工具、参数怎么填。模型输出一条 AIMessage，可能带 0 到多个 `tool_calls`，下一步可能是 `task` 把子任务交给预编译的子 agent、`write_todos` 更新计划（需已装配）、直接调用业务工具，或 `write_file`。
3. 模型没有执行权，它只输出"调用意图"（`tool_calls` 中的工具名和参数），例如 `write_file(path="/workspace/query.py", content="...")`。框架的 tools 节点收到意图后真正执行 `write_file`：写入当前 backend；backend 是沙箱时，内容通过 `upload_files()` 落到沙箱内的对应路径。
4. 工具结果以 ToolMessage 回填到 `messages`，控制权回到 model 节点，再次调用 LLM。模型看到写入结果后决定下一步，通常是 `execute(command="python /workspace/query.py")`。
5. 框架执行 `execute`，在沙箱中运行 Shell 命令，返回 stdout/stderr 和退出码。"执行代码"就是执行 `python xxx.py`、`psql -f xxx.sql` 这类命令；backend 不支持执行时，模型根本看不到 `execute` 工具。
6. 上述 model → tools → model 循环由 LangGraph 驱动，LLM 只在每个 model 节点做决策；模型不再返回 `tool_calls` 时循环结束，异常或达到 `recursion_limit` 也会终止。注意模型可以在一轮里返回多个 `tool_calls`，所以 `write_file` 和 `execute` 未必分两轮，也可能并行发出。
7. 需要人工介入时，在创建 Agent 时配置 `interrupt_on`（"工具名 → 是否中断/允许的决策"），框架会自动装配 `HumanInTheLoopMiddleware`，在命中工具的**执行前**调用 `interrupt()` 暂停，配合 checkpointer 用同一 `thread_id` 恢复。中断粒度是"某个工具调用"，不是轮次；要实现"循环 N 轮仍无结果就介入"，需要自定义 middleware 计数后调用 `interrupt()`（`recursion_limit` 触发的是异常终止，不是人工审批）。


```python
# LangGraph Pregel 引擎的流式执行接口
agent.stream(...)                         ← conversation.py:224
  └─ Pregel superstep 循环
      └─ "model" 节点
          └─ output = model_.invoke(messages)     ← langchain/agents/factory.py:1506  ★唯一的 LLM 调用点
              └─ ChatOpenAI → DeepSeek HTTP        ← langchain_openai/chat_models/base.py:1992
      └─ "tools" 节点（模型返回 tool_calls 时）
          └─ tool.invoke(call_args, config)        ← langgraph/prebuilt/tool_node.py:966
```
### 大模型生成的代码是如何写入到沙箱中的？
模型输出的不只有文本，还有结构化的调用意图（tool_calls）。模型输出的是"意图"（数据），框架执行的是"动作"（副作用）。 模型永远没有执行权，它只能"点名"某个工具，框架决定这个点名是否被受理、参数如何补全、真实动作如何发生。

严格到 token 层：模型只吃 token、只吐 token。"这段输出是文本还是工具调用"的切分，是 API 协议层（tokenizer + JSON schema 解析）做的，模型自己并不知情。

```
┌─────────────────────────────────────────────────────────────┐
│ ① 模型层（概率性，不可控）                                    │
│    输入: messages[]  +  tools schema + temperature 等请求参数  │
│    输出: token 序列 → API 解析为 content(文本) | tool_calls(JSON) │
│    能做: 理解意图、生成 SQL、决定调哪个工具/传什么参            │
│    不能: 碰文件系统、连数据库、执行命令、记住状态、决定何时停      │
└──────────────────────────┬──────────────────────────────────┘
                           │  ← ★ 边界 1：唯一的 LLM 调用点
                           │    langchain/agents/factory.py:1506
                           │    output = model_.invoke(messages)
┌──────────────────────────▼──────────────────────────────────┐
│ ② 框架层（确定性代码，LangGraph + DeepAgents）                │
│    · 工具 schema 生成与注入（bind_tools）                      │
│    · tool_call 分发、参数注入、权限/路径校验                    │
│    · 状态机与路由（model→tools→model 循环）                    │
│    · checkpointer（会话记忆/中断恢复）                         │
│    · HITL 中断与 resume                                        │
│    · 事件流（把节点更新翻译成业务事件）                         │
└──────────────────────────┬──────────────────────────────────┘
                           │  ← ★ 边界 2：副作用发生处
┌──────────────────────────▼──────────────────────────────────┐
│ ③ 执行层（真实世界）                                          │
│    沙箱容器（文件/命令）、MCP 服务、PostgreSQL                  │
└─────────────────────────────────────────────────────────────┘
```
边界1：唯一一次"模型说话"的地方
```python
    def _execute_model_sync(request: ModelRequest[ContextT]) -> ModelResponse:
        """Execute model and return response.

        This is the core model execution logic wrapped by `wrap_model_call` handlers.

        Raises any exceptions that occur during model invocation.
        """
        # Get the bound model (with auto-detection if needed)
        model_, effective_response_format = _get_bound_model(request)
        messages = request.messages
        if request.system_message:
            messages = [request.system_message, *messages]

        output = model_.invoke(messages)
        if name:
            output.name = name

        # Handle model output to get messages and structured_response
        handled_output = _handle_model_output(output, effective_response_format)
        messages_list = handled_output["messages"]
        structured_response = handled_output.get("structured_response")

        return ModelResponse(
            result=messages_list,
            structured_response=structured_response,
        )

```

- 喂给模型的 messages 是框架拼的：request.messages = 用户输入 + 历史 AI 消息 + 历史工具结果 + 框架注入的 system prompt（dbagent/agent/prompts.py）。
- 工具的"说明书"不是文本，是请求体里的 JSON schema：factory.py:1454/1477 → request.model.bind_tools(final_tools) → langchain_openai/chat_models/base.py:2553 convert_to_openai_tool(tool)。模型看到的是 tools=[{type:"function",...}] 字段，不是提示词里的文字描述。
- 模型返回后，output 是 AIMessage，只有两种载荷：content（文本/多模态块）和 tool_calls（{name, args, id} 列表）。

边界 2：模型说了不算，框架来执行
```python
    def _run_one(
        self,
        call: ToolCall,
        input_type: Literal["list", "dict", "tool_calls"],
        tool_runtime: ToolRuntime,
    ) -> ToolMessage | Command | list[Command | ToolMessage]:
```

典型例子：write_file 工具收到模型的 file_path 和 content 后，真正的落盘是：
```python
filesystem.py:2362  res = resolved_backend.write(validated_path, content)
sandbox.py:249      self._sandbox.files.write(rel_path, content, allow_unsafe_paths=True)
runtime/main.py:135 open(target, "wb").fh.write(content)
```

模型只能说"把这段 SQL 写到 /workspace/work/tasks/q1/query.sql"，能不能写、写到哪里、写到磁盘哪个字节，全部由框架决定。


模型每次被调用：输出二选一（由finish_reason区分）：
1. 文本：content 字段
2. 工具调用：tool_calls 字段

形态 A：tool_calls（工作轮，finish_reason="tool_calls"）
HTTP 原始响应（OpenAI 兼容格式，DeepSeek 同）：
```json
{
  "id": "chatcmpl-...",
  "model": "deepseek-flash",
  "choices": [{
    "index": 0,
    "finish_reason": "tool_calls",
    "message": {
      "role": "assistant",
      "content": null,
      "tool_calls": [{
        "id": "call_a1b2",
        "type": "function",
        "function": {
          "name": "write_file",
          "arguments": "{\"file_path\":\"/workspace/work/tasks/q1/query.sql\",\"content\":\"SELECT status, count(*) FROM orders GROUP BY status;\"}"
        }
      }]
    }
  }],
  "usage": {"prompt_tokens": 3210, "completion_tokens": 87, "total_tokens": 3297}
}
```

形态 B：content（最终答复轮，finish_reason="stop"）
```json
{
  "choices": [{
    "finish_reason": "stop",
    "message": {
      "role": "assistant",
      "content": "按 status=4（已完成）口径统计，共 **8000** 笔...\n\n| status | cnt |\n...\n```sql\nSELECT * FROM (...) AS _wrapped LIMIT 1000;\n```\n..."
    }
  }]
}
```

框架去执行工具调用：
```python
    arguments = raw_tool_call["function"]["arguments"]
    ...
    else:
        try:
            function_args = json.loads(arguments, strict=strict)
        except JSONDecodeError as e:
            msg = (
                f"Function {raw_tool_call['function']['name']} arguments:\n\n"
                f"{arguments}\n\nare not valid JSON. "
                f"Received JSONDecodeError {e}"
            )
            raise OutputParserException(msg) from e
    parsed = {
        "name": raw_tool_call["function"]["name"] or "",
        "args": function_args or {},
    }
    if return_id:
        parsed["id"] = raw_tool_call.get("id")
        parsed = create_tool_call(**parsed)
    return parsed
```

示例：
```
DeepSeek HTTP JSON
  {"choices":[{"message":{"content":null,
     "tool_calls":[{"function":{"name":"write_file",
        "arguments":"{\"content\":\"SELECT...\"}"}}]}}], "usage":{...}}
        │
        │ ① _create_chat_result / _convert_dict_to_message   base.py:2122 / 218
        │    parse_tool_call → json.loads(arguments)          openai_tools.py:62
        ▼
  AIMessage(content="", tool_calls=[{name:"write_file", args:{...}, id:"call_a1"}])
        │
        │ ② _handle_model_output（结构化输出，本项目直通）      factory.py:1246
        │ ③ model_to_tools_edge：len(tool_calls)>0 → Send("tools")  factory.py:2018-2032
        │ ④ tool_node：tool.invoke(call_args)               tool_node.py:966
        │
        ├── ⑤a EventMapper._map_ai_message → sql_preview / step / plan   events.py:108
        └── ⑤b ToolMessage.content → json.loads → rows/elapsed/ok        events.py:186
        │
        │ ⑥ model 再次被调用 …（循环）… 直到 tool_calls 为空
        ▼
  AIMessage(content="# 结论…\n|表格|\n```sql…```", tool_calls=[])
        │
        │ ⑤ _text(content, 4000) → Event("result")          events.py:155-159
        │ ⑥ final_text → store/bus → Markdown / SSE
        ▼
  用户看到的最终答复

```

---

**参考资料：**  
- [Agent开发的三个层次](https://datawhalechina.github.io/deepagents-in-action/pdfs/ch01-1.pdf)  
- [Deep Agents 实战](https://datawhalechina.github.io/deepagents-in-action/)
- [AI Agents 系统架构与实现](https://www.bilibili.com/video/BV1RjvaBeEyj/?share_source=copy_web&vd_source=99b0a39d761569961fff788a64be9022)