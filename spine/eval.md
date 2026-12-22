# Spine — Eval 设计与回归

> 能力 T1。知识地图：[knowledge/mocs/eval.md](../knowledge/mocs/eval.md)。练习场：[branches/agent-harness.md](../branches/agent-harness.md)。
> 更新：2026-12-20。

## 一句话

用最小成本判断系统是否变好，并且不让 eval 自己变成假通过。

## 为什么是主心骨

文章把 evaluation 列为最值得长期投资的能力之一。模型越来越会“说完成了”，但任务是否真的完成、方案是否真的更好，只能由可复现的评估回答。Eval 也是唯一能跨模型、跨框架迁移的判断力。

## 我现在的水平 / 证据

- `esp32_backend_v2`：250 个 pytest、38/38 mutation、57/57 工具选择、STT 97%、端到端 4.3 s。这是目前最扎实的样本。
- `my_mini_multi_agent`：3 个 case；`no_tool` 假通过；exact-match 评分；真实模型运行不在 CI。
- `learns-to-quant`：各项目有测试，但审计发现三个测试把 bug 固化了。
- `mini_fin`：28 个 unittest，偏教科书正确性；没有 walk-forward/benchmark 质量评估。

## 原则

1. **先量再建**：新功能/新模型先过门槛，再写更多代码。
2. **Outcome 优先**：先看任务是否完成，再看轨迹/措辞。
3. **Negative case**：至少有一个“应该失败”的用例；否则通过率不可信。
4. **Mutation check**：评估器自身要能被故意改坏代码触发。
5. **回归在旧代码上失败**：修复的证明是旧代码失败 + 新代码通过。
6. **记录配置**：模型、prompt、工具集、日期、成本/延迟。
7. **<5 分钟**：单次 eval 必须便宜；贵 eval 只在门禁/发布时跑。
8. **离线优先**：CI 用 fake；真实模型运行单独标记。

## 待验证问题

- 多 agent delegation 的最小 eval：outcome、子任务轨迹、还是两者？
- 如何给“等价但不同”的轨迹评分，避免 exact-match 脆弱？
- 金融数字如何做独立实现对照，而不是共用同一份公式代码？
- 语音链路如何把 STT 错误、工具选择、延迟放进同一个 eval？
- eval 的维护成本如何不随时间爆炸？
- RSI/自改进：memory/skills/code 的改动如何过 keep/revert eval gate？
- 用 cheap score / mistakes caught / repeats daily 三判据给当前项目打分，哪些通过？
- 自评提效与任务级 usage/outcome 指标怎么一起量（K-0016）？

## 当前练习

- `LP-2026-12-13-eval-v0.2`：修 `no_tool` 假通过，扩到 8 个 case，产出第一份 ledger、K-0001 证据升级 + K-0004 再遇（K-0006 复核为重复，不建）。见 [NEXT.md](../NEXT.md)。
- 之后：AUDIT P0 #1/#3 的回归测试；设备内端到端延迟 eval。

## 资源

- mini_agent/eval/runner.py（公开镜像略）
- mini_agent/eval/cases.py（公开镜像略）
- esp32_backend_v2/eval/reports/（公开镜像略）
- [eval/README.md](../eval/README.md)、[eval/ledger.md](../eval/ledger.md)
