# Knowledge Base — 原子知识卡与主题地图

> 这是“我知道什么”的层。来源在 `sources/`，未分诊在 `inbox/`，学习路径在 `spine/`，应用现场在 `branches/`。
> 运行契约见 [AGENTS.md](../AGENTS.md) §4；本文件是完整规则。

## 1. 层的分工

| 层 | 回答 | 位置 |
|---|---|---|
| inbox | 还没处理 | `inbox/` |
| source card | 从哪来、说了什么 | `sources/S-...md` |
| knowledge note | 可迁移的结论 | `knowledge/notes/K-...md` |
| MOC | 按什么顺序学 | `knowledge/mocs/*.md` |
| index | 全量分类 | `knowledge/index.md` |

项目文档是证据，不复制进 K 卡；K 卡只写换一个项目仍然成立的结论。

## 2. 什么值得成为一张 K 卡

同时满足：

- 可迁移：换一个项目仍有用。
- 解释机制、决策规则、失败模式或度量，不是一次性 API 参数。
- 有证据，或明确标为 hypothesis。
- 能链接到至少一个已有 K/MOC/项目。

不满足的：

- 特定版本的 API 参数、安装步骤 → 来源卡/项目文档。
- 新闻、发布说明 → 来源卡 + 处置。
- 项目流水账 → `log.md`。
- 一次性的调试细节 → failure case。

配额：一个来源 ≤5 张；一次学习 ≤3 张；没有可复用结论就 0 张。先写证据，再写卡。

## 3. 分类法

- `type`：concept | method | failure-mode | principle | metric | tool
- `domains`：eval | agent-runtime | verification | finance | hardware | engineering | meta
- `status`：seed | growing | evergreen | superseded
- `evidence`：reproduced | code-read | project-record | source-claim | hypothesis
- `aliases`：中英文别名，用于去重搜索

状态含义：

- `seed`：刚记录，证据还不完整。
- `growing`：在一个项目里被验证/使用过。
- `evergreen`：多次再遇、证据稳定、可以直接拿来决策。
- `superseded`：被新卡替代；保留历史，写 `superseded_by`。

## 4. Front-matter

```yaml
---
id: K-0001
title: 空集合断言必须显式
type: failure-mode
domains: [eval, verification]
status: seed
evidence: code-read
created: 2026-12-13
updated: 2026-12-13
aliases: ["no_tool false pass"]
origin: "my_mini_multi_agent eval harness"
first_seen:
  date: 2026-12-13
  kind: project
  ref: "my_mini_multi_agent/mini_agent/eval/runner.py:91-96"
  note: "expected_tools=[] 被当成'不检查工具'"
reencounters: []
sources: []
related: [K-0004]
---
```

字段：

- `origin`：观念的外部来源（作者/书/博客/仓库），可以是空。
- `first_seen`：我第一次遇到它的时间、场景、证据；**创建后不改**。
- `reencounters`：之后每次再遇；append-only。
- `sources`：相对链接到 `sources/S-...md`。
- `related`：K ID 列表。

## 5. 首次出现与再遇

### first_seen

- 是“我第一次遇到”，不是作者首次发表；后者写 `origin`。
- `kind`：source | project | conversation | learning-session。
- `ref`：路径:行 / S 卡 / URL / LP ID。
- 创建后不改。发现更早记录时，先查重；必要时重建并在 `log.md` 保留旧记录。

### reencounters

- 每次再遇追加一条，不新建重复卡。
- 同一概念的首次出现被修复/验证：只升级 `evidence`/`status`，不算 reencounter；在另一个场景/项目独立再次出现，才追加 reencounter。
- `kind` 同上；`ref` 写项目路径:行、S 卡或 LP。
- `note` 写“这次以什么形式出现、有什么新意/差异”。
- 含义变化：在正文加“张力/refinement”段，更新 `status`/`evidence`，不改写历史。
- 被替代：`status: superseded` + `superseded_by`，保留旧卡。

### 回填

- 旧知识入库时，能确定日期就用真实日期，并标 `backfilled`。
- 不确定就用记录日，并在 `note` 写明“日期为记录日，非首次阅读日”。

### 例子

- K-0004 首次出现在 `learns-to-quant` 审计（2026-09-05），在 `esp32_backend_v2` 的 mutation checks 再次遇到（2026-12-06）。不新建卡，追加 reencounter。
- K-0001 首次出现在 agent eval（2026-12-13）；完成 LP eval v0.2 后，evidence 从 `code-read` 升级为 `reproduced`。

## 6. 互链

- 每张 K 卡至少 1 个出链（related/source/MOC）和 1 个入链（index/MOC/branch）。
- 每张 S 卡列出提取的 K IDs；每张 K 卡回链 S 卡。
- 每张 K 卡必须出现在 `knowledge/index.md` 和至少 1 个 MOC；禁止 orphan。
- 每个 MOC 是“按学习顺序”的路径，不是标签墙。
- 每个 branch 有“相关知识”和“本项目再遇”表。
- 用标准 Markdown 相对链接，不依赖 Obsidian。

## 7. Blog / 网页 workflow

1. 用户丢链接/文件/长段资料：默认入库，先建 `inbox/` 记录。
2. 抓取/阅读，生成 `sources/S-YYYYMMDD-slug.md`：5 行 TL;DR、关键主张、可信度、时效、可能的验证。
3. 分类：type/domains/priority hint；判断主线/分支/插件/reference/discard。
4. 去重：读 `index.md`，grep 标题/别名。
5. 提取 0–5 张 K 卡；新卡 `first_seen.kind=source`；已有卡追加 `reencounters`（kind=source）。
6. 更新 index/MOC/branch 的相关知识/再遇表。
7. 处置：now/next/later/park/reference/discard；一个来源最多 1 个 LP。
8. `log.md` 记一笔；inbox 标 `triaged` 并归档。

抓不到/付费墙：只记录 URL + 用户摘录，标 `status: raw`，不编造。不整篇复制。

## 8. 学习所得 workflow

1. LP 结束，先写证据（测试/数字/trace/文件）。
2. 提取 0–3 张 K 卡；新卡 `first_seen.kind=learning-session`，ref=LP + 证据。
3. 概念在项目里再次出现：追加 reencounter，写项目路径和差异。
4. 更新 index/MOC/branch 再遇表。
5. `log.md` 记录 LP + 知识变更；`state.yaml` 更新 notes 计数。
6. 知识提取最多 15 分钟；没有可复用结论就 0 张。

## 9. 文件命名与 ID

- K ID：`K-0001` 顺序递增，不复用。
- 分配新 ID 前先查 `index.md` 的“预留 ID”；跳过预留号。
- 外部入口不分配 K ID；用 `D-<entry>-<YYYYMMDD>-<slug>` 草稿，维护者入库时再分配。
- 预留只用于已在 `NEXT.md`/`MAP.md` 中承诺的卡；LP 完成或取消后释放预留行。
- 文件名：`K-0001-slug.md`；slug 稳定，不随意改名。
- S ID：`S-YYYYMMDD-slug`；文件名同。
- MOC：`knowledge/mocs/<domain>.md`。
- index 与 MOC 的链接用相对路径。

## 10. 质量检查（每次新增/更新）

- [ ] 一张卡一个主张。
- [ ] 有证据或标 hypothesis；有边界/反例。
- [ ] `first_seen` 未被改写；再遇是追加。
- [ ] 出现在 index 和 ≥1 MOC。
- [ ] 出链/入链存在；S↔K 双向。
- [ ] 没有重复卡（标题/别名已查）。
- [ ] `first_seen.date ≤ reencounter.date`。
- [ ] 状态/evidence 诚实（code-read 不写成 reproduced）。

## 11. 常见问题

- **重复**：合并到已有卡；新来源追加 `sources`/`reencounters`；在旧卡正文补差异。例：计划中的「评估先证明能抓到坏案例」是 K-0004 的 scope 变体，不建新卡。
- **冲突**：加“张力/refinement”段；降级/标 hypothesis；不静默覆盖。
- **抓不到**：raw，不建 K 卡。
- **太多**：一个来源 >5 张，说明它更像一本书/课程；建学习路径或拆成多个来源，不要倾倒。
- **太长**：按主张拆卡；一张卡只回答一个问题。
