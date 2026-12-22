# AI_longterm Brief — 2026-12-20

> 只读摘要，不是 source of truth。最新状态以 `NEXT.md` / `state.yaml` / `log.md` 为准。
> 用途：贴给 ChatGPT 或其他没有本仓库文件访问的 agent。不要包含密钥。
> 刷新：每次实质会话结束或分享前，由维护者从仓库重新生成。

## 我在哪

- 主线：Agent + Eval（T1 Eval / T2 AI 产出验证 / T3 Agent runtime / T4 失败分析）。
- Active track：`agent-harness`（`my_mini_multi_agent`）。
- 唯一 LP：`LP-2026-12-13-eval-v0.2`（90 min，deep，未开始）。
- 完成标准：8 case <5 min；旧 runner 下 `no_tool` 失败；ledger 有真实记录；K-0001 证据升级 + K-0004 再遇；index/MOC 更新。
- 下次复盘：2026-12-20。

## 分支状态

| 分支 | 状态 | 下一个候选 |
|---|---|---|
| agent-harness | active | eval v0.2（当前） |
| finance-quant | maintenance | AUDIT P0 #1 CS01/DV01 |
| jarvis-hardware | maintenance | F0 固件小修 / 真机端到端 eval |

## 最近发生

- 2026-12-13：建立学习系统与知识库；5 张 K 卡、3 张 MOC、6 个 failure case；K-0006 判定与 K-0004 重复，号退役。
- 2026-12-14：加入多入口同步协议（`SYNC.md`）、只读 brief（本文件）与 capture 模板；远程尚未连接。
- 2026-12-19：入库 YouTube RSI 视频（Sean's AI Stories，2026-12-16）→ 1 张 S 卡、2 张 K 卡（K-0012/K-0013）。
- 2026-12-20：建立 Client Scenario Studio (public repo)，存档目标 JD 并完成 requirement→evidence→gap 映射；候选 case 未排期。
- 2026-12-20：入库 Anthropic「How AI is transforming work at Anthropic」（2025-12-02）→ 1 张 S 卡、3 张 K 卡（K-0014/K-0015/K-0016）。
- 2026-12-20：入库 waku-agent 代码走查视频 → S 卡 1 张、K-0017/K-0018；K-0009/K-0012 再遇；参考实现挂分支 A 候选。
- 2026-12-21：为演示“Copilot 草稿长什么样”逐条打印 engine 发布的 facts 时，发现 `$m` fact 文本没除以 1e6（`-$3230575.49m`，FC-0007）——eval 当时没覆盖这个字段。先加回归 E15（旧代码上失败）再修，加 mutant M27；重跑 42/42、27/27（559 ms）。单文件 demo 已重建，浏览器 smoke 未重跑（UI 代码未变）。

## 知识地图摘要

- 18 张 K 卡：
  - workflow/工具：K-0007 先排除简单方案、默认 workflow；K-0008 工具接口 poka-yoke；K-0009 evaluator-optimizer 判据。
  - RSI：K-0012 只改 memory/skills/code/model，eval 是刹车/天花板；K-0013 三判据 cheap score / mistakes caught / repeats daily。
  - AI 与工作：K-0014 委派边界；K-0015 技能萎缩/监督张力；K-0016 采用度量（自评+访谈+任务级 usage，自评会高估）。
  - waku 参考：K-0017 记忆三支柱 + 检索门/合并门；K-0018 双轨评测 + release gate。
  - 产品判断：K-0019 别把产品建在模型会吞掉的层上：做触发/状态/工作项。
- 3 张 MOC：eval、verification、agent-runtime。
- 最近待解问题：RSI keep/revert eval gate；三判据打分；self-report vs usage/outcome；委派边界实测；harness 四件套对照；模型吞掉摘要层后剩下什么。

## 待分诊

- inbox raw：0
- sources：6（均已 integrated）
  - `S-2026-12-18-how-anthropics-engineers-turn-ideas-into-ai-agents`
  - `S-2026-12-18-building-effective-agents`
  - `S-2026-12-19-youtube-rsi-self-improving-agents`
  - `S-2026-12-20-anthropic-how-ai-is-transforming-work`
  - `S-2026-12-20-youtube-waku-agent-harness`

## 如果你是这个 brief 的读者

- 不要把这个 brief 当 canonical；不要发明 K/S 正式 ID。
- 用 `D-<entry>-<YYYYMMDD>-<slug>` 作草稿 ID。
- 输出用 `templates/capture.md`；维护者会分诊、去重、分配正式 ID。
- 不要要求或输出密钥、.env、数据库、原始音频。

## Canonical 位置

- `.`
- 关键文件：`NEXT.md`、`state.yaml`、`knowledge/index.md`、`log.md`、`MAP.md`
