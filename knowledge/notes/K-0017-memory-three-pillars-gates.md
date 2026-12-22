---
id: K-0017
title: 记忆分三支柱 + 两个门：检索门决定取什么，合并门决定存什么
type: method
domains: [agent-runtime, engineering, verification]
status: seed
evidence: source-claim
created: 2026-12-20
updated: 2026-12-20
aliases: ["procedural memory", "semantic memory", "episodic memory", "三支柱记忆", "retrieval gate", "consolidation gate", "检索门", "合并门", "durable facts", "FTS5 记忆"]
origin: "YouTube — Sean's AI Stories, You Can Learn AI Agent Harness In Real Code In 20 Min (2026-07-14)；仓库 github.com/ShenSeanChen/waku-agent"
first_seen:
  date: 2026-12-20
  kind: source
  ref: "sources/S-2026-12-20-youtube-waku-agent-harness.md"
  note: "procedural=skills / semantic=durable facts(FTS5) / episodic=dated events；检索门决定要不要取、取哪一类，consolidation 把事实合并进 semantic"
reencounters: []
sources: ["../../sources/S-2026-12-20-youtube-waku-agent-harness.md"]
related: [K-0003, K-0012, K-0018]
---
# 记忆分三支柱 + 两个门：检索门决定取什么，合并门决定存什么

> 首次出现：2026-12-20 · Sean's AI Stories / waku-agent 代码走查 · 再遇：暂无

## 主张

长期记忆要按**内容类型**分三份，并把"读"和"写"各装一道门：**procedural（程序性记忆＝怎么做事，落地为 skills）**、**semantic（持久事实＝人/事，带来源与有效期）**、**episodic（带日期的事件）**；**检索门（retrieval gate）**决定这次要不要检索、检索哪一类，**合并门（consolidation）**决定哪些内容值得升级为持久事实。只存不选、只追加不合并，记忆会退化成 dump：越存越贵、噪声越多、错事实越固化。

## 为什么重要

"我以为它记住了"是 agent 最常见的假完成之一：要么该取的事实没取到，要么把一次性事件当永久事实存下来并反复引用。检索门和合并门是把"记忆"从日志变成**可依赖能力**的两处最小结构。

## 机制/做法

- **procedural**：程序性记忆＝"该怎么做事"，落地形态是 skills / `SKILL.md`；由执行过程沉淀（跑通一次流程就固化），不是手写文档。
- **semantic**：持久事实（"Sergey 是谁""他住哪"），每条带 `fact_id / source / valid / TTL`；用 FTS5 之类全文索引检索；人类可读的 `MEMORY.md` 只是视图，数据库才是真相。
- **episodic**：带日期的事件（"2026-07-13 助手把世界杯赛程加进日历，但没全部完成"）——保留失败与半成品，不等于结论。
- **检索门**：每次请求先判断是否值得检索、检索哪一类；白板上是 `Retrieval gate → skip or retrieve` 的分支，而不是"每次全量塞进上下文"。
- **合并门（consolidation）**：把这次 run 里可复用的事实合并进 semantic，而不是无脑追加。
- **写入门就是 keep/revert 的对象**：记忆写入要能被评测与回滚（见 K-0012）；否则错误事实会被长期引用，且没人发现。

## 证据

- [S-视频](../../sources/S-2026-12-20-youtube-waku-agent-harness.md)：画面 `MEMORY.md` 07:39（facts 表 + episodic 条目）、Dashboard Semantic/Episodic 页 09:04、Overview 14:37、`memory.py` 17:36（`_fts_query` 写入语义记忆）、README 自述 "Memory is in the harness. Semantic = durable facts the agent can cite; episodic = dated events; procedural = what to do; and a gate that decides whether to keep."
- 判断：`reported`——代码与 README 在视频里可见，但**仓库未 clone、未运行**；FTS5/TTL/state.db 是作者的具体选择，不是通用要求。

## 边界/反例

- 三支柱是常见做法而非唯一划分；"procedural memory"与"skill"在很多项目里是同一件事，别为命名建层。
- 检索门若只判断"取不取"而不管"取哪类/取多少"，会退化成每次全量检索，成本与噪声同时上升。
- 视频里的实现（SQLite + FTS5 + TTL + consolidation 任务）是作者选择；小项目可能用纯 Markdown 文件就够（Hermes / Claude Code 的 MEMORY.md 路线）。
- 本卡是**参考实现**，不是结论：mini_agent 的现状是"semantic memory 未做"（见分支 A 缺口），要不要照抄这套结构必须先有 eval 依据。

## 我何时会再用到

- 设计 agent 的记忆层：先分类型，再决定读写门的位置。
- 给 mini_agent 补 semantic memory：先定"哪些事实值得存"与"怎么被检索到"。
- 排查"agent 记错了/没记住"：先问检索门有没有命中、合并门是不是把事件当事实。

## 相关

- [K-0003 “已完成”自述不可信，查副作用](K-0003-false-completion.md)
- [K-0012 RSI 只能改四样，eval 是刹车与天花板](K-0012-rsi-eval-ceiling.md)
- [K-0018 双轨评测 + release gate](K-0018-dual-track-eval-release-gate.md)
- [branches/agent-harness.md](../../branches/agent-harness.md)
