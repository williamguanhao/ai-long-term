# Verification MOC

> 目标：不信任 AI 自述，用外部证据验证产出。更新：2026-12-20。
> 对应能力：T2 AI 产出验证 / T4 失败分析；学习路径：[spine/verification.md](../../spine/verification.md)。

## 一页检查清单

- 它真的运行了吗？命令/退出码/输出是什么？
- 它和已知正确实现/基线对照了吗？
- 空值、NaN、时区、单位、权限、成本边界呢？
- 数字能追溯到数据、公式、日期吗？
- 副作用（工具事件、DB、文件、网络）检查了吗？
- 回归测试在旧代码上会失败吗？
- 工具接口是否防呆、相似工具边界清楚？
- 验收标准是否在 build 前写死？是否有 shadow/回滚？
- 高风险场景生产路径是否确定性？agent 是否只在开发环或有 guardrail？
- 自改进/自动写入 memory/skills/code 是否过 keep/revert eval gate？
- 评测是否分轨：硬规则有确定性测试吗？定性维度才用 judge？改动是否过 release gate？
- 用 AI 后谁在监督？自己的技能/复核能力还够吗？
- 自评“提效”有任务级 usage/结果对照吗？
- 文档/README 与代码一致吗？

## 知识

- [K-0002 静默失败比抛错更危险](../notes/K-0002-silent-failure.md)
  空结果 ≠ 没结果；工具必须能让 agent 区分“无数据”和“工具坏了”。
- [K-0003 “已完成”自述不可信，查副作用](../notes/K-0003-false-completion.md)
  写操作看工具事件/DB，不读模型自述。
- [K-0004 回归测试必须在旧代码上失败](../notes/K-0004-regression-fails-on-old-code.md)
  修复的证明不是“新测试通过”，而是“旧代码失败 + 新代码通过”。
- [K-0008 工具接口要 poka-yoke](../notes/K-0008-poka-yoke-tools.md)
  工具调用错误往往静默复合；接口/schema 要防呆，边界要清楚。
- [K-0010 验收标准先写：生产同分布 eval + shadow mode](../notes/K-0010-acceptance-eval-shadow.md)
  先锁验收标准，用生产分布 eval，shadow mode 迭代；ground truth 也会错。
- [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](../notes/K-0011-deterministic-runtime-agent-dev-loop.md)
  高风险流程：确定性执行 + 验证/审计；agent 提改动，但需 eval/人审/回滚。
- [K-0012 RSI 只能改四样，eval 是刹车与天花板](../notes/K-0012-rsi-eval-ceiling.md)
  自改 memory/skills/code/model 必须过 keep/revert eval gate；弱评估器会被 hack。
- [K-0014 AI 委派边界：可验证、低风险、定义清晰、无聊的活交出去](../notes/K-0014-delegation-boundary.md)
  “可验证”是委派前提；设计/规划/品味/责任留给自己。
- [K-0015 用 AI 越多越要防技能萎缩：监督仍靠技术判断](../notes/K-0015-skill-atrophy-oversight.md)
  委派越多，监督能力越需要刻意维护；附带学习/师徒/craft 也有风险。
- [K-0016 衡量 AI 采用：自评会高估，用任务级 usage 补](../notes/K-0016-measuring-ai-adoption.md)
  自评 + 任务级 usage + 结果指标；相对份额不等于绝对产出。
- [K-0018 双轨评测 + release gate](../notes/K-0018-dual-track-eval-release-gate.md)
  硬规则写确定性测试，定性才用 judge；改动不过闸不发布；闸门本身也要被负例验证。
- [K-0017 记忆分三支柱 + 两个门](../notes/K-0017-memory-three-pillars-gates.md)
  检索门决定取什么、合并门决定存什么；写入要能被评测与回滚。

## 失败案例

- [eval/failure-cases.md](../../eval/failure-cases.md) — FC-0001…FC-0006
- [K-0001](../notes/K-0001-absence-assertions.md) 也是 verification 的一种：断言本身是否可信。

## 相关

- [knowledge/index.md](../index.md)
- [branches/finance-quant.md](../../branches/finance-quant.md)
- [branches/agent-harness.md](../../branches/agent-harness.md)
