---
id: S-2026-12-20-youtube-waku-agent-harness
title: "You Can Learn AI Agent Harness In Real Code In 20 Min | Loop Engineering, Memory, Eval, Open Source"
url: https://www.youtube.com/watch?v=rvRyBhILrls
author: "Sean's AI Stories (Sean Chen)"
published: 2026-07-14
accessed: 2026-12-20
type: video
domains: [agent-runtime, eval, engineering]
credibility: medium
freshness: versioned
status: integrated
extracted_notes: [K-0017, K-0018]
---
# You Can Learn AI Agent Harness In Real Code In 20 Min

## 5 行 TL;DR

- 20:48 的代码走查：作者开源的 **Waku Agent**（`github.com/ShenSeanChen/waku-agent`），一个 local-first 的个人 agent harness。
- 结构：Gateway → 工作记忆 → **检索门（retrieval gate）** → LLM agent + tools → reply；记忆分 **procedural（skills）/ semantic（FTS5 事实）/ episodic（带日期事件）**，写入由 consolidation 合并。
- 评测分两轨：`eval/deterministic/`（硬规则测试：日历工具、工作记忆断言）+ `eval/judge/`（LLM-as-judge 打定性分，用 Anthropic 作 judge）。
- Ops 闭环：每次 run → **trace** → eval → **Gate** → **Release**（改 prompt 版本 / model config / tool / RAG top-k）；不过则 fix → re-run → re-trace → re-eval。
- 其他细节：loop 默认 max 10 iterations；skills 即程序性记忆（现场新增 `SKILL.md` 并当场跑通）；语音唤醒词 "Waku Waku"（作者自评识别质量还不行）。

## 关键主张

- **记忆三支柱 + 两个门** — procedural=程序性记忆（skills），semantic=持久事实（fact_id/source/valid/TTL，FTS5 索引，`MEMORY.md` 是人类可读视图、`state.db` 是真相），episodic=带日期事件；检索门决定这次要不要取、取哪一类，consolidation 把可复用事实合并进 semantic。画面证据：`MEMORY.md` 07:39、Dashboard Semantic/Episodic 页 09:04、Overview 14:37、`memory.py` 17:36；README 自述 "Memory is in the harness… and a gate that decides whether to keep"。判断：reported。
- **双轨评测** — 硬规则写成确定性测试（`test_apple_calendar.py`、`test_working_memory.py`：断言 "Right now it is 3:39 in Seoul"、回答含 "sushi"），定性维度交给 `eval/judge/judge.py`（`AnthropicJudge`）。画面 09:31–09:45。判断：reported。
- **release gate = eval 的工程形态** — 白板 "LLM Ops (Not Hermes)"：`Trace → Eval(Was it good? LLM-as-judge → scores) / Observe(Was it healthy? tokens, latency, errors) → Gate → Release`；不通过走 `eval not passed → Fix bug, re-run, re-trace, re-eval`；README "Eval built in. Deterministic tests and LLM-as-judge, side by side, with a release gate."。画面 09:34–09:45、README 20:22–20:25。判断：reported（与 K-0012「eval 是刹车/天花板」同一概念的代码实现，是该卡的一次再遇）。
- **loop 边界** — agent 循环默认最大 10 次迭代；README 说 "The loop is 10–15 steps of plain Python"。画面 16:39–17:09。判断：reported。
- **skills 即程序性记忆，可现场生长** — 改 `skills/schedule-meeting/SKILL.md` 加"日历标题带爱心"，再新建 "Sean AI Stories YouTube title" skill 并当场跑通。画面 10:12–13:55。判断：reported（作者自评新 skill "not that good, but you can iterate"）。
- **本地优先的 trace** — 每次 run 存工具调用、token in/out、时间戳；作者说明若要云端 tracing 可接 Langfuse/LangGraph/Supabase。画面 07:39–09:04。判断：reported。
- **语音入口** — 唤醒词 "Waku Waku"，作者现场演示读出世界杯赛程，随后自述 "the voice was not that good yet"。画面 14:53–16:39。判断：reported。

## 提取的知识

- [K-0017 记忆分三支柱 + 两个门：检索门决定取什么，合并门决定存什么](../knowledge/notes/K-0017-memory-three-pillars-gates.md)
- [K-0018 双轨评测 + release gate：确定性测试管硬规则，LLM-as-judge 管定性，改动不过闸不发布](../knowledge/notes/K-0018-dual-track-eval-release-gate.md)
- 再遇（非新卡）：K-0012（eval 天花板 → release gate）、K-0009（judge 只在标准明确处用）。

## 与主线/分支的关系

- T1 Eval / T2 验证：给了 release gate 与双轨评测的一个**可读实现样板**（分支 A 的 eval v0.2 之后的下一个台阶）。
- T3 Agent runtime：harness = loop + memory + eval + ops；记忆三支柱与检索/合并两门。
- 分支 A `agent-harness`：mini_agent 已缺 semantic memory、`no_tool` 假通过——本视频给的是"补什么、长什么样"的参考实现（不是结论，代码未跑过）。
- 分支 B `finance-quant`：gate 思路可迁移（改了什么 → 过不过 eval → 留不留）。

## 可信度与时效

- 一手代码走查，作者就是项目作者，代码可公开复核 → 但**本次未 clone 仓库、未运行任何测试**，属 `reported`。
- **观看范围**：本次只看 07:39–20:48（用户链接带 `t=459s`）；00:00–07:39（World Cup 演示、记忆检索测试、trace 的 token/成本/延迟、Telegram BotFather 网关、`SOUL.MD` 现场编辑）未看，只有章节标题与视频描述。
- 字幕是 YouTube 自动生成，术语靠画面校正（如 "Waku Waku"、目录名 `eval/deterministic`、`LLM Ops`）。
- 时效：2026-07 口径；waku-agent 之后的迭代、模型/API 版本变化未覆盖 → `versioned`。

## 可能的验证/练习

- clone `waku-agent`，跑它的 `eval/deterministic`：**验证这些测试在旧代码上是否会失败**（对应 K-0004 的 mutation 规则），以及它们能不能抓到他视频里那类坏改动。
- 用 K-0018 给 `mini_agent` 设计一个最小 release gate：确定性 case 先行，judge 只加一个定性维度，先测成本/延迟。
- 用 K-0017 对照 mini_agent 的 memory/retrieval 层，明确 semantic memory 的触发条件与"该不该存这条"的判断点。

## 处置

- **later / reference**：作为分支 A 的参考实现与 K-0012 的具体化材料。
- LP（最多 1 个）：**无**。当前 primary `LP-2026-12-13-eval-v0.2` 不变；候选方向已挂在分支 A（`rsi_eval_gate_audit` 一条线内），不新建独立 LP。
