---
id: K-0013
title: RSI 三判据：cheap score / mistakes caught / repeats daily
type: method
domains: [eval, agent-runtime, engineering]
status: seed
evidence: source-claim
created: 2026-12-19
updated: 2026-12-19
aliases: ["cheap score", "mistakes caught", "repeats daily", "RSI three criteria", "AI 用例三判据", "便宜评分", "错误可抓", "每天重复"]
origin: "YouTube — Sean's AI Stories, You Can Learn Self-Improving AI Agents In 21 Min (2026-12-16)"
first_seen:
  date: 2026-12-19
  kind: source
  ref: "sources/S-2026-12-19-youtube-rsi-self-improving-agents.md"
  note: "Part 3 三判据：cheap score / mistakes caught / repeats every single day"
reencounters: []
sources: ["../../sources/S-2026-12-19-youtube-rsi-self-improving-agents.md"]
related: [K-0007, K-0009, K-0010, K-0012]
---
# RSI 三判据：cheap score / mistakes caught / repeats daily

> 首次出现：2026-12-19 · YouTube / Sean's AI Stories · 再遇：暂无

## 主张

一个用例/工作流适合进入“AI 自改进/持续学习”循环，先过三条：**有便宜的评分方式（cheap score）**、**错误能被抓住（mistakes caught）**、**每天会重复（repeats daily）**；缺一条，就先补 eval/反馈渠道，或别指望它靠使用自动变好。

## 为什么重要

- 没有 cheap score：每次改动无法便宜验证，迭代成本高到不会发生。
- 错误抓不住：模型/人不知道错在哪，学到的是噪声；反馈无法积累。
- 不每天重复：样本和反馈太少，循环转不起来，也不会形成复利。

## 机制/做法

1. Cheap score：有低成本、可重复的评分/测试/检查，能判断每次改动是否更好；测试/编译器、验算、DQ 规则、抽检表、rubric 都行。
2. Mistakes caught：错误清晰、可检测、可归因；有明确的失败信号/日志/反馈渠道。
3. Repeats daily：用例高频复发（每天），有足够尝试次数与分布覆盖。
4. 三条都过 → 可以设计 eval 飞轮/keep-revert gate（K-0012）；缺哪条先修哪条。
5. 打分示例：每条 0/1 或强/弱；不要用“感觉有用”代替。

## 证据

- [S-视频](../../sources/S-2026-12-19-youtube-rsi-self-improving-agents.md)：字幕 12:12–12:45 三判据原话；19:38–19:47 recap 再次确认；Part 3 用 coding/legal/customer service/notes 四类举例（12:55 起）。
- 判断：`reported`；三判据本身是经验框架，未做统计验证；和已有 K-0010（验收标准/生产 eval）与 K-0009（改进可测）一致。

## 边界/反例

- “cheap”是相对运维预算；便宜但错误的评分更危险（K-0001/K-0004）；要验证评分本身。
- “mistakes caught”需要真实错误信号；只靠模型自评常抓不住（K-0003）。
- 每天重复不等于值得做：分布漂移、反馈偏差、成本/隐私可能让“重复”变成负复利。
- 低频高价值任务仍可做 eval，只是不适合靠“每天重复”的 RSI 快循环；三判据是筛选器，不是法律。
- 视频列的四类 verticals 是 2026-12 的观察，不是永久清单。

## 我何时会再用到

- 选下一个 LP/项目：先给候选用例打这三条，判断是否值得建 eval 飞轮。
- 金融/量化：有没有便宜的对账/回测分数？错误能否被数据抓到？是否每天/每周期重复？
- 给 mini_agent / Jarvis / mini_fin 排优先级。

## 相关

- [K-0007 先排除更简单的方案；默认 workflow](K-0007-workflow-first-decision.md)
- [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](K-0009-evaluator-optimizer.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](K-0010-acceptance-eval-shadow.md)
- [K-0012 RSI 只能改四样，eval 是刹车与天花板](K-0012-rsi-eval-ceiling.md)
