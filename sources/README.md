# Sources — 来源卡

> 一张来源卡对应一个 blog/paper/repo/talk/book。它不是知识卡；它是出处、摘要、可信度和提取记录。
> 未分诊的原始投料在 `inbox/`；知识卡在 `knowledge/notes/`。

## 文件命名

`S-YYYYMMDD-slug.md`，例如 `S-2026-12-13-building-effective-agents.md`。
日期是**入库日**，不是发布日期；发布日期写在 front-matter。

## Front-matter

```yaml
---
id: S-2026-12-13-example
title: ...
url: ...
author: ...
published: 2026-12-01
accessed: 2026-12-13
type: blog          # blog | paper | repo | video | talk | book | doc
domains: [agent-runtime, eval]
credibility: high   # high | medium | low | unknown
freshness: versioned # durable | versioned | news
status: triaged     # raw | triaged | integrated | parked | discarded
extracted_notes: []
---
```

## 正文结构

```markdown
## 5 行 TL;DR
- ...

## 关键主张
- 主张；证据/原文位置；我的判断（verified/reported/hypothesis）

## 提取的知识
- K-...（没有就写“无；这是 reference/park”）

## 与主线/分支的关系
- T1/T2/T3/T4 或相关 branch ID/name（见 [MAP.md](../MAP.md)）；为什么

## 可信度与时效
- 一手/二手；作者/机构；有无代码/数据；是否依赖特定模型/API 版本

## 可能的验证/练习
- 一个可做的最小实验；没有就写“暂无”

## 处置
- now / next / later / park / reference / discard
- LP（最多 1 个）：
```

## 可信度 rubric

- `high`：一手、作者有可验证记录、有代码/数据/实验、可复现。
- `medium`：有经验的实践者总结、逻辑完整、无独立复现。
- `low`：营销、匿名、无来源、只给结论。
- `unknown`：还没读/抓不到。

## 时效 rubric

- `durable`：原理/方法论，版本影响小。
- `versioned`：依赖模型/API/工具版本，需要标日期。
- `news`：发布/新闻，几周后失效。

## 规则

- 不整篇复制；短引用 + 自己的话。
- 抓不到/付费墙：只记录 URL + 用户摘录，标 `status: raw`，不编造。
- 提取 0–5 张 K 卡；不为了填满而造卡。
- 每个 S 卡必须列出 `extracted_notes`（可为空）和处置。
- 与 K 卡双向链接：S 列 K，K 的 `sources` 回链 S。
- 分诊流程见 [AGENTS.md](../AGENTS.md) §3 和 [knowledge/README.md](../knowledge/README.md) §7。

## 开始

如果 `sources/` 还是空的，第一篇真实 blog 会作为第一个 S 卡；不要先造样例。
