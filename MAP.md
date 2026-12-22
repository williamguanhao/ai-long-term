# MAP — 主心骨、分支与优先级

> 更新：2026-12-20。方向层文件；状态在 `state.yaml`，当前动作在 `NEXT.md`。

## 北极星

能独立判断一个 AI 系统哪里不可靠，并用最小 eval 证明它是否变好；把这种判断力落到 agent、金融、硬件三个场景。

不是“会搭更多框架”，而是：

- 知道什么时候需要工程，什么时候不需要。
- 能把模糊问题变成可验证的系统。
- 能判断 AI 的结果是否真的正确。
- 知道哪些层该保留、哪些该删。

## 主心骨（可迁移能力）

| ID | 能力 | 知识地图 | 学习路径 | 练习场 | 现在 |
|---|---|---|---|---|---|
| T1 | Eval 设计与回归 | [eval](knowledge/mocs/eval.md) | [spine/eval.md](spine/eval.md) | agent-harness | agent 只有 3 case 且有假通过；backend v2 是标杆；新增验收/shadow 方法 K-0010；RSI eval 天花板/三判据 K-0012/K-0013；AI 采用度量 K-0016 |
| T2 | AI 产出验证 | [verification](knowledge/mocs/verification.md) | [spine/verification.md](spine/verification.md) | finance / agent / hardware | 已有 6 个失败案例；新增高风险 runtime 判据 K-0011；RSI eval gate K-0012；监督/技能萎缩 K-0015；需要变成回归与检查清单 |
| T3 | Agent runtime / context | [agent-runtime](knowledge/mocs/agent-runtime.md) | [spine/agent-runtime.md](spine/agent-runtime.md) | agent-harness | graph/multi-agent/MCP/memory/trace 已建；新增 workflow-first 判据 K-0007；RSI 四类改动 K-0012；AI 委派边界 K-0014；产品判断 K-0019；重点转向判断与测量 |
| T4 | 失败分析与可观测性 | verification + agent-runtime | [spine/verification.md](spine/verification.md) | agent / hardware | trace/checkpoint 已有；从 trace 到 postmortem 的习惯未成型 |

领域判断（金融/硬件）不单独成 spine；它落在分支的审计、门槛和真机证据里。

## 分支（练习场）


| 分支 | 项目 | 角色 | 状态 | 候选下一个 |
|---|---|---|---|---|
| A `agent-harness` | `my_mini_multi_agent` | 主心骨的练习场 | active | eval v0.2 |
| B `finance-quant` | `learns-to-quant` + `mini_fin_V0.1` | 领域判断 | maintenance | AUDIT P0 #1 |
| C `jarvis-hardware` | `capstone_mini_jarvis` + `esp32_backend_v2` | 具身/实时约束 | maintenance | F0 固件小修 / 设备内 eval |

规则：

- 一个 primary LP；一个 active track。其他 track 只做维护性小修（≤15 min/周）。
- Branch E 是工作证据分支，不占 WIP；证据为自述，待补 sanitized artifact。
- Branch F 是 community/enablement 分支，不占 WIP；社区活动 ≠ 业务 adoption/客户交付。
- 多入口：只有维护者写 canonical；外部入口读 `BRIEF.md`、写 capture。见 [SYNC.md](SYNC.md)。
- 分支不是身份；连续两周同一分支后，复盘优先轮换。
- 新领域先作为“候选分支”；出现 ≥3 次或有一个可做项目，才升级为 branch，否则进插件架。

## 优先级阶梯

1. 假通过 / 静默错误 / 错误数字。
2. 活跃声明缺少 eval 或证据。
3. 解锁某个分支的里程碑。
4. 新功能 / 新内容。
5. 工具、收藏、插件。

一条资料/一个想法要先回答：它是否改变上面的 1–3？不改变就进 later/park/reference。

## 队列

### P0（现在）

- `LP-2026-12-13-eval-v0.2`：agent eval 假通过 + 3→8 cases + 第一份 ledger + K-0001 证据升级 + K-0004 再遇（不建 K-0006）。见 `NEXT.md`。

### P1（接下来 2–4 周）

- finance：AUDIT P0 #1 CS01/DV01 + 旧代码会失败的回归测试；产出 K-0004 再遇。
- finance：AUDIT P0 #3 implied-vol 上界。
- finance：AUDIT P0 #7 lookahead/in-sample Kupiec；产出 K-0005 证据升级。
- agent：把 LEARNING_PATH 里的失败（ddgs 静默、tuple、JSON-safety）变成回归 case。

### P2（之后）

- hardware：F0 固件小修（Serial newline、deserializeJson 检查、secrets）。
- hardware：F3 流式播放；设备内端到端延迟/误识别 eval。
- finance：AUDIT P0 #4–7；mini_fin 的 risk_controls/max_positions；walk-forward。
- agent：delegation budget/steering/stall detection；trace replay；文档真相核对。
- finance/data：macro/news 数据接入（当前 mini_fin 没有 macro/news）。

### Parked / 插件架

- agent：async engine E2E、container sandbox、semantic memory、跨项目桥接。
- hardware：wake word、full-duplex、F5 UX、F6 Project C。
- 系统：Web dashboard、SRS/间隔重复、自动提醒、KB lint 脚本、Obsidian 图谱。
- 工程 hygiene：AI_longterm/learns-to-quant/mini_fin 的 git 初始化与密钥轮换（单独批准）。

## WIP 与复盘

- `NEXT.md` 永远只有一个 primary；最多一个 5 分钟复现问题。
- 低能量日选 `energy: shallow`；高能量日选 `deep`。
- 每周复盘 20 分钟，只问三个问题：
  1. 本周新增了什么可复现证据？
  2. 哪个假设被推翻/该删掉什么？
  3. 下周唯一重点是什么？
- 模型大版本更新时做一次“替换复盘”：哪些代码是为了解决旧问题？模型现在能否直接做？能否删掉复杂实现？

## 时间分配参考

底稿 [ai_agent_learning_principles.md](ai_agent_learning_principles.md) 建议：领域 35% / 真实项目 30% / 底层工程 20% / 新 AI 技术 15%。不强制按周打卡；用来防止把时间都花在追工具上。
