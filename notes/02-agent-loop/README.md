# 02 单 Agent Loop

状态：已完成主链复习与验收。

本周阅读 `pi-agent-core`，回答：Agent 如何把模型流、工具调用、追问和中断组织成单 Agent 循环？

学习计划见 [00 链路概述与学习计划](../00-overview/PI_HARNESS_PLAN.md)。

主链路：

```text
Agent.prompt()
  → runPromptMessages()
  → runAgentLoop()
  → runLoop()
  → streamAssistantResponse()
  → executeToolCalls()
  → toolResult 写回上下文
  → 下一轮模型请求或 agent_end
```

本目录直接保存每天的学习过程；最终复习总结见 [week-2-agent-loop.md](week-2-agent-loop.md)。
