---
id: K-0016
title: 衡量 AI 采用：自评会高估，用任务级 usage 补
type: method
domains: [eval, verification, engineering]
status: seed
evidence: source-claim
created: 2026-12-20
updated: 2026-12-20
aliases: ["measuring AI adoption", "self-report bias", "usage data", "AI 采用度量", "自评提效", "任务级指标"]
origin: "Anthropic Societal Impacts — How AI is transforming work at Anthropic (2025-12-02)"
first_seen:
  date: 2026-12-20
  kind: source
  ref: "sources/S-2026-12-20-anthropic-how-ai-is-transforming-work.md"
  note: "132 问卷（自评）+ 200k Claude Code transcripts（任务级 usage）；自评可能高估，usage 是相对分布"
reencounters:
sources: ["../../sources/S-2026-12-20-anthropic-how-ai-is-transforming-work.md"]
related: [K-0004, K-0009, K-0010, K-0014, K-0015]
---
# 衡量 AI 采用：自评会高估，用任务级 usage 补

> 首次出现：2026-12-20 · Anthropic 内部工作研究 · 再遇：

## 主张

衡量 AI 是否真的改变工作，不能只看“我感觉快了”。用三层证据分开看：**体验（问卷/访谈）**、**行为（任务级 usage：任务类型、复杂度、工具调用、人类轮次）**、**结果（周期、缺陷、返工、复核负荷）**；自评会高估，usage 分布也不是绝对产出。

## 为什么重要

报告同时给了自评和 usage，但两者回答不同问题：自评说 28%→59% 的工作用 Claude、自评生产力 +20%→+50%、14% 的人自报 >100% 提升；usage 显示最大连续工具调用 9.8→21.2、人类轮次 6.2→4.1、新功能占比 14.3%→36.9%、设计/规划 1.0%→9.9%。报告自引 METR 证据：有经验的开发者会高估 AI 增益。只看自评会把“感觉”当“结果”。

## 机制/做法

1. **体验层**：问卷/访谈，测感受、意义感、craft、职业预期；标注自报偏差/回忆偏差。
2. **行为层**：抽样 transcript（报告 200,000 条，2025-02 vs 2025-08），分类任务类型、复杂度（1–5）、最大连续工具调用、人类轮次；看相对份额变化。
3. **结果层**：周期时间、缺陷/返工、review 负荷、真实用户 adoption/留存（报告未直接给这些，别把它说成结果证据）。
4. **对照**：记录日期、模型版本、工具/权限配置；自评与 usage 相互校准。
5. **个人版**：自己的 log/ledger 记录任务、耗时、eval 结果、复核发现的错误；别只写“今天很顺”。

## 证据

- [S-2026-12-20-anthropic-how-ai-is-transforming-work](../../sources/S-2026-12-20-anthropic-how-ai-is-transforming-work.md)：132 问卷 + 53 访谈 + 200k transcripts（Feb/Aug 2025）；方法/数字为 `reported`，未独立复验。
- 报告限制：便利/自选样本（Anthropic early adopters）、自报/回忆偏差、相对份额不是绝对产出、2025-08 模型快照；报告引 METR 关于高估增益的证据。

## 边界/反例

- Usage 分类是模型/工具生成的代理，可能误分类；任务份额变化不等于净产出/价值提升。
- 自评仍有价值：意义感、craft、监督负荷只有人能说；不能只信 usage。
- “高估”不是“全是假的”：报告也给了 27% 原本不会做的工作、44% 不愿做的任务等自报正面信号；需要多源交叉。
- 内部数据不可外推到其他组织；模型/工具已变化。

## 我何时会再用到

- 评估自己的学习/提效：用 ledger + 任务级记录，而不是只凭感觉。
- 目标岗位的 adoption 证据设计（语境略）：问卷 + 访谈 + 行为数据 + outcome；别把 demo 热度当 adoption。
- 看到“AI 提效 X 倍”的声明：先问样本、指标、对照、自评还是行为数据。

## 相关

- [K-0004 回归测试必须在旧代码上失败](K-0004-regression-fails-on-old-code.md)
- [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](K-0009-evaluator-optimizer.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](K-0010-acceptance-eval-shadow.md)
- [K-0014 AI 委派边界](K-0014-delegation-boundary.md)
- [K-0015 用 AI 越多越要防技能萎缩](K-0015-skill-atrophy-oversight.md)
