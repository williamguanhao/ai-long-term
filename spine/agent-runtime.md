# Spine — Agent Runtime / Context

> 能力 T3。知识地图：[knowledge/mocs/agent-runtime.md](../knowledge/mocs/agent-runtime.md)。练习场：[branches/agent-harness.md](../branches/agent-harness.md)。
> 更新：2026-12-20。

## 一句话

理解 agent 的运行机制（loop/graph/tools/context/memory/delegation/trace），并知道什么时候该保留、修改或删掉某一层。

## 为什么是主心骨

文章的目标 B：通过构建自己的 harness 理解 runtime，而不是做一个通用 agent 和 Codex/Claude 竞争。模型会吸收工程复杂度，但“任务分配、状态、工具、上下文、验证”这些问题不会消失。

## 已建能力（我的练习场）

- Agent loop / graph engine / typed channels / checkpoints / interrupt+resume。
- Multi-agent delegation（parent→child，fresh child agent）。
- MCP over stdio、skills、SQLite memory、FTS5 retrieval、trace/replay。
- 事件词汇：`node_*`、`model_*`、`tool_*`、`run_*`。

## 学习重点（从“会建”转向“会判断”）

1. 哪些层是理解工具，哪些是产品必需？
2. delegation 的 budget/steering/stall detection 如何测量？
3. context/memory 的收益如何 eval，而不是凭感觉加？
4. trace 如何变成 postmortem 和回归 case？
5. 模型升级后，哪一层可以删？

## 原则

- State is the API between nodes；事件是调试的共同语言。
- 能塞进现有 seam 的功能，不新增引擎原语。
- 每个新层都要有 eval 或明确的使用场景；否则进插件架。
- 角色是 closure/配置，不是新类；多 agent 不是默认答案。
- 删除是合法进步；不要为了证明框架有用而保留复杂度。

## 待验证问题

- delegation budget/steering/stall detection 的最小实现与 eval。
- false completion guard 放在 runtime 还是应用层？
- async E2E 的收益是否值得维护成本？
- semantic memory 的触发条件是什么？
- trace replay 能否自动生成失败摘要/回归 case？
- RSI：memory/skills 的写入有没有 eval gate、版本化和回滚？四类改动（memory/skills/code/model）覆盖哪几类？
- 我的哪些任务可委派（可验证/低风险/定义清晰/无聊），哪些留（设计/规划/品味）？（K-0014）
- 哪些功能会被模型/Copilot 吞掉？该做触发/状态/工作项层而不是纯摘要？（K-0019）

## 资源

- graph/graph_explain.md（公开镜像略）
- LEARNING_PATH.md（公开镜像略）
- notebooks/IMPROVEMENTS.md（公开镜像略）
- docs/ROADMAP.md（公开镜像略）
