# AI_longterm

长期 AI 学习系统：不是作品集，是判断力的积累。

## 它解决什么

- 四个项目（agent / ESP32 / finance / quant）各自演化，进度和失败经验分散。
- 信息源很多，但人需要聚焦和消化时间。
- 目标不是“学更多工具”，而是：知道什么值得工程化、什么该删、AI 的结果是否可信。

系统的主心骨是四种可迁移能力：**Eval、AI 产出验证、Agent runtime、失败分析**。项目是练习场，不是主线本身。

## 三种用法

1. **“今天学什么？”**
   读 `NEXT.md`，只做那一个学习点；完成标准写在里面。不要先翻队列。

2. **“丢给你一个链接/一篇博客。”**
   直接粘贴或放到 `inbox/`。我会：建来源卡 → 分类 → 去重 → 提取 0–5 张知识卡 → 更新索引/MOC → 给出一个处置（now/next/later/park/reference/discard）。一个来源最多产生一个学习点。

3. **“我做完了 / 我卡住了。”**
   给我证据（命令、测试、数字、trace、文件）。我会更新 `log.md`、`state.yaml`、`eval/ledger.md`，提取 0–3 张知识卡，并提议下一个学习点。

## 多入口（ChatGPT / Hermes / 其他）

- 这台 Mac 的 ZCode：维护者，读写 canonical。
- 另一台电脑的 Hermes：clone 仓库，读全部；只写 `inbox/` capture 或 `hermes/*` branch。
- ChatGPT：没有本地文件访问；用 `BRIEF.md` 读，按 `templates/capture.md` 输出，你再放进 `inbox/`。
- 正式 K/S ID 只由维护者分配；外部入口用 `D-...` 草稿。
- 细节与 Git 设置见 [SYNC.md](SYNC.md)。

## 知识怎么长出来

```
blog / paper / project / 学习
        ↓
inbox → sources（来源卡）→ knowledge/notes（原子 K 卡）
        ↓                         ↓
   处置/优先级            knowledge/mocs（主题地图）+ index（索引）
        ↓                         ↓
      NEXT（一个学习点）→ 证据 → failure case → 再遇 → 更新 K 卡
```

每张 K 卡记录：首次出现在哪、后来在哪个项目再次遇到、证据是什么。重复出现不新建卡，只追加再遇记录。

## 文件地图

| 位置 | 看什么 |
|---|---|
| `NEXT.md` | 现在唯一该做的事 |
| `MAP.md` | 主心骨、分支、P0/P1/P2、插件架 |
| `knowledge/index.md` | 所有知识卡与分类 |
| `knowledge/mocs/` | 按主题的学习路径 |
| `branches/` | 项目与职业分支的状态、证据地图与候选学习点 |
| `eval/` | eval 标准、失败案例、运行账本 |
| `spine/` | 四种能力的学习路径 |
| `sources/` | 来源卡 |
| `inbox/` | 未分诊的投料 |
| `BRIEF.md` | 给 ChatGPT/Hermes 的只读摘要 |
| `SYNC.md` | 多入口同步协议 |
| `AGENTS.md` | AI 维护契约（人也可以读） |

## 当前焦点（2026-12-21）

- 主线：Agent + Eval；当前 active track：`agent-harness`。
- 唯一学习点：`LP-2026-12-13-eval-v0.2` —— 修掉 mini_agent eval 的 `no_tool` 假通过，扩到 8 个 case，产出第一份 ledger，升级 K-0001 证据并给 K-0004 增加再遇。详见 `NEXT.md`。
- 知识库：2026-12-18 入库两篇 Anthropic 文章（K-0007…K-0011）；2026-12-19 入库 RSI 视频（K-0012/K-0013）；2026-12-20 入库 Anthropic 工作研究 + waku harness 视频 + 当前开发经验（K-0014…K-0019）；当前 LP 不变。
- 下次复盘：2026-12-20。
- 其他分支：finance-quant、jarvis-hardware 处于 maintenance；候选点已在各自 branch 文件里排队。

## 约定

- 一次一个 primary LP；NEXT 变更需要你确认。
- 新资料不自动变成任务；优先级只在复盘或你明确决定时改变。
- 知识卡用标准 Markdown 相对链接；不绑定 Obsidian。
- 来源卡只做摘要和短引用，不整篇复制。
- 本契约在 `AI_longterm` 目录打开会话时自动生效；在其他项目里丢资料时，说一句“记到 AI_longterm”，或把文件放进 `inbox/`。跨项目自动桥接在插件架。
- 理念底稿：[ai_agent_learning_principles.md](ai_agent_learning_principles.md)（不重写，作为 charter）。

## 第一次使用（10 分钟）

1. 读 `NEXT.md` 的“5 分钟复现问题”。
2. 如果认同，开始 `LP-2026-12-13-eval-v0.2`；如果不认同，告诉我你想换哪个分支。
3. 完成后把证据丢给我，我们跑一次“更新 + 知识提取”闭环。
