# Spine — AI 产出验证与失败分析

> 能力 T2/T4。知识地图：[knowledge/mocs/verification.md](../knowledge/mocs/verification.md)。失败案例：[eval/failure-cases.md](../eval/failure-cases.md)。
> 更新：2026-12-20。

## 一句话

不信任 AI 的自述，用外部副作用、数字追溯和旧代码会失败的回归测试来验证。

## 为什么是主心骨

AI 能写代码、能说“已完成”，但判断它是否真的正确是人的工作。文章的核心：人的价值从 implementation 转向 judgment/ownership。验证能力是 judgment 的实操部分。

## 常见失败模式（来自四个项目）

| 模式 | 例子 | 知识卡 |
|---|---|---|
| 假通过 | `expected_tools=[]` 被当成“不检查” | [K-0001](../knowledge/notes/K-0001-absence-assertions.md) |
| 静默失败 | ddgs 返回零行，agent 只能说搜索不工作 | [K-0002](../knowledge/notes/K-0002-silent-failure.md) |
| 谎报完成 | 1.5B 没调工具却说“已记下” | [K-0003](../knowledge/notes/K-0003-false-completion.md) |
| 静默错数 | CS01 与 DV01 恒等 | [K-0004](../knowledge/notes/K-0004-regression-fails-on-old-code.md) |
| 前视/样本内 | 当天 VaR 标当天违规；同样本 Kupiec | [K-0005](../knowledge/notes/K-0005-lookahead-in-sample.md) |
| 声明未执行 | mini_fin 的 risk_controls 只在 spec 里 | FC-0006（to-verify） |

## 检查清单

1. 运行它：命令、退出码、输出。
2. 对照基线/已知正确实现。
3. 边界：空值、NaN、时区、单位、权限、成本。
4. 数字追溯：数据 → 公式 → 日期 → 单位。
5. 副作用：工具事件、DB、文件、网络。
6. 回归：旧代码上失败吗？
7. 文档：README/状态与代码一致吗？
8. 声明：哪些是 verified，哪些是 reported/hypothesis？

## 当前水平 / 证据

- 已积累 6 个 failure case：2 个已修复/缓解（FC-0002、FC-0003），其余已排入队列或待复核。
- backend v2 的 mutation checks 是“验证验证器”的好样本。
- 弱点：验证多靠人肉审计；还没有把失败模式系统性地变成 eval case/检查清单。

## 待验证问题

- mini_fin 的 `risk_controls`/`max_positions` 到底有没有执行？（FC-0006，to-verify）
- 文档漂移（CHANGELOG/README/LEARNING_PATH）如何低成本检测？
- 如何把“AI 说了但没做”变成通用 guard，而不是每个项目重写？
- 自改进/自动写入 memory/skills/code 是否有 keep/revert eval gate 与回滚？
- 用 AI 多了，监督/验证技能如何保持（K-0015）？
- 可验证才委派：怎么判断任务真的可验证（K-0014）？
- 验证的边际收益在哪里停止？（不是所有东西都值得写测试）

## 资源

- AUDIT_PLAN.md（公开镜像略）
- MINI_JARVIS_FUSION_PLAN.md（公开镜像略） §1
- LEARNING_PATH.md（公开镜像略）
- [eval/failure-cases.md](../eval/failure-cases.md)
