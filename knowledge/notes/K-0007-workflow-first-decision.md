---
id: K-0007
title: 先排除更简单的方案；默认 workflow，agent 只用于判断密集处
type: principle
domains: [agent-runtime, eval, engineering]
status: seed
evidence: source-claim
created: 2026-12-18
updated: 2026-12-18
aliases: ["workflow first", "rule out simpler solutions", "agent-shaped work", "workflow vs agent", "先排除简单方案", "默认 workflow"]
origin: "Anthropic — How Anthropic's engineers turn ideas into AI agents (2026-12-07); Building effective agents (2024-12-19)"
first_seen:
  date: 2026-12-18
  kind: source
  ref: "sources/S-2026-12-18-how-anthropics-engineers-turn-ideas-into-ai-agents.md"
  note: "FDE 先排除更简单方案；agent-shaped 判断；多数流程是混合方法"
reencounters:
sources: ["../../sources/S-2026-12-18-how-anthropics-engineers-turn-ideas-into-ai-agents.md", "../../sources/S-2026-12-18-building-effective-agents.md"]
related: [K-0008, K-0009, K-0010, K-0011, K-0012, K-0013]
---
# 先排除更简单的方案；默认 workflow，agent 只用于判断密集处

> 首次出现：2026-12-18 · 两篇 Anthropic 文章 · 再遇：

## 主张

按复杂度阶梯选方案：现有产品 → 常规代码/ML/优化器 → 单次 LLM 调用 → 确定性 workflow（固定控制流 + LLM 步骤）→ agent（模型自控流程）。能用低一层满足验收标准，就不上高一层。

## 为什么重要

Agent 带来延迟、成本、复合错误、审计/权限难度；很多看起来需要 agent 的工作，把规则写下来后其实是确定性的。文章直接警告：不要为“写完规则其实是确定性”的工作造 agent。

## 机制/判断

- FDE：先排除现有产品、常规 ML、优化器、确定性代码、单次 API 调用。
- 判断是否 agent-shaped：orchestration、judgment、steerability、verifiable output、definability。
- 商业就绪：measurable value、volume/frequency、error tolerance、compensating controls、durability。
- 真实流程多数是混合方法：确定性步骤用代码，agent 只放在判断密集、多步、需要推理衔接的地方。
- 复杂度只在 demonstrably improves outcomes 时增加。

## 证据

- FDE 文章（2026-12-07）：先 rule out 更简单方案；警告为“写完规则后完全确定性”的工作造 agent。
- Building effective agents（2024-12-19）：workflow = 预定义代码路径；agent = 模型动态决定流程与工具；从最简方案开始。
- 来源卡：[S-FDE](../../sources/S-2026-12-18-how-anthropics-engineers-turn-ideas-into-ai-agents.md)、[S-Building](../../sources/S-2026-12-18-building-effective-agents.md)。
- 判断：`reported`（第一方经验总结，无独立量化数据）；待用项目 eval 验证。

## 边界/反例

- “先排除”不等于“永远不用 agent”：开放式、步骤无法枚举、需要模型动态判断的问题才用。
- Workflow 也可以包含 LLM 调用；关键是谁控制控制流（代码 vs 模型）。
- 复杂度不是目标；“更 agent”不是更先进。
- 需在具体组织内用验收标准/eval 验证是否真的更好，不要把它变成口号。

## 我何时会再用到

- 方案评审、架构选型、金融/银行流程设计、语音助手 pipeline 设计。
- 想“上多 agent/多步自主循环”之前，先画复杂度阶梯。

## 相关

- [K-0008 工具接口要 poka-yoke](K-0008-poka-yoke-tools.md)
- [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](K-0009-evaluator-optimizer.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](K-0010-acceptance-eval-shadow.md)
- [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](K-0011-deterministic-runtime-agent-dev-loop.md)
- [K-0012 RSI 只能改四样，eval 是刹车与天花板](K-0012-rsi-eval-ceiling.md)
- [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](K-0013-rsi-three-criteria.md)
