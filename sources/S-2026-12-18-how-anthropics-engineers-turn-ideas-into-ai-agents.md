---
id: S-2026-12-18-how-anthropics-engineers-turn-ideas-into-ai-agents
title: "How Anthropic's engineers turn ideas into AI agents"
url: https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents
author: "Abby Sticha / Anthropic forward deployed engineering team"
published: 2026-12-07
accessed: 2026-12-18
type: blog
domains: [agent-runtime, eval, engineering]
credibility: medium
freshness: durable
status: integrated
extracted_notes: [K-0007, K-0010, K-0011]
---
# How Anthropic's engineers turn ideas into AI agents

## 5 行 TL;DR

- Anthropic FDE 的 5 阶段 13 步 playbook：prioritize → discover/design → build/evaluate/prove → go live → sustain。
- 第一步是先 rule out 更简单的方案：现有产品、常规 ML、优化器、确定性代码、单次 API 调用。
- 多数真实流程是混合方法：确定性步骤用代码，agent 只留给判断密集、多步、需要推理衔接的工作。
- Eval 用生产同分布快照/mock MCP；验收标准先书面锁定；trace 聚类失败后迭代；尽早 shadow mode，SME 并排打分。
- 上线是流程工程：rollout/rollback、owner、runbooks、模型升级过 eval 套件；过程本身也是可复用资产。

## 关键主张

- "A repeatable process is as valuable an output as the agent."（可复用流程本身也是产出）— reported
- Rule out simpler alternatives first：existing products / conventional ML / optimization solvers / deterministic code / a single API call — reported
- 警告：不要 "building an agent for work that turns out to be fully deterministic once someone writes the rules down" — reported
- Agent-shaped 判断：orchestration、judgment、steerability、verifiable output、definability — reported
- 商业就绪：measurable value、volume/frequency、error tolerance、compensating controls、durability — reported
- 五阶段 13 步；发现阶段观察现有流程、抓 baseline、写 Agent Requirement Document — reported
- 验收标准在 build 前与审批者书面写死；"a bar that keeps moving is a common reason a go-live is delayed"；是 gate 不是 ceiling — reported
- Eval：生产同分布快照/mock MCP、"Freeze inputs as the agent sees them"、保留 rationale 不只 label、版本化/lock eval set + held-out — reported
- Hillclimb：全量 eval → 读 trace → 聚类失败 → patch prompt/tool/skill → 重跑；设预算/停止规则 — reported
- Shadow mode 尽早；"Get the agent into production shadow mode as early as possible"；ground truth 也会错 — reported
- Sustaining：phased rollout、rollback、named owner、runbooks；模型升级过 eval 套件；SOP 与指令双向同步 — reported

## 提取的知识

- [K-0007 先排除更简单的方案；默认 workflow](../knowledge/notes/K-0007-workflow-first-decision.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](../knowledge/notes/K-0010-acceptance-eval-shadow.md)
- [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](../knowledge/notes/K-0011-deterministic-runtime-agent-dev-loop.md)（K-0011 是用户观察 + 两篇文章的 synthesis）

## 与主线/分支的关系

- T2 AI 产出验证 / T4 失败分析：生产 eval、shadow、trace 聚类、ground truth 抽查。
- T3 Agent runtime：agent-shaped 判断、平台/工具、rollout。
- 分支 A agent-harness：评估/上线流程；分支 B finance-quant：低容错流程的 workflow-first 判据。

## 可信度与时效

- 第一方 FDE 经验报告，含命名作者/贡献者、客户部署背景；没有定量数据或独立复现 → `medium`。
- 五阶段/13 步与 eval/shadow 流程属方法论，偏 durable；平台与产品示例 versioned。

## 可能的验证/练习

- 选一个现有流程（mini_fin 或 mini_agent），用 FDE 的 agent-shaped/readiness 清单过一遍。
- 把验收标准改写成 3–5 条可观察条目；用历史 case 模拟 shadow mode。
- 先不生成新 LP；当前 primary 不变。

## 处置

- **later / reference**：高价值方法论，已入库为 K-0007/K-0010/K-0011；不改变当前 P0。
- LP（最多 1 个）：无；候选见 `branches/finance-quant.md` 与 `branches/agent-harness.md`。
