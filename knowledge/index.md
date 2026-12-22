# Knowledge Index

> 更新：2026-12-20 · 18 notes · 3 MOCs · 6 sources · 0 reserved
> 新增/更新后必须同步此表；规则见 [README](README.md)。

## 全部知识卡

| ID | 标题 | type | domains | status | evidence | 首次出现 | 再遇 |
|---|---|---|---|---|---|---|---|
| [K-0001](notes/K-0001-absence-assertions.md) | 空集合断言必须显式 | failure-mode | eval, verification | seed | code-read | 2026-12-13 · my_mini_multi_agent | 0 |
| [K-0002](notes/K-0002-silent-failure.md) | 静默失败比抛错更危险 | failure-mode | agent-runtime, verification | growing | project-record | 2026-09-13 · my_mini_multi_agent | 0 |
| [K-0003](notes/K-0003-false-completion.md) | “已完成”自述不可信，查副作用 | principle | agent-runtime, verification | growing | project-record | 2026-12-05 · esp32_backend_v2 | 0 |
| [K-0004](notes/K-0004-regression-fails-on-old-code.md) | 回归测试必须在旧代码上失败 | method | eval, verification | growing | project-record | 2026-09-05 · learns-to-quant | 2026-12-06 · esp32_backend_v2；；2026-12-21 · proof-pack FC-0007 回归 |
| [K-0005](notes/K-0005-lookahead-in-sample.md) | 前视/样本内验证是假验证 | failure-mode | finance, eval | seed | code-read | 2026-09-05 · learns-to-quant | 0 |
| [K-0008](notes/K-0008-poka-yoke-tools.md) | 工具接口要 poka-yoke：让错误调用难以发生 | method | agent-runtime, verification | seed | source-claim | 2026-12-18 · S-Building | 0 |
| [K-0009](notes/K-0009-evaluator-optimizer.md) | Evaluator-optimizer 只在标准明确且改进可测时成立 | method | agent-runtime, eval | seed | source-claim | 2026-12-18 · S-Building | 2026-12-20 · S-video(waku) |
| [K-0011](notes/K-0011-deterministic-runtime-agent-dev-loop.md) | 高风险场景：agent 放在开发/迭代环，生产执行保持确定性 | principle | finance, agent-runtime, verification | seed | hypothesis | 2026-12-18 · user conversation |；|
| [K-0012](notes/K-0012-rsi-eval-ceiling.md) | RSI 只能改四样，eval 是刹车与天花板 | principle | agent-runtime, eval, verification | seed | source-claim | 2026-12-19 · S-video | 2026-12-20 · S-video(waku) |
| [K-0013](notes/K-0013-rsi-three-criteria.md) | RSI 三判据：cheap score / mistakes caught / repeats daily | method | eval, agent-runtime, engineering | seed | source-claim | 2026-12-19 · S-video | 0 |
| [K-0014](notes/K-0014-delegation-boundary.md) | AI 委派边界：可验证、低风险、定义清晰、无聊的活交出去 | method | agent-runtime, verification, engineering | seed | source-claim | 2026-12-20 · S-work | 0 |
| [K-0015](notes/K-0015-skill-atrophy-oversight.md) | 用 AI 越多越要防技能萎缩：监督仍靠技术判断 | failure-mode | verification, meta, engineering | seed | source-claim | 2026-12-20 · S-work | 0 |
| [K-0016](notes/K-0016-measuring-ai-adoption.md) | 衡量 AI 采用：自评会高估，用任务级 usage 补 | method | eval, verification, engineering | seed | source-claim | 2026-12-20 · S-work ||
| [K-0017](notes/K-0017-memory-three-pillars-gates.md) | 记忆分三支柱 + 两个门：检索门决定取什么，合并门决定存什么 | method | agent-runtime, engineering, verification | seed | source-claim | 2026-12-20 · S-video(waku) | 0 |
| [K-0018](notes/K-0018-dual-track-eval-release-gate.md) | 双轨评测 + release gate：确定性测试管硬规则，LLM-as-judge 管定性 | method | eval, verification, agent-runtime | seed | source-claim | 2026-12-20 · S-video(waku) | 0 |
| [K-0019](notes/K-0019-dont-build-what-model-absorbs.md) | 别把产品建在模型会吞掉的层上：做触发/状态/工作项 | principle | agent-runtime, engineering, meta | seed | hypothesis | 2026-12-20 · user conversation | 0 |

## 来源卡

- [S-2026-12-18-how-anthropics-engineers-turn-ideas-into-ai-agents](../sources/S-2026-12-18-how-anthropics-engineers-turn-ideas-into-ai-agents.md) — Anthropic FDE playbook（2026-12-07）
- [S-2026-12-18-building-effective-agents](../sources/S-2026-12-18-building-effective-agents.md) — Anthropic Engineering / workflow vs agent（2024-12-19）
- [S-2026-12-19-youtube-rsi-self-improving-agents](../sources/S-2026-12-19-youtube-rsi-self-improving-agents.md) — Sean's AI Stories / RSI · eval 天花板 · 三判据（2026-12-16）
- [S-2026-12-20-anthropic-how-ai-is-transforming-work](../sources/S-2026-12-20-anthropic-how-ai-is-transforming-work.md) — Anthropic Societal Impacts / AI 如何改变工作（2025-12-02）
- [S-2026-12-20-youtube-waku-agent-harness](../sources/S-2026-12-20-youtube-waku-agent-harness.md) — Sean's AI Stories / waku-agent 代码走查（2026-07-14）

## 按领域

### Eval

- [K-0001 空集合断言必须显式](notes/K-0001-absence-assertions.md)
- [K-0004 回归测试必须在旧代码上失败](notes/K-0004-regression-fails-on-old-code.md)
- [K-0005 前视/样本内验证是假验证](notes/K-0005-lookahead-in-sample.md)
- [K-0007 先排除更简单的方案；默认 workflow](notes/K-0007-workflow-first-decision.md)
- [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](notes/K-0009-evaluator-optimizer.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](notes/K-0010-acceptance-eval-shadow.md)
- [K-0012 RSI 只能改四样，eval 是刹车与天花板](notes/K-0012-rsi-eval-ceiling.md)
- [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](notes/K-0013-rsi-three-criteria.md)
- [K-0016 衡量 AI 采用：自评会高估，用任务级 usage 补](notes/K-0016-measuring-ai-adoption.md)
- [K-0018 双轨评测 + release gate：确定性测试管硬规则，LLM-as-judge 管定性](notes/K-0018-dual-track-eval-release-gate.md)

### Verification

- [K-0001 空集合断言必须显式](notes/K-0001-absence-assertions.md)
- [K-0002 静默失败比抛错更危险](notes/K-0002-silent-failure.md)
- [K-0003 “已完成”自述不可信，查副作用](notes/K-0003-false-completion.md)
- [K-0004 回归测试必须在旧代码上失败](notes/K-0004-regression-fails-on-old-code.md)
- [K-0008 工具接口要 poka-yoke](notes/K-0008-poka-yoke-tools.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](notes/K-0010-acceptance-eval-shadow.md)
- [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](notes/K-0011-deterministic-runtime-agent-dev-loop.md)
- [K-0012 RSI 只能改四样，eval 是刹车与天花板](notes/K-0012-rsi-eval-ceiling.md)
- [K-0014 AI 委派边界：可验证、低风险、定义清晰、无聊的活交出去](notes/K-0014-delegation-boundary.md)
- [K-0015 用 AI 越多越要防技能萎缩：监督仍靠技术判断](notes/K-0015-skill-atrophy-oversight.md)
- [K-0016 衡量 AI 采用：自评会高估，用任务级 usage 补](notes/K-0016-measuring-ai-adoption.md)
- [K-0018 双轨评测 + release gate：确定性测试管硬规则，LLM-as-judge 管定性](notes/K-0018-dual-track-eval-release-gate.md)
- [K-0017 记忆分三支柱 + 两个门：检索门决定取什么，合并门决定存什么](notes/K-0017-memory-three-pillars-gates.md)

### Agent runtime

- [K-0002 静默失败比抛错更危险](notes/K-0002-silent-failure.md)
- [K-0003 “已完成”自述不可信，查副作用](notes/K-0003-false-completion.md)
- [K-0007 先排除更简单的方案；默认 workflow](notes/K-0007-workflow-first-decision.md)
- [K-0008 工具接口要 poka-yoke](notes/K-0008-poka-yoke-tools.md)
- [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](notes/K-0009-evaluator-optimizer.md)
- [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](notes/K-0011-deterministic-runtime-agent-dev-loop.md)
- [K-0012 RSI 只能改四样，eval 是刹车与天花板](notes/K-0012-rsi-eval-ceiling.md)
- [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](notes/K-0013-rsi-three-criteria.md)
- [K-0014 AI 委派边界：可验证、低风险、定义清晰、无聊的活交出去](notes/K-0014-delegation-boundary.md)
- [K-0017 记忆分三支柱 + 两个门：检索门决定取什么，合并门决定存什么](notes/K-0017-memory-three-pillars-gates.md)
- [K-0018 双轨评测 + release gate：确定性测试管硬规则，LLM-as-judge 管定性](notes/K-0018-dual-track-eval-release-gate.md)
- [K-0019 别把产品建在模型会吞掉的层上：做触发/状态/工作项](notes/K-0019-dont-build-what-model-absorbs.md)

### Finance

- [K-0005 前视/样本内验证是假验证](notes/K-0005-lookahead-in-sample.md)
- [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](notes/K-0011-deterministic-runtime-agent-dev-loop.md)

### Engineering

- [K-0007 先排除更简单的方案；默认 workflow](notes/K-0007-workflow-first-decision.md)
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](notes/K-0010-acceptance-eval-shadow.md)
- [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](notes/K-0013-rsi-three-criteria.md)
- [K-0014 AI 委派边界：可验证、低风险、定义清晰、无聊的活交出去](notes/K-0014-delegation-boundary.md)
- [K-0015 用 AI 越多越要防技能萎缩：监督仍靠技术判断](notes/K-0015-skill-atrophy-oversight.md)
- [K-0016 衡量 AI 采用：自评会高估，用任务级 usage 补](notes/K-0016-measuring-ai-adoption.md)
- [K-0017 记忆分三支柱 + 两个门：检索门决定取什么，合并门决定存什么](notes/K-0017-memory-three-pillars-gates.md)
- [K-0019 别把产品建在模型会吞掉的层上：做触发/状态/工作项](notes/K-0019-dont-build-what-model-absorbs.md)

### Meta

- [K-0015 用 AI 越多越要防技能萎缩：监督仍靠技术判断](notes/K-0015-skill-atrophy-oversight.md)
- [K-0019 别把产品建在模型会吞掉的层上：做触发/状态/工作项](notes/K-0019-dont-build-what-model-absorbs.md)

### Hardware

- 暂无独立 K 卡；K-0004 在 `esp32_backend_v2` 有再遇记录；K-0007 可解释“确定性语音 pipeline + agent brain”的混合结构。

## 主题地图（MOC）

- [Eval](mocs/eval.md) — 先决定该不该用 agent/workflow，再保证断言、回归、验收与 shadow，最后看前视、RSI 天花板/三判据与 AI 采用度量。
- [Verification](mocs/verification.md) — 不信任 AI 自述的一页检查清单 + 工具接口/验收/shadow/高风险场景/eval gate + 监督/技能萎缩。
- [Agent Runtime](mocs/agent-runtime.md) — workflow-first 判据、RSI 四类改动、AI 委派边界、已建能力与待验证问题。

## 再遇视图

| K | 首次出现 | 再遇 | 次数 |
|---|---|---|---|
| K-0004 | 2026-09-05 · learns-to-quant 审计 | 2026-12-06 · esp32_backend_v2 mutation checks；；2026-12-21 · proof-pack FC-0007 回归 | 3 |
| K-0009 | 2026-12-18 · S-Building | 2026-12-20 · S-video(waku)：judge 只做定性维度 | 1 |
| K-0011 | 2026-12-18 · user conversation |；| 2 |
| K-0012 | 2026-12-19 · S-video(RSI) | 2026-12-20 · S-video(waku)：release gate = eval 天花板的代码形态 | 1 |
| K-0016 | 2026-12-20 · S-work || 1 |

> “再遇”不是重复阅读，而是同一个概念在另一个项目/来源里以可验证的形式再次出现。新增时追加到对应 K 卡的 `reencounters`，并更新此表。

## 预留 ID

当前无预留。分配新 K ID 前先看此表；预留给已在 `NEXT.md`/`MAP.md` 中承诺的卡，LP 完成/取消后释放。

## 已合并/拒绝的候选卡

| 候选 | 结论 | 合并到 |
|---|---|---|
| K-0006「评估必须先证明能抓到已知坏案例」 | 2026-12-13 复核判定为 K-0004 的 scope 变体：K-0004 已含 mutation/negative 规则，不建卡 | [K-0004](notes/K-0004-regression-fails-on-old-code.md) |

> K-0006 不建卡且号退役；后续新卡从 K-0007 起，避免与已讨论过的编号混淆。

## 待建 MOC

- Finance / Hardware：各自 ≥3 张 K 卡时再建，避免空地图（Finance 目前 2 张：K-0005、K-0011）。
- 新建 MOC 时同步更新本页与 `state.yaml` 的计数。
