# Week 4 最终复习总结：工具、Hook、Extension 与 MCP

本周在 Week 2 的 Agent Loop 基础上，进一步理解模型提出工具调用以后，Pi 如何查找、检查和执行工具，再把结果交回模型，以及如何利用扩展和 MCP 增加工具与执行控制。

```text
准备工具、注册扩展处理函数、安装 Hook
    ↓
用户输入 → AgentSession → Agent Loop
    ↓
将消息和可用工具信息交给模型
    ↓
模型返回 toolCall（名称、参数、调用 ID）
    ↓
查找工具 → 参数预处理 → schema 校验
    ↓
beforeToolCall → 扩展检查 → 取消检查
    ↓
执行工具（串行或并行）→ partial update → 得到执行结果
    ↓
afterToolCall → 扩展处理结果 → 整理最终结果
    ↓
封装 toolResult 消息 → 写入上下文与会话记录
    ↓
判断整批 terminate，结合排队消息决定继续或结束
```

## 1. 准备工具

Pi 中的工具有三种来源：

- 内置工具：Harness 已经实现的工具，例如 `read`、`bash`、`powershell`、`edit`、`write`、`grep`、`find`、`ls`。
- Extension：通过 `pi.registerTool()` 注册自定义工具。
- MCP：连接外部 Server，获取工具信息，创建并注册对应的 Pi 工具定义。

工具定义描述了工具名称、用途、参数规则，以及真正调用时要执行的 `execute()` 方法。准备好工具之后，模型才能根据当前可用的工具信息提出调用请求。

<details>
<summary>MCP 工具如何准备与注册</summary>

```text
根据连接配置创建 transport
→ client.connect(transport)
→ 登记工具列表变化通知的处理函数
→ 检查 Server 是否支持工具，获取 tools/list
→ 对每个工具调用 createMcpToolDefinition()
→ 保存定义并通过 pi.registerTool(definition) 注册
```

假设 Server 提供 `search_docs`，Pi 注册的定义包含工具名称、参数规范和调用入口。登记完成后，Pi 知道以后怎样通过连接请求 Server 执行搜索。工具实现仍在 Server 上。

如果 Server 发出 `notifications/tools/list_changed`，Pi 会重新获取列表并更新注册情况。例如原来的 `search` 在新列表中消失，Pi 可以利用 `definitions` 中保存的旧定义将它隐藏。它也可能因配置而隐藏。最终哪些工具对模型可见，还受工具 exposure 等配置影响。

</details>

## 2. 配置工具执行前后的 Hook

`AgentSession._installAgentToolHooks()` 将 Agent 的两个 Hook 分别接到 `_beforeToolCall()` 和 `_afterToolCall()`。扩展可以通过 `pi.on()` 登记自己的事件处理函数。

```text
pi.on("tool_call", handler)   → 工具执行前的检查函数
pi.on("tool_result", handler) → 工具执行后的处理函数
```

`pi.on()` 会按事件名保存函数，事件发生时由 `ExtensionRunner` 找到并调用。一次注册还会返回与该次注册对应的取消函数，之后可以移除这次注册。

`beforeToolCall` 是 Agent 层配置的执行前 Hook。工具成功完成查找和参数校验后，就会走到这个检查点。`tool_call` 是扩展注册处理函数时使用的事件名。扩展收到事件后，可以根据工具名称和参数决定要检查哪些工具。

例如，扩展只关心 `bash` 命令，可以在收到 `read` 的调用事件时直接返回，在收到 `bash` 的调用事件时检查命令是否允许执行。

| 接口 | 用途 |
| --- | --- |
| `pi.registerTool()` | 登记可以执行的工具定义 |
| `pi.on()` | 登记某个事件发生时要执行的处理函数 |
| `pi.registerCommand()` | 登记用户可调用的扩展命令（浅看） |

## 3. 模型提出 Tool Call，Pi 准备工具

用户消息经过 AgentSession 进入 Agent Loop。Pi 将当前消息和可用工具信息交给模型，模型决定需要调用哪个工具，并返回 `toolCall`，里面包含工具名称、调用参数和调用 ID。

```text
Agent Loop 收到一批 toolCall
→ 确定串行或并行执行路径
→ prepareToolCall()
    ├─ 按名称查找已定义的工具
    ├─ 按工具定义预处理参数
    ├─ 使用 schema 校验参数
    ├─ 调用 beforeToolCall 检查点
    └─ 检查取消状态
→ 准备成功：得到可供执行的工具和参数
→ 准备失败：整理错误结果，跳过实际执行
```

参数预处理需要同时拿到模型的 `toolCall` 和实际的 `tool` 定义，因为预处理逻辑、参数规范等来自工具定义。

<details>
<summary>beforeToolCall 如何通过扩展决定是否允许执行</summary>

```text
prepareToolCall()
→ beforeToolCall
→ AgentSession._beforeToolCall()
→ hasHandlers("tool_call")
    ├─ 无处理函数：跳过扩展检查
    └─ 有处理函数：ExtensionRunner.emitToolCall()
        → 逐个调用已注册的处理函数
        → 有任意处理函数返回 block: true：阻止执行
        → 全部未阻止：继续准备
```

`tool_call` 处理函数是由扩展注册的。`runner` 管理当前加载的多个扩展，每个扩展可以注册多个处理函数。检查点可以统一接收调用，再由扩展按工具名称进行有针对性的检查。

Hook 加上工具集合，可以作为权限控制的一部分。提示词可以指导模型选择工具，实际执行是否合法则由程序检查。

</details>

## 4. 执行实际工具

`executePreparedToolCall()` 使用准备好的工具和参数，调用工具定义中的 `execute()`。得到执行结果、错误状态和耗时，并处理执行期间的部分更新和取消。

<details>
<summary>串行和并行是怎样实现的</summary>

假设模型按顺序请求 `read`、`bash`。

```text
串行：准备 read → 执行 read → 完成后处理
      → 准备 bash → 执行 bash → 完成后处理

并行：准备 read → 保存 read 待执行函数
      → 准备 bash → 保存 bash 待执行函数
      → 循环结束 → Promise.all() 调用待执行函数
      → 并行执行与各自的后处理
      → 按模型原来的调用顺序整理结果
```

并行路径的准备阶段仍然按顺序进行。把 `async () => { ... }` 放入数组只是保存一个函数，等循环结束实际调用它时，里面的工具执行逻辑才启动。准备失败的工具直接保存结果。

</details>

<details>
<summary>内置 read 工具的实际执行过程</summary>

```text
接收 path、offset、limit、signal 等信息
→ 以执行上下文或默认 cwd 解析路径并检查文件
→ 判断文件是图片还是文本
    ├─ 图片：读取二进制数据 → 处理图片 → 组织文字和图片结果
    └─ 文本：读取文件 → UTF-8 解码 → 按行拆分
        → 根据 offset、limit 选出本次读取的文本
        → truncateHead() 检查工具输出限制
        → 组织结果和必要的继续读取提示
→ 返回 content、details 等结果信息
```

`offset` 使用面向调用方的行号，内部会转换为数组下标。`limit` 是调用方本次要求读取的行数，工具自身还会限制最多返回的行数和字节数。

`truncateHead()` 先处理第一行就超过字节限制的特殊情况，再按行累计允许返回的内容。后续某行放不下时，可以保留之前完整的行并提示下次从哪里读取。如果只是调用参数 `limit` 选择了部分行，则提示还有多少行可读。

`signal` 是可以观察取消状态和事件的对象。`signal?.aborted` 检查是否已经取消，`onAbort()` 在取消事件发生时更新本地 `aborted` 标记并结束等待。正常结束后移除监听器，完成结果返回。

</details>

<details>
<summary>MCP 工具如何从 Pi 调用到 Server，再返回结果</summary>

继续使用 `search_docs` 的例子，完整链路分成六步：

```text
模型请求之前：
1. 获取：Pi 连接 Server，拿到 search_docs 的信息
2. 创建：根据工具信息创建 Pi 工具定义
3. 注册：pi.registerTool(definition)

模型提出工具调用之后：
4. 调用：Pi 找到定义并执行其中的 execute()
5. 转发：通过 client.callTool() 请求 Server 执行搜索
6. 返回：convertMcpResult() 转换结果，交回 Agent Loop
```

第 5、6 步涉及的通信过程：

```text
client.callTool() → requestInternal()
→ 封装 JSON-RPC 请求，生成请求 ID 并登记 pending 等待记录
→ transport.send() → MCP Server 执行工具
→ transport 接收消息并调用已登记的 onMessage 回调
→ client.handleMessage() 判断消息类型
    ├─ 回复：按 ID 找到 pending，移除等待记录，交回结果或错误
    ├─ 通知：交给通知处理函数
    └─ 请求：交给对应请求处理逻辑（浅看）
→ convertMcpResult() → execute() 返回统一工具结果
```

`client` 负责组织请求、关联回复和分发消息。`transport` 负责实际传输消息，例如通过本地 Server 程序的标准输入、输出通信。JSON-RPC 是双方约定的消息格式，其中 `method`、`params` 和 `id` 分别说明请求做什么、需要什么参数和如何关联回复。

假设请求 1、2、3 都在等待，编号 1 的回复先到，Pi 就移除编号 1 的等待记录，后续新的请求使用编号 4。这样即使回复顺序变化，也能通过 ID 找到对应请求。超时和取消也会结束对应等待。

获取工具用 `tools/list`，实际调用用 `tools/call`，两者都通过 client 和 transport 与 Server 通信。

</details>

<details>
<summary>执行过程中如何上报进度</summary>

工具可以通过 `onUpdate(...)` 回调上报 partial update，让上层在工具完成前就能看到中间状态。`updateEvents` 保存这些异步事件任务，`acceptingUpdates` 标记当前是否还接收更新。执行结束后关闭更新入口，并等待此前已提交的更新任务完成，再返回执行结果。

</details>

## 5. 工具执行后的结果处理

```text
executePreparedToolCall() 得到原始执行结果
→ finalizeExecutedToolCall()
→ afterToolCall
→ AgentSession._afterToolCall()
→ 检查是否注册 tool_result 处理函数
    ├─ 有：ExtensionRunner.emitToolResult() 依次调用扩展并汇总修改
    └─ 无：跳过扩展结果处理
→ AgentSession 整理结果并处理图片规范化
→ finalizeExecutedToolCall() 使用 Hook 返回值更新最终结果
```

假设扩展 A 将 `read` 返回的敏感文本替换为 `[已隐藏]`，扩展 B 收到的就是 A 修改后的事件。`emitToolResult()` 通过 `currentEvent` 累积各扩展的修改，通过 `modified` 判断是否需要返回修改后的结果。某个处理函数出错时会报告错误，并继续处理后续函数。

这里有两个层次：ExtensionRunner 汇总多个扩展返回的修改，AgentSession 进一步处理结果后交回 Hook 调用方，由 `finalizeExecutedToolCall()` 确定最终工具结果。

如果普通 `content` 被替换，但没有提供新的 `structuredContent`，就清除旧的结构化内容，避免两者不一致。没有对应字段修改时，可按代码规则保留原值。

## 6. 工具结果写入上下文，判断是否继续运行

```text
finalized（最终执行结果）
→ createToolResultMessage()
→ Pi 内部统一的 toolResult 消息
→ 发出消息事件，并加入本批返回的 messages
→ Agent Loop 加入 currentContext.messages 和 newMessages
→ 判断是否继续请求模型
```

AgentSession 接收消息完成事件 `message_end` 后，将可记录的消息交给 SessionManager 保存（事件桥接与持久化内部浅看）。`currentContext.messages` 是当前运行上下文的消息，`newMessages` 保存此次运行新增的消息。下一次模型请求前，`convertToLlm()` 负责把内部消息转换成模型接口接受的格式。

并行工具的结果按模型原来的调用顺序生成 `toolResult` 消息。例如 `bash` 先完成、`read` 后完成，模型先提出 `read` 时，最终仍先记录 `read` 的结果。

```text
shouldTerminateToolBatch(finalizedCalls)
    ├─ 至少处理了一个调用，且全部 terminate: true
    │   → 整批 true，不因本批工具结果继续请求模型
    └─ 否则整批 false
        → 可以继续请求模型，让模型处理工具结果
```

`isError` 表示工具是否出错，`terminate` 表示工具结果是否要求直接结束本批带来的模型循环。其他排队消息和运行控制仍可能影响后续流程。

## 7. 对 Multi-Agent Coding Agent 的启发

未来可以让 Planner、Worker、Reviewer 使用不同工具集合。下面是本周验收时建立的设计初稿。

| 角色 | 允许工具 | 默认禁止或受限 | 审批点 | 结果格式 |
| --- | --- | --- | --- | --- |
| Planner | 读取、搜索代码 | 写文件、有写入效果的 Shell 命令 | 涉及删除数据、部署等计划 | 任务步骤、涉及文件、验收条件 |
| Worker | 读取、搜索、编辑、任务所需命令 | 超出任务范围的删除、提交、推送、部署 | 不可逆操作或用户要求审批的操作 | 修改内容、文件、执行结果 |
| Reviewer | 读取、查看 diff、运行测试 | 默认禁止编辑源码和任意写入型 Shell 命令 | 需要外部服务、费用或改变环境的测试 | 发现的问题、位置、验证结果 |

每个角色可以配置自己的可用工具集合，并通过执行前 Hook 检查实际调用。执行后 Hook 可以整理结果，方便主 Agent 获取各角色的执行信息。这里是未来项目设计，具体的角色协作和调度尚待学习。

## 本周学习范围

- 已学习：工具准备、参数校验、顺序与并行执行、partial update、工具结果处理、`read` 工具、扩展事件的注册与执行、MCP 工具注册与调用、请求编号与回复匹配。
- 浅看：工具的参数校验辅助函数、扩展加载及包装细节、MCP 连接配置与 transport 内部协议处理、AgentSession 的事件桥接；Skill 的用途是给模型增加工作指令。
- 未深入：`bash` 内部实现、Skill 和 resource-loader 的完整加载链路、MCP HTTP 与认证内部实现、相关测试文件。

日常阅读中的例子、源码位置与细节见本目录各日学习笔记。
