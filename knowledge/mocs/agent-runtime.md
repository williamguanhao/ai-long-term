# Agent Runtime MOC

> 目标：理解 agent 运行机制，知道何时保留/删除层。更新：2026-12-20。
> 对应能力：T3 Agent runtime/context；学习路径：[spine/agent-runtime.md](../../spine/agent-runtime.md)。

## 知识

- [K-0007 先排除更简单的方案；默认 workflow](../notes/K-0007-workflow-first-decision.md)
  先排简单方案；workflow 预定义控制流，agent 只在判断密集处；多数真实流程是混合。
- [K-0008 工具接口要 poka-yoke](../notes/K-0008-poka-yoke-tools.md)
  工具是 ACI；示例、边界、格式、schema 防呆；先查接口再怪模型。
- [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](../notes/K-0009-evaluator-optimizer.md)
  没有标准/baseline 的 critic 循环只是转移不可信判断。
- [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](../notes/K-0011-deterministic-runtime-agent-dev-loop.md)
  高风险流程优先确定性执行；agent 加速开发/迭代，但需 eval 门槛。
- [K-0012 RSI 只能改四样，eval 是刹车与天花板](../notes/K-0012-rsi-eval-ceiling.md)
  自改进只改 memory/skills/code/model；eval 不是第五种改法，是 keep/revert 闸门。
- [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](../notes/K-0013-rsi-three-criteria.md)
  有无便宜评分、错误能否被抓、是否每天重复；缺一条先补反馈。
- [K-0014 AI 委派边界：可验证、低风险、定义清晰、无聊的活交出去](../notes/K-0014-delegation-boundary.md)
  委派前提是容易验证；设计/规划/品味/责任留给人；信任阶梯逐步扩展。
- [K-0017 记忆分三支柱 + 两个门](../notes/K-0017-memory-three-pillars-gates.md)
  procedural/semantic/episodic 分开；检索门决定取什么，合并门决定存什么。
- [K-0018 双轨评测 + release gate](../notes/K-0018-dual-track-eval-release-gate.md)
  harness = loop + memory + eval + ops；改动必须过闸门才发布。
- [K-0019 别把产品建在模型会吞掉的层上：做触发/状态/工作项](../notes/K-0019-dont-build-what-model-absorbs.md)
  别做会被模型/Copilot 吞掉的纯摘要；做跨系统比对、异常触发、状态/工作项、权限/审计。
- [K-0002 静默失败比抛错更危险](../notes/K-0002-silent-failure.md)
  工具层要把“空结果/错误/超时”分开，否则 agent 无法诊断。
- [K-0003 “已完成”自述不可信，查副作用](../notes/K-0003-false-completion.md)
  完成状态由外部副作用定义，不由模型文本定义。

## 已建能力（练习场现状）

- Agent loop、graph engine、typed channels、checkpoints、interrupt/resume。
- 多 agent delegation（parent→child）、MCP、skills、memory、trace/replay。
- 这些是理解 runtime 的手段；不是必须长期维护的护城河。

## 待验证问题

- workflow vs agent 的边界在 mini_agent 里如何用 eval 判定？哪些现有层该删？
- 按 K-0014 把自己的任务分成委派/保留，实测时间、复核负荷与学习变化？
- RSI：memory/skills 写入有没有 eval gate、版本化和回滚？四类改动里 mini_agent 覆盖哪几类？
- 工具 schema/描述防呆能否降低错误工具调用率？（K-0008）
- evaluator-optimizer 相对单次生成的增益如何量？（K-0009）
- delegation budget / steering / stall detection：什么信号说明子 agent 卡住或跑偏？
- false completion guard：后端兜底和 eval 如何配合？
- trace → postmortem：如何从事件流自动生成失败摘要？
- async engine E2E：sync CLI + sync MCP bridge 的维护成本是否值得？
- semantic memory：FTS5/LIKE 不够时，触发条件是什么？
- 记忆三支柱 + 检索门/合并门在 mini_agent 里怎么落？哪些事实值得升级为 semantic？（K-0017）
- harness 四件套（loop/memory/eval/ops）对照 mini_agent：缺哪件、先后顺序？（K-0017、K-0018）

## 相关

- [branches/agent-harness.md](../../branches/agent-harness.md)
- [spine/agent-runtime.md](../../spine/agent-runtime.md)
- [knowledge/index.md](../index.md)
