# AGENTS.md — AI 维护契约

> 适用：任何在 `AI_longterm` 中工作的 AI 会话。这个文件是运行契约；具体规则在 `knowledge/README.md`、`MAP.md`、`NEXT.md`、`eval/README.md`。
> 语言：中文叙述 + 英文术语；文件名用英文。

## 0. 这个仓库是什么

它不是作品集，也不是项目代码仓库。它是一个长期学习系统：

- 能力主线：Eval / AI 产出验证 / Agent runtime / 失败分析。
- 知识主线：来源 → 原子知识卡 → MOC/索引；记录首次出现与项目再遇。
- 状态：任何会话都能从 `NEXT.md`、`state.yaml`、`log.md` 知道进度。
- 人的约束：一次只推进一个 45–90 分钟的学习点；其余全部进队列或插件架。

## 1. 每次会话开始（必须）

按顺序读，不要跳：

1. `README.md` — 系统怎么用。
2. `MAP.md` — 主心骨、分支、优先级。
3. `NEXT.md` — 唯一学习点。
4. `state.yaml` — 机器状态。
5. `log.md` 最后 10 条 — 最近发生了什么。
6. `knowledge/index.md` — 已有知识；接任务时再读相关 MOC/知识卡。
7. `inbox/` 中 `status: raw` 的文件 — 待分诊资料。

然后用 1–3 句话向用户确认：当前主线、下一个学习点、是否有待分诊资料。不要一次倾倒全部状态；先给 next action。

`state.yaml` 是缓存，不是真相。当它的说法与代码/文档/测试冲突时，以证据路径为准，更新 state 并在 log 记录。活跃 track 的 `last_verified` 超过 14 天，先重新核对它的 README/状态，再给建议。

## 2. 每次实质会话结束（必须）

发生了学习、调试、评测、资料分诊或决策，才更新；纯闲聊不更新。

- `log.md` 追加一条：日期、track、做了什么、证据、学到什么、下一步。append-only，不改历史。
- `state.yaml` 更新：`last_verified`、stage、next_candidates、计数。
- 跑了 eval → 在 `eval/ledger.md` 追加一行（日期/项目/eval 集/模型配置/通过率/延迟/结论）。
- 发现 AI 产出缺陷 → 在 `eval/failure-cases.md` 新建或更新 FC；修复必须带“在旧代码上会失败”的回归测试。
- 学到可复用知识 → 按 §4 新建/更新 0–3 张 K 卡。
- 提议下一个 LP；只有用户确认后才改 `NEXT.md` 的 primary，除非用户说“你定”。

## 2.5 多入口（ChatGPT / Hermes / 其他）

- 只有本仓库是 canonical；ChatGPT 的 memory、Hermes 的本地记忆都不是。
- 外部入口：读 `BRIEF.md`，写 `templates/capture.md`；capture 落 `inbox/YYYY-MM-DD-<entrypoint>-slug.md`，不直接改 canonical。
- 正式 K/S ID 只由维护者分配；外部入口用 `D-<entry>-<YYYYMMDD>-<slug>`。
- Hermes：clone 仓库；写 `inbox/` 或 `hermes/*` branch；不改 `knowledge/`、`NEXT.md`、`state.yaml`、index/MOC。
- 同步细节见 `SYNC.md`。

## 3. 信息源分诊（blog / 网页 / 文件）

用户丢链接、文件或长段资料，默认视为“要入库”。只是聊天中随口提到，先问一句。

1. 在 `inbox/` 建记录（模板 `templates/inbox-item.md`）；若用户直接粘贴正文，保存摘录，不保存整页 HTML。
2. 抓取/阅读后，在 `sources/` 建来源卡（模板 `templates/source-card.md`）：URL、作者/日期、5 行 TL;DR、关键主张、可信度、时效、可能的验证。
3. 分类：`type`、`domains`、`priority_hint`；判断是主线补给、分支、插件，还是 reference/discard。
4. 去重：先读 `knowledge/index.md`，再 grep 标题/别名。已有知识 → 追加 `reencounters`（kind=source）或 `sources`，不新建重复卡。
5. 提取 0–5 张 K 卡；新卡 `first_seen.kind=source`，`ref` 指向 S 卡。
6. 更新 `knowledge/index.md` 和相关 MOC；在 `branches/*.md` 的相关知识/再遇表加链接（如果适用）。
7. 处置：now / next / later / park / reference / discard。一个来源最多产生 1 个 LP；不自动改优先级。
8. `log.md` 记一笔；inbox 记录标 `triaged` 并归档。

抓不到（付费墙/反爬/登录页）：只记录 URL + 用户给的摘录，标 `status: raw`，不编造摘要或知识。不整篇复制；用摘要和短引用。

## 4. 知识卡规则（摘要；完整规则在 `knowledge/README.md`）

什么值得成卡：可迁移、解释机制/决策规则/失败模式/度量、有证据或明确 hypothesis、能链接到至少一个 K/MOC/项目。一次性 API 参数、新闻、项目流水账不进 K 卡。

分类：

- `type`: concept | method | failure-mode | principle | metric | tool
- `domains`: eval | agent-runtime | verification | finance | hardware | engineering | meta
- `status`: seed | growing | evergreen | superseded
- `evidence`: reproduced | code-read | project-record | source-claim | hypothesis

首次出现 / 再遇：

- `first_seen` = 我第一次遇到，不是作者首次发表；创建后不改。
- `origin` = 外部来源（作者/书/博客/仓库）。
- 每次再遇追加 `reencounters`：日期、kind（source/project/conversation/learning-session）、`ref`（路径:行 / S 卡 / URL）、note（这次的不同）。
- 同一概念不重复造卡；含义变化加“张力/refinement”段，不改写历史。
- 回填旧知识标 `backfilled`；日期不确定用记录日并写明。

互链：

- 每张 K 卡至少 1 个出链和 1 个入链；每张 S 卡列出提取的 K；每张 K 卡回链 S。
- 每张 K 卡必须出现在 `knowledge/index.md` 和至少 1 个 MOC；禁止 orphan。
- 分配新 K ID 前先查 `knowledge/index.md` 的“预留 ID”，不要占用；LP 完成/取消后释放。
- 用标准 Markdown 相对链接，不依赖 Obsidian。

一次学习最多提取 3 张卡，用时最多 15 分钟；没有可复用结论就写 0 张。先写证据，再写卡。

## 5. NEXT 规则

永远只有一个 primary LP。格式见 `templates/learning-point.md`：

- 为什么现在（和当前证据/缺口的关系）
- ≤90 分钟动作（步骤）
- 可观察的完成标准（命令/测试/数字/产物）
- ≤2 个资源
- 证据落点
- 阻塞备选
- 知识产出（0–3 张卡；可写“预计新建/更新 K-xxxx”）

选择顺序：假通过/静默错误 > 活跃声明缺 eval > 解锁分支里程碑 > 新功能/内容 > 工具/收藏。

不要把“读完某书/某博客”作为完成标准。完成标准必须可观察。完成后先记录证据，再提议下一个；不把队列一次倒给用户。

## 6. Eval 规则

- 最小 eval 五件套：任务集、指标、baseline、回归、运行命令 + 记录。详见 `eval/README.md`。
- 任何“变好了”的声明必须有 eval 或可复现证据；否则标 `unverified`。
- 新 eval 先证明能抓到已知坏案例（negative case / mutation check），再相信通过率。
- 记录模型、配置、日期、成本/延迟；真实模型运行单独标记，不混入离线 CI。
- 评分顺序：outcome（must）→ trajectory（should）→ cost/latency（track）→ safety/refusal（agent must）。
- 单次 eval <5 分钟；超时就拆。

## 7. AI 产出验证规则

不信任“已完成/已记下/测试通过”的自述。检查外部证据：

- 工具事件、数据库、文件、网络副作用。
- 数字能否追溯到数据、公式、日期和单位。
- 金融：point-in-time、look-ahead、survivorship、成本、样本内外。
- 代码：能运行吗？对照已知正确实现吗？边界/空值/时区/权限呢？
- 修复必须带一个在旧代码上会失败的回归测试（mutation/negative control）。
- 发现缺陷 → FC 记录 → 归类 → 升级为 eval case 或检查清单。这是系统的核心飞轮。

## 8. 人的节奏

- 默认一次只给一个 next action，最多 3 个选项。
- 尊重 45–90 分钟时间盒；超时就拆成两个 LP。
- 低能量时给 `energy: shallow` 的任务；高能量时给 `deep`。
- 每周复盘只问三个问题：本周新增了什么可复现证据？哪个假设被推翻/该删掉什么？下周唯一重点是什么？
- 不主动扩张目录、框架、标签体系；需要新结构先提议。
- “收藏 ≠ 学习”；每条资料必须有归宿。

## 9. 文件职责

| 文件 | 职责 |
|---|---|
| `README.md` | 人读入口 |
| `MAP.md` | 方向与优先级 |
| `NEXT.md` | 唯一学习点 |
| `state.yaml` | 机器状态缓存 |
| `log.md` | append-only 时间线 |
| `spine/` | 怎么学 |
| `knowledge/` | 知道什么（K 卡 + MOC + 索引） |
| `branches/` | 在哪用（项目地图 + 再遇） |
| `eval/` | 怎么证明（标准 + FC + ledger） |
| `sources/` | 从哪来（来源卡） |
| `inbox/` | 未分诊投料 |
| `templates/` | 模板 |

## 10. 禁止

- 不改写 `log.md` 历史；不伪造日期、证据、进度。
- 不把计划写成完成；不把“读过”写成“学会”。
- 不在未确认时切换主线或 primary LP。
- 不新增 top-level 目录；先提议。
- 不整篇复制外部文章；不把未经阅读的内容写成摘要。
- 不改四个项目代码；本仓库只记录证据和链接（除非用户明确要求在那个项目里动手）。
- 不初始化 git / 不提交，除非用户明确要求。

## 11. 公开镜像（ai-long-term）

- 公开镜像 `github.com/williamguanhao/ai-long-term` 是**单向脱敏导出**，不是 sync 目标；canonical 永远在本仓库。
- 重建/更新：在根目录运行 `python3 export_public.py`（重建 `~/Desktop/ai-long-term`）或加 `--push`（重建 + commit + push）。脚本内置排除清单与敏感扫描（identity / experience / machine-path 模式）；扫描不过就中止——**修规则，不改扫描**。
- 写任何将要进镜像的文件时：不写公司名、工作细节、内部数字、机器绝对路径（`/Users/...` 会被改写为 `~`）；工作相关内容会被脚本替换为"（公开镜像略）"。
- 应用示范 Client Scenario Studio 有独立公开仓库（excel 版 + full-pack）；两个公开仓库都不含任何 application/identity 材料，排除清单见镜像里的 PUBLIC-MIRROR.md。
