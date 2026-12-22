---
id: K-0019
title: 别把产品建在模型会吞掉的层上：做触发/状态/工作项
type: principle
domains: [agent-runtime, engineering, meta]
status: seed
evidence: hypothesis
created: 2026-12-20
updated: 2026-12-20
aliases: ["don't build what the model will absorb", "workflow layer", "别做摘要产品", "做状态层", "thrive not crushed"]
origin: "（工作相关，公开镜像略）"
first_seen:
  date: 2026-12-20
  kind: conversation
  ref: "(excluded in public mirror)"
  note: "（工作相关内容，公开镜像略）"
reencounters: []
sources: []
related: [K-0007, K-0011, K-0014, K-0016]
---
# 别把产品建在模型会吞掉的层上：做触发/状态/工作项


## 主张

不要把产品建在“模型/Copilot 下一版就能顺手做掉”的纯生成/摘要层。把价值放在模型变强后仍然需要的层：**跨系统比对、异常/优先级触发、状态/工作项、权限/审计、闭环和人的判断**。

## 为什么重要

用户观察到：在大银行，email analysis 被多次 demo 成 email summary，但独立摘要产品会被模型/Copilot 吞掉——“sort of in the way of AI development”。摘要是一次性输出；雷达/状态/闭环是流程资产，模型越强越值钱。

## 机制/做法

- 问：“模型下一版变强，这个功能还剩下什么？”
- 从 content generation 转向 signal → decision → state：只把 suspicious/needs-attention 的邮件 pop 出来（例子在公开镜像略），不让人读全部。
- 跨系统做对账：把 Teams 工作按人汇总 → 与 email 比对 → 未解决就 emit work items/states（information hub）。
- 接现实系统与权限：Outlook/OneDrive/Teams 等；输出可执行状态，而不是又一段文字。
- 度量：误报/漏报、处理时长、adoption、问题关闭率；不要只测“摘要好不好”。

## 证据

- 判断：`hypothesis`（用户实践判断；adoption 为自述，尚无 artifact/usage 导出；不是已验证结论）。
- 相关工作研究：K-0014（委派边界）、K-0016（采用度量）。

## 边界/反例

- 摘要不是没用：可作为 UI、嵌入流程、降低阅读成本；问题在于“只做摘要”是否会被模型直接替代。
- “Copilot 会替代”是预测，不是事实；护城河也可能是数据访问、合规、集成、分发、信任，而不是反对摘要本身。
- 跨系统 agent 的权限/隐私/审计风险更高；银行场景必须 need-to-know、最小权限、可审计。
- 没有 adoption/准确率数据前，不要把它写成“已成功/已提升 X%”。

## 我何时会再用到

- 设计银行/企业内部 AI 工具、FDE 选 build/route。
- 判断一个 demo 是否只是模型 wrapper，还是一层会长久的流程/状态。
- 个人项目选题：模型越强，哪些功能会贬值？

## 相关

- [K-0007 先排除更简单的方案；默认 workflow](K-0007-workflow-first-decision.md)
- [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](K-0011-deterministic-runtime-agent-dev-loop.md)
- [K-0014 AI 委派边界](K-0014-delegation-boundary.md)
- [K-0016 衡量 AI 采用：自评会高估，用任务级 usage 补](K-0016-measuring-ai-adoption.md)
