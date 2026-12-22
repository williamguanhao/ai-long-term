# Failure Cases — AI 产出问题库

> 每次抓到 AI 产出的缺陷，记一条。FC 是证据，K 卡是可迁移结论。
> 状态：open | fixed | mitigated | pending | to-verify。
> 新增/更新后同步 [knowledge/index.md](../knowledge/index.md) 和相关 K 卡。

## 模板

```
## FC-XXXX — 一句话
- 日期/来源：
- AI 产出了什么：
- 怎么发现的：
- 根因：
- 修复/回归：
- 可迁移教训：
- 状态：
```

---

## FC-0001 — no_tool case 假通过

- 日期/来源：2026-12-13 · my_mini_multi_agent `mini_agent/eval/`
- AI 产出了什么：`no_tool` 用例期望不调用任何工具，但 eval 对任何工具调用都判通过。
- 怎么发现的：代码阅读；`EvalCase.expected_tools` 默认 `[]`，`check_tools` 在空列表时 `return True`。
- 根因：空列表被重载为“不检查工具”；`None` 与 `[]` 没有区分。
- 修复/回归：计划在 LP-2026-12-13-eval-v0.2 中改 `None`/`[]` 语义；做 mutation check（旧逻辑下 no_tool 必须失败）。
- 可迁移教训：[K-0001](../knowledge/notes/K-0001-absence-assertions.md)
- 状态：open（已排入 P0）

## FC-0002 — web_search 静默返回零结果

- 日期/来源：2026-09-13 · my_mini_multi_agent `LEARNING_PATH.md:32-44`
- AI 产出了什么：`web_search` 对每个查询都返回“No results”，agent 只能说“搜索不工作”。
- 怎么发现的：端到端验证；`duckduckgo_search` 改名 `ddgs` 后旧后端静默返回零行。
- 根因：库不抛错；工具层把空行当正常结果；没有区分“无结果/工具坏了”。
- 修复/回归：迁移 `ddgs>=9`；错误信息区分；端到端验证。
- 可迁移教训：[K-0002](../knowledge/notes/K-0002-silent-failure.md)
- 状态：fixed

## FC-0003 — 1.5B 没调工具却说“已记下”

- 日期/来源：2026-12-05 · ESP32 `MINI_JARVIS_FUSION_PLAN.md` §1
- AI 产出了什么：qwen2.5:1.5b + 4 工具，64 次里 0 次工具调用，却口头说“已记下”。
- 怎么发现的：工具事件/数据库检查；没有写入却出现完成话术。
- 根因：小模型无法可靠工具调用；缺少完成声明的外部校验/兜底。
- 修复/回归：MiniMax 过线并采用；后端加防谎报兜底；eval 加“如实拒绝”用例；57/57 工具选择。
- 可迁移教训：[K-0003](../knowledge/notes/K-0003-false-completion.md)
- 状态：mitigated（真机语音实测仍未做）

## FC-0004 — CS01 与 DV01 数学恒等

- 日期/来源：2026-09-05 · learns-to-quant `AUDIT_PLAN.md` P0 #1（`us-rate-term-structure/src/risk.py:61`）
- AI 产出了什么：`cs01()` 和 `dv01()` 对同一条 zero curve 做 bump，结果恒等；文档却把它们当两个风险指标。
- 怎么发现的：审计阅读代码；两个函数共享 bump 曲线。
- 根因：没有独立的 spread layer；测试没有断言两者不同。
- 修复/回归：CS01 用独立 spread 层；先写 `cs01 != dv01` 的测试，确认旧代码失败，再修；更新 docstring/README。
- 可迁移教训：[K-0004](../knowledge/notes/K-0004-regression-fails-on-old-code.md)
- 状态：pending（审计已批准，未实施）

## FC-0005 — rolling VaR 前视 + Kupiec 样本内

- 日期/来源：2026-09-05 · learns-to-quant `AUDIT_PLAN.md` P0 #7（`portfolio-risk-management/scripts/build_analysis.py:159,329`）
- AI 产出了什么：rolling VaR 用含当天收益的窗口，再用同一个 VaR 标记当天违规；Kupiec 用同一样本的历史 VaR 做回测。
- 怎么发现的：审计代码；分位数窗口与违规标记同日；`kupiec_pof` 使用同一批数据。
- 根因：前视偏差 + 样本内验证；测试没有覆盖时间边界。
- 修复/回归：VaR 分位数 shift 一天；用 expanding-window out-of-sample VaR，通过 `var_override` 传给 Kupiec；加时间边界测试。
- 可迁移教训：[K-0005](../knowledge/notes/K-0005-lookahead-in-sample.md)
- 状态：pending（审计已批准，未实施）

## FC-0006 — mini_fin 声明了 risk_controls 但未执行（to-verify）

- 日期/来源：2026-12-13 · mini_fin_V0.1 探索报告（`engine/backtest_engine.py`、spec/schema）
- AI 产出了什么：spec 声明 stop loss/take profit/max holding days/rebalance/max_position_pct/borrow_cost_bps；实现据报道未执行；`max_positions` 据报道截断除数而非持仓数。
- 怎么发现的：探索性代码阅读；尚未逐行复验。
- 根因（假设）：spec 与实现漂移；声明性配置没有对应的执行/测试。
- 修复/回归：先写一个“设置 stop loss 后行为应改变”的测试，确认旧代码失败；再决定执行或删除声明；修 `max_positions` 的持仓数逻辑。
- 可迁移教训：暂不建 K 卡；如果确认，候选“声明必须被执行或被删除”。
- 状态：to-verify

---

## FC-0007 — Client Scenario Studio engine 发布的 `$m` fact 没除以 1e6

- 日期/来源：2026-12-21 · `Client-Scenario-Studio (public repo)/demo/src/engine.js`（`pushPnlFacts`）；AI（ZCode 会话）写的代码
- AI 产出了什么：engine 给每个 P&L 发布两个 fact——美元值和以百万为单位的值。`*_pnl_m` 的 `value` 已除以 1e6，但给人和 LLM 看的文本 `text` 把美元值直接送进了 `fmtMoneyM`，组合 P&L 显示为 `-$3230575.49m`（应为 `-$3.23m`，差 1e6 倍）。这个文本正是允许 LLM 引用进客户简报的数字来源。
- 怎么发现的：不是 eval。应要求演示“Copilot 草稿长什么样”时，我逐条打印 engine 发布的 41 个 facts 并人工读了一遍，这个数一眼不对。当时 eval 全绿（41/41 cases、26/26 mutants）——没有任何 case 检查这个字段。
- 根因：(1) 单位换算写了两遍（`value` 一处、`text` 一处），没有单一来源；(2) 没有任何 case 断言 `$m` 文本——eval 只检查了美元 fact 和 P&L 恒等式，百万格式的 fact 是“发布了但没人看”的输出；(3) 浏览器 smoke 走了 happy path 和失败路径，但没有逐个读 KPI 和表格里的数字。
- 修复/回归：先加 E15（每个 `*_pnl_m` 文本 = 对应美元 fact / 1e6，容差 0.005，且以 `m` 结尾）——在旧代码上失败（`-3230575.49` vs `-3.23`）；再把 `fmtMoneyM(pnl)` 改成 `fmtMoneyM(pnl / 1e6)`；加 mutant M27（把修复改回去），确认被 E15 消灭。结果 42/42、27/27，559 ms（[ledger](../Client-Scenario-Studio (public repo)/eval/ledger.md)）。
- 可迁移教训：(a) 发布给下游引用的每个字段都要有断言，包括同一数字的不同单位——`value` 对不代表 `text` 对；(b) eval 全绿不等于输出对：人工通读一遍真实输出是最便宜的最后一道检查；(c) 单位换算只做一次，文本从已换算的 value 派生，不从原始值再算一遍。→ [K-0004](../knowledge/notes/K-0004-regression-fails-on-old-code.md)（回归先在旧代码上失败）
- 状态：fixed（2026-12-21）；修复后的构建上浏览器 smoke 未重跑

---

## FC-0008 — Excel 镜像的 prompt 公式用了 `_xlfn.TEXTJOIN`，在用户的查看器里解析失败

- 日期/来源：2026-12-21 · `Client-Scenario-Studio (public repo)/excel/client-scenario-engine.xlsx` Facts 页 B19；AI（ZCode 会话）写的公式
- AI 产出了什么：Copilot 提示词单元格用 `=_xlfn.TEXTJOIN(CHAR(10),FALSE,H5:H17)&CHAR(10)&_xlfn.TEXTJOIN(…)` 拼接 55 行。TEXTJOIN 是较新函数，xlsx 内部存储名带 `_xlfn.` 前缀——真实 Excel 和 LibreOffice（我的重算工具链）都能解析并算出逐字符正确的 prompt；用户的查看器（WPS/在线预览类引擎）不认这个前缀，参数表被解析错，报"CHAR 要求其参数返回的数字处于有效范围内"。
- 怎么发现的：用户在真实查看器里打开就报错——不是我的工具链（openpyxl 读的是缓存值，LibreOffice 重算正常，eval 与本文件无关）。
- 根因：验证环境只有我自己的工具链，没有覆盖"用户实际打开文件的方式"；`_xlfn.` 是 Excel 的存储约定，不是跨引擎兼容写法。
- 修复/回归：改为纯 `&` 连接 + `CHAR(10)`（古老函数，全引擎支持），共 55 个引用；重建后 3 个情景 prompt 与 engine 输出逐字符 diff 通过、recalc 0 错误、`xlsx.py validate` 通过。回归 = 既有的"prompt 与 buildPrompt 逐字符一致"diff（每次重建都跑）。
- 可迁移教训：(a) 交付物的验收环境必须包含用户的真实查看器，"我的工具链全绿"只覆盖我这边（K-0003（公开镜像略） 的变体：副作用在用户环境里查）；(b) 兼容性优先时用最老的函数组合（`&`、`CHAR`），新函数先问"用户的引擎认不认"；(c) 用户报告的报错定位在 CHAR 上，但根因在前面的函数名——错误信息指向的地方往往不是坏的地方。
- 状态：fixed（2026-12-21）
