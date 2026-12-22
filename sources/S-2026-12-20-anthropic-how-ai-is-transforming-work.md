---
id: S-2026-12-20-anthropic-how-ai-is-transforming-work
title: "How AI is transforming work at Anthropic"
url: https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic
author: "Anthropic Societal Impacts team (Saffron Huang, Bryan Seethor, Esin Durmus, Kunal Handa, Miles McCain, Michael Stern, Deep Ganguli)"
published: 2025-12-02
accessed: 2026-12-20
type: doc
domains: [agent-runtime, verification, engineering, meta]
credibility: medium
freshness: versioned
status: integrated
extracted_notes: [K-0014, K-0015, K-0016]
---
# How AI is transforming work at Anthropic

## 5 行 TL;DR

- Anthropic Societal Impacts 的内部研究：132 名工程师/研究员问卷 + 53 次深度访谈（2025-08）+ 20 万条内部 Claude Code transcripts（2025-02 vs 2025-08）。
- 自报：Claude 使用占工作 28%→59%，自评生产力 +20%→+50%；27% 的 Claude 辅助工作原本不会做；44% 是不愿做的任务；超过一半只能完全委派 0–20% 的工作；14% 自报 >100% 增益。
- Usage 变化：任务复杂度 3.2→3.8；每条 transcript 最大连续工具调用 9.8→21.2（+116%）；人类轮次 6.2→4.1（-33%）；新功能实现 14.3%→36.9%；设计/规划 1.0%→9.9%。
- 定性：委派可验证/低风险/定义清晰/无聊的任务，保留设计/规划/品味；技能可能萎缩、监督仍靠技术判断；师徒互动/craft/职业角色出现不确定。
- 限制：内部 early adopter 便利样本、自报/回忆偏差、相对份额≠绝对产出、2025-08 模型快照、非同行评审；报告自引 METR 证据“有经验的开发者会高估 AI 增益”。

## 关键主张

### 方法与范围
- 调查：132 名 Anthropic 工程师与研究员，2025-08；内部 Slack + 定向邀约（68 公开分发 + 64 定向）；53 次深度访谈。
- Usage：200,000 条内部 Claude Code transcripts，2025-02 与 2025-08；隐私保护工具分析；任务分布是相对份额，不是绝对工作量。
- 自述定位：Anthropic 是 early-adopter “实验室”，不代表所有职场；报告明确不具普适性。

### 自报数字（self-reported）
- Claude 使用占工作 28%→59%；自评生产力 +20%→+50%（摘要约 60% / 50% 提升）。
- 27% 的 Claude-assisted work 原本不会做；44% 是不愿自己做的任务。
- 日常使用：55% debugging、42% code understanding、37% implementing new features。
- 超过一半的人只能完全委派 **0–20%** 的工作；14% 自报 >100% 增益（“power users”）。

### Claude Code usage（任务级）
- 平均任务复杂度 3.2→3.8（1–5）。
- 每条 transcript 最大连续工具调用 9.8→21.2（+116%）；平均人类轮次 6.2→4.1（-33%）。
- 任务占比：new feature implementation 14.3%→36.9%；design/planning 1.0%→9.9%；当前 8.6% 是 “papercut fixes”。
- 团队差异：Pre-training 54.6% new-feature；Alignment & Safety 7.5% / Post-training 7.4% front-end；Security 48.9% code understanding；非技术员工 51.5% debugging、12.7% data science。

### 委派与影响（访谈/自报）
- 委派：可验证、低风险、定义清晰、无聊/上下文外；保留设计、规划、品味；信任从简单任务逐步扩展；边界是 moving target。
- *"the more excited I am to do the task, the more likely I am to not use Claude."*
- 技能：更全栈、学得更快 vs “broader but shallower”、*skills atrophying as [I] delegate more*；监督仍依赖技术判断；有人刻意不用 AI 练习。
- 危险错误：安全工程师称模型可能给出 *"really smart in the dangerous way"* 的方案（像聪明实习生的错）。
- 社会/职业：AI 成为“第一站提问”减少同事互动/带教；对 craft/意义感有分歧；角色可能变成 “manager of AI agents”/reviewer，也有人担心 *"put myself out of a job"*。

### 限制（report 自己列出）
- 特权、early-adopter 样本；便利/定向抽样；选择偏差、社会赞许偏差、回忆/近期偏差。
- 生产力自报难测；报告引 METR 证据：有经验的开发者会高估 AI 增益。
- “fully delegate” 各人理解不同；usage 是模型分类的代理；相对任务份额不证明绝对产出更多；2025-08 模型可能已过时。

### 建议/方向
- 讨论团队协作、职业发展、AI 增强工作的最佳实践；用 Anthropic 的 AI fluency 框架；把研究扩到工程师之外；课程/再培训与角色演进；2026 年有后续计划。

## 提取的知识

- [K-0014 AI 委派边界：可验证、低风险、定义清晰、无聊的活交出去](../knowledge/notes/K-0014-delegation-boundary.md)
- [K-0015 用 AI 越多越要防技能萎缩：监督仍靠技术判断](../knowledge/notes/K-0015-skill-atrophy-oversight.md)
- [K-0016 衡量 AI 采用：自评会高估，用任务级 usage 补](../knowledge/notes/K-0016-measuring-ai-adoption.md)

## 与主线/分支的关系

- T1 Eval：K-0016 的多源度量（体验/行为/结果）可迁移到 eval 与 adoption。
- T2 AI 产出验证 / T4 失败分析：K-0015 监督/技能萎缩、K-0014 可验证前提。
- T3 Agent runtime：委派边界、任务结构变化（planning/design 增加、human turns 降低、tool calls 增加）。
- 分支 A agent-harness：个人任务/项目的委派边界审计候选。
- 分支 D （公开镜像略）：客户 discovery/redesign/adoption 的语言与度量；K-0014/15/16 可直接用于 adoption case 设计。
- 分支 B finance-quant：高准确率流程的人力监督/复核负荷需计入。

## 可信度与时效

- `medium`：第一方内部研究，方法/样本/限制透明，有 132 问卷、53 访谈、200k transcripts；但不是同行评审，便利样本、early adopter、自报偏差、相对份额，无独立复验。
- `versioned`：使用数据与模型能力是 2025-08 快照；结论的具体比例会变；定性主题（委派/技能/监督）相对 durable。

## 可能的验证/练习

- 用 K-0014 给自己的任务清单标“可委派/保留”，记录 1–2 周的时间、复核负荷、发现错误。
- 用 K-0016 给自己的学习/项目做一个小 adoption 度量：自评 + 任务记录 + 至少一个结果指标（cycle/缺陷/返工）。
- 在 FDE 候选 case 的 Adoption 部分用问卷+访谈+行为数据三类证据；明确 simulated。
- 不生成新 LP；当前 primary 不变。

## 处置

- **later / reference**：高价值工作研究，已提取 K-0014/K-0015/K-0016；不改变当前 P0。
- LP（最多 1 个）：无；候选 `delegation_boundary_audit` 见 `branches/agent-harness.md` 与 `state.yaml`。
