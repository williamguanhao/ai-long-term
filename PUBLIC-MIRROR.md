# PUBLIC-MIRROR — 给 AI agent / 协作者的第一份说明

> 本仓库是私有学习仓库 **AI_longterm** 的脱敏公开镜像，由 `export_public.py` 自动生成。
> 先读 [AGENTS.md](AGENTS.md)（AI 运行契约），再读 [README.md](README.md)（人读入口）与 [MAP.md](MAP.md)（主线与优先级）。

## 这个仓库是什么

一个长期 AI 学习系统：能力主线（Eval / AI 产出验证 / Agent runtime / 失败分析）+ 原子知识库
（`knowledge/`：来源卡 → K 卡 → MOC/索引，记录首次出现与再遇）。细节见 `AGENTS.md` §0。

## 一个 agent 拿到这个仓库后怎么用

1. 按 `AGENTS.md` §1 的顺序读：`README.md` → `MAP.md` → `NEXT.md` → `state.yaml` → `log.md` 最近 10 条 → `knowledge/index.md`。
2. 只推进 `NEXT.md` 里的唯一学习点；其余进队列。
3. 学习/调试/评测之后按 `AGENTS.md` §2 维护：`log.md` 追加、`state.yaml` 更新、跑 eval 记 ledger、缺陷记 FC、知识写 K 卡。
4. 本仓库内的证据全部 SYNTHETIC 或个人项目；引用外部私有项目路径的地方以 `~` 或 `（公开镜像略）` 标注。

## 这个镜像里没有的东西（刻意排除）

- 简历、工作经历、雇主及其 JD/求职材料（`branches/fde-role/**`、`bank-work`、`ai-club` 及相关 capture/来源卡）
- 应用示范 [Client Scenario Studio](https://github.com/williamguanhao/Client-Scenario-Studio) 单独成库（synthetic）
- 会话内部计划（`.zcode/`）
- 被排除文件的入链在正文中显示为"（公开镜像略）"

## 如何更新本仓库

- **如果你持有私有 canonical（AI_longterm）**：在 canonical 根目录运行 `python3 export_public.py`（重建本镜像），
  或 `python3 export_public.py --push`（重建 + commit + push）。扫描发现敏感残留会拒绝完成。
- **如果你只有这个公开仓库**：它是生成物——直接改动会在下次导出时被覆盖；结构性修改请提 PR/issue，
  或在自己的 fork 上使用。canonical 是唯一事实来源（`SYNC.md` 的单写者原则同样适用）。
- 生成时间戳见 `MIRROR-STAMP.txt`。

## 相关

- [Client Scenario Studio（应用示范）](https://github.com/williamguanhao/Client-Scenario-Studio)
- [AGENTS.md](AGENTS.md) — 运行契约 · [SYNC.md](SYNC.md) — 多入口同步协议
