---
id: I-2026-12-20-youtube-waku-agent-harness
source: https://www.youtube.com/watch?v=rvRyBhILrls
type: link
entrypoint: zcode
why: "用户要求入库：agent harness 的真实代码走查（记忆三支柱 / 双轨评测 / release gate），与分支 A 的 eval 与 memory 缺口直接相关"
priority_hint: P1
status: triaged
captured: 2026-12-20
---
# You Can Learn AI Agent Harness In Real Code In 20 Min

## 原始内容/摘录

- https://www.youtube.com/watch?v=rvRyBhILrls （用户给的链接带 `t=459s`，即从 07:39 开始）
- 标题：You Can Learn AI Agent Harness In Real Code In 20 Min | Loop Engineering, Memory, Eval, Open Source；频道 Sean's AI Stories；发布 2026-07-14；时长 20:48；19 个章节。
- 对象项目：作者开源的 Waku Agent（`github.com/ShenSeanChen/waku-agent`），local-first personal agent harness。
- 2026-12-20 抓取（本地 `watch` skill，engine=local）：英文原声自动字幕 739 段 + 抽帧 34 张，**看完 07:39–20:48 区间**；00:00–07:39 未看（只有章节标题与描述）。
- 画面级证据（字幕里没有）：白板架构图（Harness/Retrieval gate/三支柱记忆/LLM Ops）、`eval/deterministic/` 与 `eval/judge/` 目录、`MEMORY.md` 的结构、`memory.py` 写入逻辑、README 自述 "Eval built in… with a release gate"。

## 期望

- 纳入知识库；重点留住「记忆三支柱 + 两个门」和「双轨评测 + release gate」。

## 分诊结果

- S 卡：[S-2026-12-20-youtube-waku-agent-harness](../sources/S-2026-12-20-youtube-waku-agent-harness.md)
- 提取的 K：[K-0017](../knowledge/notes/K-0017-memory-three-pillars-gates.md)、[K-0018](../knowledge/notes/K-0018-dual-track-eval-release-gate.md)
- 再遇：K-0012（eval 是刹车 → 代码里的 release gate）、K-0009（judge 只在标准明确处用）
- 处置：reference / later；**不新建 LP**，当前 primary `LP-2026-12-13-eval-v0.2` 不变。
- 备注：视频是作者自家仓库的走查，代码可见但未 clone 运行；涉及 API/模型的部分按 2026-07 口径记为 versioned。
