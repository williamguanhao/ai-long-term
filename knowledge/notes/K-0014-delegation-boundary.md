---
id: K-0014
title: AI 委派边界：可验证、低风险、定义清晰、无聊的活交出去
type: method
domains: [agent-runtime, verification, engineering]
status: seed
evidence: source-claim
created: 2026-12-20
updated: 2026-12-20
aliases: ["delegation heuristic", "what to delegate", "delegate vs keep", "AI 委派边界", "可验证才委派", "设计规划品味保留"]
origin: "Anthropic Societal Impacts — How AI is transforming work at Anthropic (2025-12-02)"
first_seen:
  date: 2026-12-20
  kind: source
  ref: "sources/S-2026-12-20-anthropic-how-ai-is-transforming-work.md"
  note: "132 问卷 + 53 访谈：委派可验证、低风险、定义清晰、无聊/上下文外任务；保留设计、规划、品味"
reencounters: []
sources: ["../../sources/S-2026-12-20-anthropic-how-ai-is-transforming-work.md"]
related: [K-0007, K-0010, K-0011, K-0015, K-0016]
---
# AI 委派边界：可验证、低风险、定义清晰、无聊的活交出去

> 首次出现：2026-12-20 · Anthropic 内部工作研究 · 再遇：暂无

## 主张

把任务交给 AI 的默认判据是：**容易验证**、低风险、定义清晰、无聊或不在自己上下文里。设计、规划、品味、责任与需要技术判断的部分留给自己；信任随任务难度逐步扩展，边界是移动的。

## 为什么重要

委派错东西比不委派更贵：不可验证的任务交出去，你无法发现错误（K-0004/K-0010）；把设计/判断也交出去，短期变快、长期失去监督能力（K-0015）。“可验证”是委派的前提，不是事后补的 review。

## 机制/做法

- 委派候选：容易验证（测试、编译、数据核对）、低风险、定义清晰、重复/无聊、上下文外。
- 保留：设计、规划、品味、架构取舍、责任归属、需要隐性知识的判断。
- 信任阶梯：从简单/低风险任务开始，像逐渐信任导航 app；边界随经验和工具移动。
- 行为信号：超过一半的受访者只能“完全委派”自己工作的 **0–20%**；**27%** 的 Claude 辅助工作原本不会做；**44%** 是受访者不愿做的任务（自报）。
- 访谈原话：*"the more excited I am to do the task, the more likely I am to not use Claude."*
- 安全工程师提醒：模型可能给出 *"really smart in the dangerous way"* 的方案——像聪明实习生犯的错。

## 证据

- [S-2026-12-20-anthropic-how-ai-is-transforming-work](../../sources/S-2026-12-20-anthropic-how-ai-is-transforming-work.md)：132 名工程师/研究员问卷（2025-08）+ 53 次访谈；授权/委派主题为定性自报。
- 判断：`reported`（第一方内部研究，非同行评审；便利样本/自选 early adopter）；不能当作普适规律。

## 边界/反例

- “可验证”可能只是幻觉：如果 review 只扫一眼，测试没覆盖真实风险，仍不可验证；见 K-0004/K-0010。
- 低风险任务聚合起来可能高风险（批量改动、权限、数据删除）。
- 高“兴奋度”/创造性的任务也可能需要 AI 做草稿；heuristic 描述倾向，不是禁令。
- 边界还受模型能力、组织规范、数据权限影响；不要用 2025-08 的样本推断所有团队。

## 我何时会再用到

- 给自己的任务清单分“可委派/保留”；决定哪些流程可 agent 化（K-0007 的下一步）。
- FDE 客户流程重设计：先验证、先低风险、先无聊活；设计/规划留人。
- 设计个人学习计划：保留一块不委派的动手/判断练习。

## 相关

- [K-0007 先排除更简单的方案；默认 workflow](K-0007-workflow-first-decision.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](K-0010-acceptance-eval-shadow.md)
- [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](K-0011-deterministic-runtime-agent-dev-loop.md)
- [K-0015 用 AI 越多越要防技能萎缩](K-0015-skill-atrophy-oversight.md)
- [K-0016 衡量 AI 采用：自评会高估，用任务级 usage 补](K-0016-measuring-ai-adoption.md)
