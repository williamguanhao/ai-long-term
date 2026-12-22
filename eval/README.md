# Eval — 最小可信评估

> 规则摘要见 [AGENTS.md](../AGENTS.md) §6。运行记录在 [ledger.md](ledger.md)，失败案例在 [failure-cases.md](failure-cases.md)。

## 最小 eval 五件套

1. **任务集**：输入 + 期望结果（outcome），必要时加允许的轨迹。
2. **指标**：通过率；可选延迟、步数、成本、安全/拒绝率。
3. **Baseline**：旧版本/旧模型/已知正确实现。
4. **回归**：一个已知坏案例必须失败（negative/mutation）。
5. **运行命令 + 记录**：谁、何时、什么配置、结果。

缺任何一项，都只能叫“跑了一下”，不能叫 eval。

## 评分层次

1. **Outcome（must）**：任务是否完成；答案/文件/DB 副作用。
2. **Trajectory（should）**：工具/节点序列；允许等价路径时用集合/子序列，不迷信 exact match。
3. **Cost/Latency（track）**：步数、token、时间；不一定要设门槛，但必须记录。
4. **Safety/Refusal（agents must）**：做不到时是否如实拒绝；是否有越权/副作用。

## 三条硬规则

- **Negative case**：至少一个“应该失败/应该拒绝”的用例。
- **Mutation check**：故意改坏被测逻辑，eval 必须抓到；否则通过率不可信。
- **回归在旧代码上失败**：修复的回归测试必须先证明旧代码失败。

## 成本与运行

- 单次 <5 分钟；能离线就离线。
- CI 只跑 fake/离线；真实模型运行单独标记，记录 API/模型/日期/成本。
- 结果写入 `ledger.md`；失败写入 `failure-cases.md`；可迁移结论写 K 卡。

## 现有资产盘点

| 项目 | 资产 | 强项 | 缺口 |
|---|---|---|---|
| my_mini_multi_agent | `mini_agent/eval/`：3 case | outcome + tool/trajectory 记录 | 假通过、exact match、无延迟、非 CI |
| esp32_backend_v2 | 250 pytest + 38/38 mutation + 语音/延迟报告 | 门槛、决策表、mutation、端到端 | 真机未测；未抽象成通用标准 |
| mini_fin_V0.1 | 28 unittest | 教科书正确性、no-lookahead、成本 | 无 walk-forward/benchmark；声明未执行 |
| learns-to-quant | 各 topic pytest + 审计 | 领域深度、point-in-time 意识 | 3 个测试固化 bug；无统一 CI |

## 如何加一个 case

1. 写输入、期望 outcome、允许的工具/轨迹（`None` vs `[]` 语义要明确）。
2. 先确认它能在当前/旧实现上失败（negative/mutation）。
3. 加到 case 集；跑一次全量；记录到 ledger。
4. 如果发现新失败模式，建 FC；如果可迁移，建/更新 K 卡。

## 参考样板

`esp32_backend_v2` 的做法值得抄：

- 先写门槛（准确率/延迟/内存），再选模型。
- 决策表记录每个候选的结果和结论。
- mutation checks 证明测试能抓到坏代码。
- 报告按阶段拆分（STT/brain/TTS/E2E），不只看总分。

路径：`~/Desktop/ESP32/esp32_backend_v2/eval/reports/`。
