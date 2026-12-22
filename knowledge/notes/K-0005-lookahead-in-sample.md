---
id: K-0005
title: 前视/样本内验证是假验证
type: failure-mode
domains: [finance, eval]
status: seed
evidence: code-read
created: 2026-12-13
updated: 2026-12-13
aliases: ["look-ahead bias", "in-sample Kupiec", "前视偏差", "样本内验证"]
origin: "learns-to-quant portfolio-risk audit"
first_seen:
  date: 2026-09-05
  kind: project
  ref: "learns-to-quant/AUDIT_PLAN.md P0 #7"
  note: "rolling VaR 含当天收益；Kupiec 用同样本历史 VaR"
reencounters: []
sources: []
related: [K-0004]
---
# 前视/样本内验证是假验证

> 首次出现：2026-09-05 · learns-to-quant/portfolio-risk · 再遇：暂无

## 主张

如果验证用到了决策时点不可得的信息，或者在同一批数据上拟合又验证，通过率没有意义。前视和样本内验证会系统性地高估策略/风险模型。

## 为什么重要

金融回测里最危险的错误不是亏钱，而是“看起来能赚钱/风险可控”。前视偏差和样本内 Kupiec 会把随机噪声包装成可交易结论，直接污染后续决策。

## 机制

- Rolling VaR 用包含当天收益的窗口算分位数，再用同一个 VaR 标记当天违规 → 前视。
- Kupiec 检验用同一样本的历史 VaR 作为预测 → 样本内，检验几乎必然“通过”。
- 修复：VaR 分位数 shift 一天；用 expanding-window 的 out-of-sample VaR，通过 `var_override` 传入 Kupiec。

## 证据

- `~/Desktop/coding-projects/learns-to-quant/AUDIT_PLAN.md` P0 #7（`portfolio-risk-management/scripts/build_analysis.py:159,329`）
- 相关 failure case：[FC-0005](../../eval/failure-cases.md)

## 做法/检查

- 每个特征/信号/风险估计，问：这个数字在决策时点真的可得吗？
- 时间序列切分：train/validation/test 按时间，不随机打乱。
- 参数搜索只在 train；验证只在 out-of-sample。
- 任何“预测 vs 实现”的对照，确认预测发生在实现之前。
- 记录 as-of date / point-in-time 数据版本。

## 边界

样本内指标可以作为诊断（模型是否拟合），不能作为泛化证据。前视检查要看数据修订（ALFRED/vintage），不只是时间戳。

## 我何时会再用到

- 回测、walk-forward、风险模型验证。
- 任何“用未来信息算当前信号”的特征工程。
- Agent 的 eval：用未来模型/未来工具的结果评估当前版本，也是前视。

## 相关

- [K-0004 回归测试必须在旧代码上失败](K-0004-regression-fails-on-old-code.md)
