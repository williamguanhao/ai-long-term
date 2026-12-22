# Branch A — agent-harness

> 项目：`~/Desktop/coding-projects/my_mini_multi_agent`
> 角色：主心骨的练习场。状态：active。最后核对：2026-12-13（据仓库文档与代码，未跑测试）。
> 对应知识地图：[agent-runtime](../knowledge/mocs/agent-runtime.md)、[eval](../knowledge/mocs/eval.md)。

## 一句话

一个刻意保持小、从单 loop 长到 graph + multi-agent 的学习型 harness；现在最该补的是 eval，而不是更多功能。

## 已验证现状

- 引擎：`graph/`（graph.py、executor.py、async_executor.py、channels.py、checkpointer.py、router.py、state_diff.py）。
- Agent 层：`mini_agent/`（agent_loop、graph_agent、runtime、context_engine、memory、retrieval、mcp、sqlite_trace_store、replay）。
- 节点：think/act/answer/delegate；`delegate` 走普通 tool call，`SubAgentNode` 起 fresh child agent。
- 工具：calculator、time、save/read notes、yfinance OHLCV、run_python、skills。
- MCP servers：yfinance、fred、websearch；skills 示例。
- 测试：15 个文件、约 120 个 test 函数；CI 跑 ruff + pytest，空 API key、离线。
- 文档：README、docs/ROADMAP.md、LEARNING_PATH.md、CHANGELOG.md、DECISIONS.md、todos.md。
- 已完成的改进：roadmap 10 项（2026-09-13/14）+ writer↔critic（#11）。

## 当前缺口

1. **Eval 太薄**：`mini_agent/eval/cases.py` 只有 3 个 case；`no_tool` 假通过；answer 用 substring、tools 用 exact ordered list、trajectory 用 exact ordered list；没有延迟/成本；真实模型运行不在 CI。
2. **文档漂移**：CHANGELOG 的 Phase 5–10 进度条与 ROADMAP 的“完成”不一致；README 的测试数与当前 test 函数数不一致；LEARNING_PATH 的 Phase 5–8/9 是空标题。
3. **已知未做**：async engine E2E、container sandbox、semantic memory、delegation budget/steering/stall detection。
4. **Phase 9**：financial research & pricing agent 未开始；这可能由 finance 分支承接，而不是继续堆 harness。
5. **风险**：`.env` 凭据曾进 git 历史；README/ROADMAP 提醒轮换（未验证是否已轮换）。

## 相关知识

| 知识 | 关系 | 证据 |
|---|---|---|
| [K-0001 空集合断言必须显式](../knowledge/notes/K-0001-absence-assertions.md) | 首次出现于此项目的 eval | `mini_agent/eval/runner.py:91-96` |
| [K-0002 静默失败比抛错更危险](../knowledge/notes/K-0002-silent-failure.md) | 首次出现于此项目的 web_search | `LEARNING_PATH.md:32-44` |
| [K-0003 “已完成”自述不可信](../knowledge/notes/K-0003-false-completion.md) | 与 agent 的写工具/多 agent 汇总直接相关 | 见 `esp32_backend_v2` 的实测；本项目可复用 guard |
| [K-0004 回归测试必须在旧代码上失败](../knowledge/notes/K-0004-regression-fails-on-old-code.md) | 方法：eval 改动也要 mutation；K-0006 复核为其变体 | 计划在 eval v0.2 应用 |
| [K-0007 先排除更简单的方案；默认 workflow](../knowledge/notes/K-0007-workflow-first-decision.md) | 方案选择：默认 workflow/确定性，agent 只在判断密集处 | S-FDE / S-Building |
| [K-0008 工具接口要 poka-yoke](../knowledge/notes/K-0008-poka-yoke-tools.md) | 工具/描述/schema 设计；工具选择 eval | S-Building |
| [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](../knowledge/notes/K-0009-evaluator-optimizer.md) | 对应 writer↔critic；先有标准/baseline | S-Building |
| [K-0010 验收标准先写：生产同分布 eval + shadow mode](../knowledge/notes/K-0010-acceptance-eval-shadow.md) | eval 升级/上线流程；当前 LP 之后可参考 | S-FDE |
| [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](../knowledge/notes/K-0011-deterministic-runtime-agent-dev-loop.md) | 本练习场属于开发环；生产执行需确定性 | 用户 field note |
| [K-0012 RSI 只能改四样，eval 是刹车与天花板](../knowledge/notes/K-0012-rsi-eval-ceiling.md) | self-improving agent 的 memory/skills/code/model 改动需要 eval gate | S-video |
| [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](../knowledge/notes/K-0013-rsi-three-criteria.md) | 判断 mini_agent 的 eval/用例是否支持持续改进 | S-video |
| [K-0014 AI 委派边界：可验证、低风险、定义清晰、无聊的活交出去](../knowledge/notes/K-0014-delegation-boundary.md) | 个人任务/项目的委派边界：可验证/低风险/定义清晰/无聊 vs 设计/规划/品味 | S-anthropic-work |
| [K-0015 用 AI 越多越要防技能萎缩：监督仍靠技术判断](../knowledge/notes/K-0015-skill-atrophy-oversight.md) | 主心骨是人的判断力；用 AI 越多越要维护监督/动手能力 | S-anthropic-work |
| [K-0016 衡量 AI 采用：自评会高估，用任务级 usage 补](../knowledge/notes/K-0016-measuring-ai-adoption.md) | 评估自己的提效/学习，用任务级记录而不是自评 | S-anthropic-work |
| [K-0017 记忆分三支柱 + 两个门](../knowledge/notes/K-0017-memory-three-pillars-gates.md) | memory/retrieval 层的设计参考（本项目缺口：semantic memory 未做） | S-video(waku) |
| [K-0018 双轨评测 + release gate](../knowledge/notes/K-0018-dual-track-eval-release-gate.md) | eval v0.2 之后的下一个台阶：确定性 case 先行，改动过闸门才发布 | S-video(waku) |

## 本项目再遇

| 知识 | 首次出现 | 在本项目再遇 | 证据 |
|---|---|---|---|
| K-0001 | 2026-12-13 · 本项目 eval | —（首次） | runner.py:91-96 |
| K-0002 | 2026-09-13 · 本项目 web_search | —（首次） | LEARNING_PATH.md:32-44 |
| K-0003 | 2026-12-05 · esp32_backend_v2 | 待发生：写工具/多 agent 的 false completion guard | — |
| K-0004 | 2026-09-05 · learns-to-quant | 待发生：eval v0.2 的 harness mutation（learning-session） | — |

## 候选学习点（按优先级）

1. **eval v0.2（P0，deep，90 min）**：修 `no_tool` 假通过；3→8 case；延迟/步数；JSON 摘要；第一份 ledger；K-0001 升级 + K-0004 再遇（K-0006 复核为重复，不建）。见 [NEXT.md](../NEXT.md)。
2. **失败回归集（P1，deep，60–90 min）**：把 LEARNING_PATH 的 ddgs 静默、tuple bug、JSON-safety 变成回归 case。
3. **文档真相核对（P2，shallow，30–45 min）**：让 CHANGELOG/README/LEARNING_PATH 与代码状态一致；顺便记录“文档漂移”失败模式。
4. **delegation budget/stall detection（P2，deep）**：定义信号 + eval；对应 agent-runtime MOC 的待验证问题。
5. **trace replay → postmortem（P2，deep）**：从 trace 自动生成失败摘要/回归候选。
6. **async E2E（Parked）**：sync CLI + sync MCP bridge 的维护成本先量化。
7. **sandbox/semantic memory（Parked）**：有明确触发条件再启动。
8. **workflow-first 方案审计（候选，未排期）**：用 K-0007 的阶梯重审 mini_agent 的层/工具，标“保留/删除/改 workflow”；用 K-0009 检查 writer↔critic 的增益。
9. **RSI eval gate 审计（候选，未排期）**：检查 memory/skills 写入是否有 eval gate/版本化；设计最小 keep/revert 闸门；用三判据给 eval 集打分。参考实现：S-2026-12-20（waku-agent 的双轨评测 + release gate）。
10. **delegation boundary audit（候选，未排期）**：用 K-0014 给当前任务/项目列“可委派/保留”，跑 1–2 周并记录时间/复核/技能变化；用 K-0016 的多源方式记录证据。

## 证据路径

- `~/Desktop/coding-projects/my_mini_multi_agent/README.md`
- `~/Desktop/coding-projects/my_mini_multi_agent/docs/ROADMAP.md`
- `~/Desktop/coding-projects/my_mini_multi_agent/LEARNING_PATH.md`
- `~/Desktop/coding-projects/my_mini_multi_agent/mini_agent/eval/`
- `~/Desktop/coding-projects/my_mini_multi_agent/graph/graph_explain.md`
- `~/Desktop/coding-projects/my_mini_multi_agent/notebooks/IMPROVEMENTS.md`
