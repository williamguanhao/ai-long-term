---
id: K-0018
title: 双轨评测 + release gate：确定性测试管硬规则，LLM-as-judge 管定性，改动不过闸不发布
type: method
domains: [eval, verification, agent-runtime]
status: seed
evidence: source-claim
created: 2026-12-20
updated: 2026-12-20
aliases: ["dual-track eval", "release gate", "LLM-as-judge", "确定性测试", "发布闸门", "judge 轨", "deterministic vs judge", "eval gate"]
origin: "YouTube — Sean's AI Stories, You Can Learn AI Agent Harness In Real Code In 20 Min (2026-07-14)；仓库 github.com/ShenSeanChen/waku-agent"
first_seen:
  date: 2026-12-20
  kind: source
  ref: "sources/S-2026-12-20-youtube-waku-agent-harness.md"
  note: "eval/deterministic + eval/judge 双轨；run→trace→eval→Gate→Release，未过则 fix/re-run/re-trace/re-eval；release 的对象是 prompt 版本 / model config / tool / RAG top-k"
reencounters: []
sources: ["../../sources/S-2026-12-20-youtube-waku-agent-harness.md"]
related: [K-0001, K-0004, K-0009, K-0010, K-0012, K-0017]
---
# 双轨评测 + release gate：确定性测试管硬规则，LLM-as-judge 管定性，改动不过闸不发布

> 首次出现：2026-12-20 · Sean's AI Stories / waku-agent 代码走查 · 再遇：暂无

## 主张

评测要**分轨**：能被规则判定的维度写成**确定性测试**（便宜、可复现、必过），只能用模型判断的维度才交给 **LLM-as-judge**（带 rubric，只做定性）；两轨并行，再由一个 **release gate** 决定这次改动（prompt 版本 / model config / tool 变更 / RAG top-k）能不能发布——不过就 `fix → re-run → re-trace → re-eval`，过了才 release。

## 为什么重要

把 eval 放在"每次 run 之后自动跑"的位置，评测才形成闭环；只做一次性评测报告，runtime 的改动就没有闸门（K-0012 的"eval 是刹车"在工程上就落在这里）。同时，judge 是弱评估器，会被 hack，所以**硬规则必须留在确定性轨**——双轨不是冗余，是分工。

## 机制/做法

1. **确定性轨**：把规则写成测试。例：`test_apple_calendar.py`（日历工具是否工作）、`test_working_memory.py`（断言回答含 "Right now it is 3:39 in Seoul" 且含 "sushi"）。这类断言要**每次 run 都跑**，因为它们便宜。
2. **judge 轨**：只问"好不好"这类定性维度（"这个回答质量如何"），用独立模型 + rubric（视频里是 Anthropic judge）。**不要**让 judge 去判能写测试的东西。
3. **闭环顺序**：`run → trace（每次 run 存 trajectory/logs/tokens/延迟）→ eval → Gate → Release | Fix-re-run`。
4. **release 的对象是配置**：prompt 版本、model config、tool 变更、RAG top-k——不是"改了就能上"。
5. **Observe 与 Eval 并列**：除"好不好"外还观测"健康吗"（tokens、latency、errors），异常与低分开判。

## 证据

- [S-视频](../../sources/S-2026-12-20-youtube-waku-agent-harness.md)：画面 09:31–09:45（`eval/deterministic/`、`eval/judge/judge.py`、白板 "LLM Ops (Not Hermes)" 的 Trace→Eval→Gate→Release 与 "eval not passed → Fix bug, re-run, re-trace, re-eval"）、README 20:22–20:25 "Eval built in. Deterministic tests and LLM-as-judge, side by side, with a release gate."
- 判断：`reported`——目录结构与代码在视频里可见，**仓库未 clone、未运行、未见闸门真的拦下坏改动的案例**。

## 边界/反例

- judge 有共享盲点、可能被 hack（K-0009、K-0012），分数只是信号，不能替代确定性测试与副作用检查（K-0003）。
- 确定性测试同样会假通过（K-0001 的空集合断言）、可能不锁 bug（K-0004 的"旧代码必须失败"）；本卡不替代这两条。
- 每次 run 都跑 judge 会显著增加成本与延迟；视频没给成本数字，落地前要先量。
- "release gate"只在改动面足够小时成立；改动模型/工具本身需要更强的验收（K-0010）。

## 我何时会再用到

- 给 `mini_agent` 设计最小 release gate：确定性 case 先行，judge 只加**一个**定性维度，先量成本/延迟。
- 改造 writer↔critic（K-0009）：把 critic 的判断拆成"能写测试的"和"只能判定的"两轨。
- 判断一个 demo 型 agent 是否"会自己变强"：看它有没有闸门，以及闸门有没有拦下过坏改动。

## 相关

- [K-0001 空集合断言必须显式](K-0001-absence-assertions.md)
- [K-0004 回归测试必须在旧代码上失败](K-0004-regression-fails-on-old-code.md)
- [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](K-0009-evaluator-optimizer.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](K-0010-acceptance-eval-shadow.md)
- [K-0012 RSI 只能改四样，eval 是刹车与天花板](K-0012-rsi-eval-ceiling.md)
- [K-0017 记忆分三支柱 + 两个门](K-0017-memory-three-pillars-gates.md)
