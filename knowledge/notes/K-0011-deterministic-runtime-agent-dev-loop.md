---
id: K-0011
title: 高风险场景：agent 放在开发/迭代环，生产执行保持确定性
type: principle
domains: [finance, agent-runtime, verification]
status: seed
evidence: hypothesis
created: 2026-12-18
updated: 2026-12-20
aliases: ["agent in dev loop", "deterministic runtime", "高风险 workflow", "开发用 agent 执行用 workflow", "banking finance accuracy"]
origin: "用户实践观察 + 两篇 Anthropic 文章（workflow-first / FDE）"
first_seen:
  date: 2026-12-18
  kind: conversation
  ref: "user message 2026-12-18 (chat)"
  note: "用户基于 banking/finance 实践提出：workflow 更合适，用 agent 来开发与快速迭代；与两篇文章一致，但未在项目内量化"
reencounters:
  - date: 2026-12-20
    kind: project
    ref: "Client-Scenario-Studio (public repo)/README.md"
    note: "原则落成一个可运行原型（synthetic data）：确定性 engine 拥有全部数字，LLM 只写 narrative 且必须过 numeric allow-list validator，four-eyes 审批 + audit；41 cases / 26 mutants。仍是 hypothesis：没有生产使用、没有 adoption 数据、真实模型 pass rate 未测"
sources: ["../../sources/S-2026-12-18-how-anthropics-engineers-turn-ideas-into-ai-agents.md", "../../sources/S-2026-12-18-building-effective-agents.md"]
related: [K-0007, K-0005, K-0004, K-0010]
---
# 高风险场景：agent 放在开发/迭代环，生产执行保持确定性

> 首次出现：2026-12-18 · 用户实践观察 + 两篇 Anthropic 文章 · 再遇：；

## 主张

在低容错、要审计的场景（banking/finance/risk），生产执行路径优先用确定性 workflow（固定控制流 + 受验证的 LLM 子步骤 + 校验/审批/审计）；把 agent 放在开发/迭代环（写/改代码、生成测试、分析失败、提出规则更新），并用 eval 门槛与人审把关。

## 为什么重要

- 确定性执行提供可复现、可审计、可回滚、可预测的失败模式；模型自控流程会把差异和复合错误带进关键路径。
- Agent 擅长加速开发与适应变化：改规则、补测试、从失败 trace 中提改动建议；这正好补 workflow“改起来慢”的短板。
- 但“生产确定性 + 开发用 agent”只是分工假设，需要在自己的项目里量化验证，不是无条件真理。

## 机制/做法

1. 生产路径：规则/数据/计算/权限/审批全部确定性；LLM 只出现在边界清晰的子步骤（分类、抽取、草稿），输出必须过 schema/校验/人工确认。
2. 开发/迭代环：agent 提改动/补测试/分析 trace → 自动跑 eval/回归 → 人审 → 发布新的确定性 workflow 版本。
3. 变更管理：验收标准、版本化规则/测试、rollback、owner；模型升级也过 eval 套件。
4. 度量：迭代时间、缺陷率、人工审核量、回滚次数，对照手工 baseline 再决定分工。

## 证据

- 用户 2026-12-18 的实践判断（field note，未量化） → 本卡 `evidence: hypothesis`。
- 两篇文章支持“先排除更简单方案/默认 workflow”（K-0007）与验收/shadow 流程（K-0010）；但不直接等于“生产绝不用 agent”。
- 2026-12-20 [Client Scenario Studio 原型](../../Client-Scenario-Studio (public repo)/case-one-pager.md)：机制的“生产路径”一条被具体实现（engine 拥有数字 / validator / four-eyes / audit），并用 mutant 验证每个 guard 真的在工作；开发环大量用 AI 写代码，靠独立 oracle + mutants 把关。仍是合成数据原型，不是生产证据。
- 待验证：在一个 mini_fin / learns-to-quant 流程上做 workflow-first 分层，记录迭代时间与缺陷率。

## 边界/反例

- **确定性 ≠ 正确**：确定性代码也会静默算错数字；见 [K-0005](K-0005-lookahead-in-sample.md)、[FC-0004/FC-0005](../../eval/failure-cases.md)。仍需 point-in-time、独立实现对照、回归测试、对账。
- Agent 在开发环也会引入 bug；“快迭代”必须有 eval/人审/回滚，不是自动合入。
- 不是一律禁止生产 agent：开放式研究、叙事调查、异常分诊可在有 guardrail/只读工具/人工审批下使用。
- 不同流程可混合：确定性主链 + 判断密集子步骤的 agent；边界要用 eval 验证。
- 如果任务规则本身变化极快、写规则成本高于试错，agent runtime 可能更合适；需要实测总成本（含错误/复核/重试）。

## 我何时会再用到

- 金融/银行/风控/合规流程设计；决定“该不该上 agent”。
- 评估“agent 用于开发提效”的 ROI。
- 任何高准确率、强审计行业的自动化方案评审。

## 相关

- [K-0007 先排除更简单的方案](K-0007-workflow-first-decision.md)
- [K-0005 前视/样本内验证是假验证](K-0005-lookahead-in-sample.md)
- [K-0004 回归测试必须在旧代码上失败](K-0004-regression-fails-on-old-code.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](K-0010-acceptance-eval-shadow.md)
