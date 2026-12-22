---
id: K-0009
title: Evaluator-optimizer 只在标准明确且改进可测时成立
type: method
domains: [agent-runtime, eval]
status: seed
evidence: source-claim
created: 2026-12-18
updated: 2026-12-20
aliases: ["evaluator-optimizer", "generator-evaluator loop", "生成评估循环", "评估者优化者", "writer-critic"]
origin: "Anthropic — Building effective agents (2024-12-19)"
first_seen:
  date: 2026-12-18
  kind: source
  ref: "sources/S-2026-12-18-building-effective-agents.md"
  note: "evaluator-optimizer 模式；需要明确评估标准和可测改进"
reencounters:
  - date: 2026-12-20
    kind: source
    ref: "sources/S-2026-12-20-youtube-waku-agent-harness.md"
    note: "judge 的边界在真实实现里被划出来：能写确定性测试的维度不交给 judge；judge 只判定性维度并带 rubric，且分数还要过 release gate 才放行（见 K-0018）"
sources: ["../../sources/S-2026-12-18-building-effective-agents.md", "../../sources/S-2026-12-20-youtube-waku-agent-harness.md"]
related: [K-0003, K-0004, K-0010, K-0013, K-0018]
---
# Evaluator-optimizer 只在标准明确且改进可测时成立

> 首次出现：2026-12-18 · Building effective agents · 再遇：1（2026-12-20 · waku-agent 的 judge 轨）

## 主张

生成器-评估器循环不是默认架构：只有当评估标准清楚、评估者能独立判断、且每轮反馈带来可测改进时才值得；否则只是把“不可信判断”从生成器转移到另一个模型，增加成本与延迟。

## 为什么重要

“加个 critic”听起来严谨，但如果 critic 与 generator 共享盲点、没有外部标准，它可能只是另一种随机意见。多轮循环可能收敛不到任何东西，却增加成本和延迟。

## 机制/做法

- 先写 rubric/验收标准；没有标准就别做循环。
- 先跑单次生成作为 baseline；每轮对照 baseline，证明改进。
- 评估者尽量独立（不同模型/提示/视角），能接确定性校验/测试时优先接。
- 设最大轮数与 stop rule；保留最佳结果，不盲目取最后一轮。
- 记录每轮 diff、失败原因、成本/延迟；失败模式写 FC/K 卡。

## 证据

- [S-Building effective agents](../../sources/S-2026-12-18-building-effective-agents.md)：evaluator-optimizer 模式、翻译/搜索示例。
- `reported`；你的 `writer↔critic`（#11）是应用先例，但仍需 eval 证明增益。

## 边界/反例

- 评估标准模糊或评估者共享盲点时，循环收益不可信；见 [K-0004](K-0004-regression-fails-on-old-code.md) 的 regression/mutation 思路。
- 不要用模型“自评通过”替代外部副作用/测试；见 [K-0003](K-0003-false-completion.md)。
- 有时单次生成 + 规则校验/检索比多轮 critic 更便宜、更可靠。

## 我何时会再用到

- 设计 writer-critic / code review / 翻译优化循环。
- 多 agent 方案评审：先问“评估标准和 baseline 是什么”。

## 相关

- [K-0003 “已完成”自述不可信，查副作用](K-0003-false-completion.md)
- [K-0004 回归测试必须在旧代码上失败](K-0004-regression-fails-on-old-code.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](K-0010-acceptance-eval-shadow.md)
- [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](K-0013-rsi-three-criteria.md)
