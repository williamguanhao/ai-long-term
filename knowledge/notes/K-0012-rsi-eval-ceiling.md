---
id: K-0012
title: RSI 只能改四样，eval 是刹车与天花板
type: principle
domains: [agent-runtime, eval, verification]
status: seed
evidence: source-claim
created: 2026-12-19
updated: 2026-12-20
aliases: ["recursive self-improvement", "RSI", "ceiling is the eval", "eval is the brake", "keep or revert", "递归自我改进", "eval 天花板"]
origin: "YouTube — Sean's AI Stories, You Can Learn Self-Improving AI Agents In 21 Min (2026-12-16)"
first_seen:
  date: 2026-12-19
  kind: source
  ref: "sources/S-2026-12-19-youtube-rsi-self-improving-agents.md"
  note: "RSI 只改 memory/skills/code/model；eval 不是第五种改法而是刹车/天花板；keep or revert"
reencounters:
  - date: 2026-12-20
    kind: source
    ref: "sources/S-2026-12-20-youtube-waku-agent-harness.md"
    note: "同一概念在真实代码里成形：waku-agent 的 release gate——run→trace→eval→Gate→Release（改 prompt/model config/tool/RAG top-k 需过闸），即 keep/revert 的工程形态；见 K-0018"
sources: ["../../sources/S-2026-12-19-youtube-rsi-self-improving-agents.md", "../../sources/S-2026-12-20-youtube-waku-agent-harness.md"]
related: [K-0004, K-0007, K-0009, K-0010, K-0013, K-0017, K-0018]
---
# RSI 只能改四样，eval 是刹车与天花板

> 首次出现：2026-12-19 · YouTube / Sean's AI Stories · 再遇：1（2026-12-20 · waku-agent 代码走查）

## 主张

Agent 失败后提出自改进，真正能变的东西只有四类：**memory、skills、code、model**。Eval 不是第五种改法，而是这四类的刹车和天花板：先定义“更好”的标准，再决定 keep 或 revert；不合格的改动不能进入长期记忆/技能/代码。

## 为什么重要

没有 gate 的自我改进可能优化噪声、污染长期记忆、写坏代码/删库，或钻弱评估器的空子；没有 eval 就没有“更好”的定义，四类改动都无方向。

## 机制/做法

- 改动面只有四类：memory（知识/记忆）、skills（流程/技能）、code（工具/实现）、model（后训练/RL 环境，前沿实验室为主）。
- 先写人类可接受的验收标准；eval 衡量改动是否让系统更好/更安全。
- 通过 → keep；不通过 → revert；递归改写 + 重测。
- 自改进的 memory/skills 在进入长期存储前过 eval gate；可版本化、可回滚。
- 视频称不少 harness 目前没有这种 eval gate，Claude Code / Waku Agent 有 gate（按 2026-12 视频口径，时间敏感）。

## 证据

- [S-视频](../../sources/S-2026-12-19-youtube-rsi-self-improving-agents.md)：简介 "The eval is not a fifth way to improve. It is the brake on the other four"；字幕 0:56–1:18（Evals 是 ceiling/guardrail）、10:05–11:29（keep or revert；ceiling is the eval）。
- 视频引 SkillsBench：自写 skills 平均降 1.3 分，人写 skills 升 16.2 分（描述给出 arXiv:2602.12670；本卡未独立复验）。
- 判断：`reported`（作者是 AI 教育/实践者，未做独立实验）；需要在自己的 harness 验证。

## 边界/反例

- Eval 天花板本身可能错/被钻空子（弱评估器被 hack）；需独立 held-out、mutation/negative、人工抽查（K-0004/K-0010）。
- 四类划分是 agent harness 的实用框架，不是所有 RSI 研究的完整定义；model 层变化不等于 harness 层。
- Keep/revert 需要版本化/回滚/审计；没有版本记录的“自改进”不可验证。
- “eval 通过”不等于“更安全/更有价值”；还要看分布外、成本、权限、副作用。

## 张力/refinement（2026-12-20 再遇补充）

- 抽象层（12-19 视频）说的是"eval 是天花板"；这一期给出同一件事的**代码形态**：gate 不通过就不发布改动（release gate）。天花板从比喻变成了可执行检查点。
- 但视频**没有展示闸门真的拦下过坏改动**（没有负例/失败案例）。所以"有 gate"只是机制存在，不等于"gate 有效"；在自己项目里必须按 [K-0004](K-0004-regression-fails-on-old-code.md) 补一条"坏改动会被闸门拦住"的证据，否则又是一句无法证伪的自述。

## 我何时会再用到

- 设计/评审 self-improving agent、memory/skills 写入、自动改代码。
- 给 mini_agent 的 memory/skills 加 eval gate。
- 判断一个“会自己变强”的 demo 是否只是自我感觉良好。

## 相关

- [K-0004 回归测试必须在旧代码上失败](K-0004-regression-fails-on-old-code.md)
- [K-0007 先排除更简单的方案；默认 workflow](K-0007-workflow-first-decision.md)
- [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](K-0009-evaluator-optimizer.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](K-0010-acceptance-eval-shadow.md)
- [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](K-0013-rsi-three-criteria.md)
