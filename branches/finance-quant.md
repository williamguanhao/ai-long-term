# Branch B — finance-quant

> 项目：
> - `~/Desktop/coding-projects/learns-to-quant`（深度/审计）
> - `~/Desktop/coding-projects/mini_fin_V0.1`（端到端编排原型）
> 角色：领域判断。状态：maintenance。最后核对：2026-12-13（据仓库文档，未逐项复验）。

## 一句话

两个仓库是两层，不是一套：`learns-to-quant` 是 topic 级深度与审计，`mini_fin_V0.1` 是一次性的端到端多 agent 原型。暂不合并。

## 已验证现状

### learns-to-quant

- 12 个 topic 子项目 + 共享 `financial_data_loader/` + cloned `backtester/`。
- 每个 topic 有 README/src/tests/data/output；部分有 web/notebooks/docs。
- `AUDIT_PLAN.md`：2026-09-05，状态“approved as direction, NOT yet implemented”；7 个 P0 静默错误 + P1 卫生 + P2 方向。
- 审计覆盖 6 个较老项目；后续的 Bayesian/SABR/sector/self-learning/world-monitor 不在其中。
- 没有 git；`market-reader/.env` 有明文 FRED key（审计指出，推送前需轮换）。
- 优秀惯例：README-as-dossier、stage narrative（Concept → Lesson → verified numbers → code path）、P0/P1/P2 审计、experiment ledger、“Honest limitations”。

### mini_fin_V0.1

- CLI 多 agent：`main.py`、LangGraph `graph.py` + fallback、8 个 agents、engine、dsl、schemas、tests。
- 组件：macro **没有**；indicators 只有 SMA/EMA/RSI；backtest 是 pandas/numpy long/flat，`position.shift(1)`、成本、70/30 split；risk engine 只有 correlation/equal-weight vol/drawdown；pricing 是 BS/CRR；news **没有**，data 只有 yfinance + synthetic fallback。
- 28 个 unittest，覆盖教科书 BS/put-call parity、binomial bounds、no-lookahead、成本敏感性、point-in-time clamp、DSL、3 个端到端 CLI。
- `risk_controls`（stop loss/take profit/max holding days 等）在 spec 里声明，但代码未执行；`max_positions` 据探索报告是截断除数而非持仓数（to-verify）。
- 没有 git；文件集中在 2026-08-23 一次性会话；无 walk-forward/benchmark/alpha/beta。

## 当前缺口

1. **P0 静默错数**：CS01=DV01、seasoned bond DF=1、implied-vol 上界、A-share 涨跌幅、sanitization bypass、Hurst 阈值 no-op、VaR look-ahead/in-sample Kupiec。多个测试把 bug 固化了。
2. **mini_fin 的声明与现实不一致**：risk_controls 未执行；macro/news 缺失；risk agent 没有被 orchestrator 路由。
3. **验证质量**：没有 walk-forward、benchmark、成本/容量、survivorship；backtest 只有单一 70/30。
4. **工程 hygiene**：两个仓库都没有 git；明文 key；缺少统一 CI。

## 相关知识

| 知识 | 关系 | 证据 |
|---|---|---|
| [K-0004 回归测试必须在旧代码上失败](../knowledge/notes/K-0004-regression-fails-on-old-code.md) | 首次出现于 AUDIT_PLAN 的 P0 要求 | `AUDIT_PLAN.md` P0 标题 |
| [K-0005 前视/样本内验证是假验证](../knowledge/notes/K-0005-lookahead-in-sample.md) | 首次出现于 portfolio-risk 审计 | `AUDIT_PLAN.md` P0 #7 |
| [K-0001 空集合断言必须显式](../knowledge/notes/K-0001-absence-assertions.md) | 可迁移到“无违规/无持仓”断言 | 由 agent eval 首次出现 |
| [K-0007 先排除更简单的方案；默认 workflow](../knowledge/notes/K-0007-workflow-first-decision.md) | 高风险流程默认确定性 workflow | S-FDE / S-Building |
| [K-0010 验收标准先写：生产同分布 eval + shadow mode](../knowledge/notes/K-0010-acceptance-eval-shadow.md) | 金融流程的验收/shadow | S-FDE |
| [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](../knowledge/notes/K-0011-deterministic-runtime-agent-dev-loop.md) | 用户实践判断；待在本分支验证 | user conversation（hypothesis） |
| [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](../knowledge/notes/K-0013-rsi-three-criteria.md) | 用三判据筛金融用例：便宜评分、错误可抓、周期重复 | S-video |

## 本项目再遇

| 知识 | 首次出现 | 在本项目再遇 | 证据 |
|---|---|---|---|
| K-0004 | 2026-09-05 · 本项目 AUDIT_PLAN | —（首次） | AUDIT_PLAN P0 标题 |
| K-0005 | 2026-09-05 · 本项目 P0 #7 | —（首次） | portfolio-risk 审计 |
| K-0001 | 2026-12-13 · agent eval | 待发生：VaR 违规/空持仓断言 | — |
| K-0011 | 2026-12-18 · 用户实践 | 待发生：mini_fin workflow-first 分层 | — |

## 候选学习点（按优先级）

1. **AUDIT P0 #1（P1，deep，60–90 min）**：CS01 用独立 spread layer；先写 `cs01 != dv01` 的测试，确认旧代码失败，再修。产出：回归测试 + K-0004 再遇。
2. **AUDIT P0 #3（P1，deep）**：implied-vol 上界按 call/put 分开；测试一个套利违反价格。
3. **AUDIT P0 #7（P1，deep）**：rolling VaR shift 一天 + out-of-sample Kupiec；产出：前视回归 + K-0005 证据升级。
4. **mini_fin 声明对齐（P2，shallow/deep）**：先验证 `risk_controls`/`max_positions`，再决定执行或删除；补测试。
5. **walk-forward harness（P2，deep）**：在 learns-to-quant 的 risk/backtest 上做 expanding-window。
6. **macro/news 数据（P2/Parked）**：mini_fin 当前没有；先定义 point-in-time 与缓存策略，再接入。
7. **git init + key rotation（P2 hygiene，需单独批准）**。
8. **workflow-first 分层（候选，未排期）**：给 mini_fin 的决策链画“确定性 vs 判断密集”边界；记录迭代时间/缺陷率，升级 K-0011 证据。
9. **RSI 三判据筛用例（候选，未排期）**：给 mini_fin / learns-to-quant 的候选用例打 cheap score / mistakes caught / repeats daily，先筛再投入。

## 证据路径

- `~/Desktop/coding-projects/learns-to-quant/AUDIT_PLAN.md`
- `~/Desktop/coding-projects/learns-to-quant/README.md`
- `~/Desktop/coding-projects/learns-to-quant/us-rate-term-structure/LEARNING_PATH.md`
- `~/Desktop/coding-projects/learns-to-quant/self-learning-trading/knowledge/LEARNINGS.md`
- `~/Desktop/coding-projects/mini_fin_V0.1/README.md`
- `~/Desktop/coding-projects/mini_fin_V0.1/engine/backtest_engine.py`
- `~/Desktop/coding-projects/mini_fin_V0.1/agents/risk_agent.py`
