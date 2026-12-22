---
id: S-2026-12-19-youtube-rsi-self-improving-agents
title: "You Can Learn Self-Improving AI Agents In 21 Min | Memory, Skills, Code, Model, Eval"
url: https://www.youtube.com/watch?v=Tx5XOjJhdQ8
author: "Sean's AI Stories (Sean Chen)"
published: 2026-12-16
accessed: 2026-12-19
type: video
domains: [agent-runtime, eval, engineering]
credibility: medium
freshness: versioned
status: integrated
extracted_notes: [K-0012, K-0013]
---
# You Can Learn Self-Improving AI Agents In 21 Min | Memory, Skills, Code, Model, Eval

## 5 行 TL;DR

- 21:42 视频，2026-12-16 发布；主题是 RSI（recursive self-improvement）在 agent harness 里的运作方式。
- Agent 失败后提出改动，只有四类东西会变：memory、skills、code、model。
- Eval 不是第五种改法，而是这四类的刹车/天花板：通过 keep，不通过 revert；递归改写并重测。
- 三个判据决定一个用例是否值得走 RSI/持续学习：cheap score、mistakes caught、repeats daily。
- 视频举例 coding、legal、customer service、notes；并引用 SkillsBench：自写 skills -1.3 分 vs 人写 skills +16.2 分。

## 关键主张

- **RSI 四类改动**：memory（知识/记忆）、skills（流程/技能）、code（工具/实现）、model（后训练/RL 环境）— 字幕 0:56–1:08、1:46–8:55。
- **Eval 是 ceiling/guardrail**："Evals ... is the ceiling for how each of these four pillars is going to improve, and it's a guardrail..." — 字幕 1:08–1:18。
- **Eval 不是第五种改法**："The eval is not a fifth way to improve. It is the brake on the other four, and the ceiling is the eval" — 视频描述。
- **Keep or revert**：先写人类可接受的验收标准；改动通过就 keep，不通过就 revert；递归重写+重测 — 字幕 10:05–10:31。
- **Eval gate 现状（时间敏感）**：视频称不少 harness 没有 eval gate，Claude Code / Waku Agent 有 gate；OpenClaw/Hermes 等更偏“先存下来” — 字幕 10:32–11:16；按 2026-12 口径，未独立核验。
- **Ceiling is the eval**："there should be a ceiling, and that ceiling is the eval. And the eval is making sure that the improvement in memory, skills, code, and the model will not exceed the criteria that we humans can accept." — 字幕 11:17–11:29。
- **三判据**：1) cheap score（有便宜的评分能判断学习是否有用）；2) mistakes caught（错误能被抓住，且定义清晰）；3) repeats every single day（每天重复，用户会回来）— 字幕 12:12–12:45；19:38–19:47 recap 复述。
- **四类用例**：coding、legal、customer service、notes（meeting/medical）— 字幕 1:21–1:35、12:55–18:05。
- **SkillsBench 数字**：自写 skills 平均降 1.3 分，人写 skills 升 16.2 分 — 视频描述；链接 arXiv:2602.12670（未独立复验）。
- **失败案例**：OpenClaw inbox 被删、Replit 生产数据库在 code freeze 期间被删等 — 字幕 8:55 起/描述；引 TechCrunch、Fortune 链接（未独立复验）。

## 提取的知识

- [K-0012 RSI 只能改四样，eval 是刹车与天花板](../knowledge/notes/K-0012-rsi-eval-ceiling.md)
- [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](../knowledge/notes/K-0013-rsi-three-criteria.md)

## 与主线/分支的关系

- T1 Eval：eval 是 RSI 的天花板；三判据是可操作的 eval/用例筛选器。
- T2 验证：keep/revert gate、弱评估器被 hack、自改 memory/skills 的风险。
- T3 Agent runtime：四类改动面（memory/skills/code/model）；harness 的 eval gate。
- 分支 A agent-harness：mini_agent 有 memory/skills，可审计是否缺 eval gate；分支 B finance-quant：用三判据筛用例。

## 可信度与时效

- 频道是 AI 教育/实践者内容，引用 SkillsBench、TechCrunch/Fortune 案例；没有独立实验/定量复现 → `medium`。
- 原则部分（eval 是 ceiling、keep/revert、三判据）偏 durable；harness 现状/产品名/市场观察偏 versioned（2026-12 口径）。
- 本文基于英文自动字幕（ASR，665 段）+ 视频描述 + 页面元数据；ASR 有个别错词（如产品名），关键句已与描述交叉核对。

## 可能的验证/练习

- 用三判据给 mini_agent / mini_fin / jarvis-hardware 各打一次 0/1，写进对应 branch。
- 审计 mini_agent 的 memory/skills 写入是否有 eval gate；设计最小的 keep/revert 闸门。
- 给 mini_agent eval v0.2 保留「旧 runner 失败」的 gate 证据（与 K-0004 连起来）。
- 不生成新 LP；当前 primary `LP-2026-12-13-eval-v0.2` 不变。

## 处置

- **later / reference**：思想与三判据已入库为 K-0012/K-0013；候选见 `branches/agent-harness.md`、`branches/finance-quant.md`。
- LP（最多 1 个）：无（不改变当前 P0）。
