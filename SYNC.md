# SYNC — 多入口同步协议

> 目标：无论从这台 Mac 的 ZCode、ChatGPT，还是另一台电脑的 Hermes 进入，都读写同一个 source of truth，并且不互相踩踏。
> 更新：2026-12-14。当前状态：本地仓库已就绪；远程/其他入口尚未连接。

## 1. 原则

1. **一个 canonical source**：`AI_longterm` 仓库。ChatGPT 的 memory、Hermes 的本地记忆都不是 canonical。
2. **一个 merge gate**：这台 Mac 上的维护者会话；只有它改 `knowledge/index.md`、MOC、`NEXT.md`、`state.yaml`。
3. **一个 read brief**：`BRIEF.md` 是给外部入口的只读摘要；每次分享前刷新。
4. **一个 write capture**：外部入口用 `templates/capture.md` 输出；落到 `inbox/`，由维护者分诊。
5. **ID 集中分配**：K/S 正式 ID 只由维护者分配；外部入口用草稿 ID `D-<entry>-<YYYYMMDD>-<slug>`。

## 2. 入口角色

| 入口 | 读 | 写 | 不能做 |
|---|---|---|---|
| ZCode（这台 Mac） | 全部 | canonical：K/S/index/MOC/NEXT/state/log | 无（但遵守 `AGENTS.md`） |
| Hermes（另一台电脑） | 全部（clone） | `inbox/YYYY-MM-DD-hermes-*.md` 或 branch `hermes/*` 的提案 | 不改 canonical 文件；不分配 K/S ID |
| ChatGPT | `BRIEF.md` + 你贴的摘录 | 输出 `CAPTURE` 文本给你 | 不直接写仓库；不发明 K ID |
| 未来 agent | 同 Hermes | 同 Hermes | 同 Hermes |

## 3. 同步底座（推荐 Git）

**推荐：私有 Git 远程 + 两个 clone。**

- 这台 Mac：维护者 clone；提交小步；push。
- Hermes 电脑：clone；每次工作前 `git pull --rebase`；写 capture/branch；push。
- ChatGPT：不接 Git；用 `BRIEF.md` / `CAPTURE`。
- 远程平台：GitHub private / GitLab private / 自建 Gitea；只要私有、支持 SSH。
- 好处：历史、diff、回滚、离线、分支、冲突可解；对 agent 友好。
- 不推荐把仓库放在 iCloud/Dropbox 让多个 agent 直接写：会产生冲突副本、无历史、无法审查。

**备选：云盘同步**（如果暂时不想用 Git）

- iCloud/Dropbox/Syncthing 同步整个目录；仍然只让 Mac 做 canonical 写入，其他入口写 `inbox/`。
- 接受冲突副本和无法回滚；每周人工检查。

**以后可加：远程 MCP/API hub**

- 如果 ChatGPT 需要直接读写，或 Hermes 需要实时共享，再做；v1 不需要。

## 4. 日常同步流程

### 在这台 Mac（维护者）

1. `git pull --rebase`（如果已接远程）。
2. 读 `AGENTS.md` 的会话开始顺序。
3. 处理 `inbox/` 里的 ChatGPT/Hermes captures。
4. 更新 canonical 文件；分配正式 K/S ID；更新 index/MOC。
5. `git add/commit/push`；`log.md` 记一笔。

### 在 Hermes 电脑

1. `git pull --rebase`。
2. 读 `AGENTS.md` + `SYNC.md` + `BRIEF.md`。
3. 工作；把结果写成 `inbox/YYYY-MM-DD-hermes-slug.md`（用 capture 模板）。
4. 如果改动大：开 branch `hermes/YYYYMMDD-topic`，只放提案/草稿，不改 canonical。
5. `git add/commit/push`；在 capture 里写清证据和待决定项。

### 在 ChatGPT

1. 新会话先贴/上传 `BRIEF.md`。
2. 让 ChatGPT 按 `templates/capture.md` 输出；不要让它改 canonical 或发明 K ID。
3. 把输出保存为 `inbox/YYYY-MM-DD-chatgpt-slug.md`（或直接粘给 ZCode）。
4. 下次 Mac 会话分诊：S/K/dedupe/index/MOC；正式 ID 由维护者分配。

## 5. 冲突与写入规则

- 同一时间只有一个 canonical writer（Mac）。Hermes 不直接改 `knowledge/`、`NEXT.md`、`state.yaml`、`index.md`、MOC。
- 提交前 `git pull --rebase`；小步提交；不 force push。
- 冲突由 Mac 维护者解决；Hermes 的 branch 作为提案，不自动合并。
- 外部 capture 里的知识是“草稿”，不是已入库；必须经过 dedupe/ID 分配。
- 任何入口都不把密钥、token、原始音频、数据库写进仓库；`.gitignore` 负责。

## 6. ID 分配

- 正式：`K-0001`、`S-2026-12-14-slug`，只由 Mac 维护者分配。
- 草稿：`D-<entry>-<YYYYMMDD>-<slug>`，例如 `D-chatgpt-20261214-workflow-vs-agent`。
- 维护者入库时：查 `knowledge/index.md` 的预留/退役表；分配正式 ID；在 capture 里回写映射。
- 禁止多个入口各自从 K-0007 开始编号。

## 7. 安全

- 私有远程；不开公开仓库。
- `BRIEF.md` 是脱敏摘要：不含 API key、.env、数据库、个人隐私。
- ChatGPT 只给 brief/摘录；不要贴密钥或完整私有代码。
- 远程 MCP/API 以后再做，需 auth + HTTPS + 最小权限。

## 8. 当前状态与下一步

- [x] 本地 `AI_longterm` 仓库（30+ md）。
- [x] `BRIEF.md` 只读摘要。
- [x] `templates/capture.md` 外部入口输出格式。
- [ ] 选择 Git 远程平台并 `git init`/首次提交/推送（需要你确认）。
- [ ] Hermes 电脑 clone + 首次 pull。
- [ ] ChatGPT 首次用 BRIEF + capture 跑一遍。
- [ ] 每周复盘时检查 inbox 是否有未分诊 capture。

## 9. 相关

- [AGENTS.md](AGENTS.md) — AI 维护契约
- [README.md](README.md) — 人读入口
- [NEXT.md](NEXT.md) — 唯一学习点
- [BRIEF.md](BRIEF.md) — 只读摘要
- [templates/capture.md](templates/capture.md) — 外部入口输出格式
- [inbox/README.md](inbox/README.md) — 投料规则
