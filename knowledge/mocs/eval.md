# Eval MOC

> 目标：用最小成本判断系统是否变好。更新：2026-12-20。
> 对应能力：[T1 Eval 设计与回归](../../MAP.md)；学习路径：[spine/eval.md](../../spine/eval.md)。

## 学习顺序

1. [K-0007 先排除更简单的方案；默认 workflow](../notes/K-0007-workflow-first-decision.md)
   先决定该不该用 agent，再谈 eval：默认 workflow/确定性，agent 只在判断密集处。
2. [K-0010 验收标准先写：生产同分布 eval + shadow mode](../notes/K-0010-acceptance-eval-shadow.md)
   验收标准先于构建；eval 用生产同分布；shadow mode 迭代；trace 聚类失败。
3. [K-0012 RSI 只能改四样，eval 是刹车与天花板](../notes/K-0012-rsi-eval-ceiling.md)
   自改进只改 memory/skills/code/model；eval 是刹车/天花板：keep or revert。
4. [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](../notes/K-0013-rsi-three-criteria.md)
   选用例/项目前先过三条：便宜评分、错误可抓、每天重复。
5. [K-0018 双轨评测 + release gate：确定性测试管硬规则，LLM-as-judge 管定性](../notes/K-0018-dual-track-eval-release-gate.md)
   能写测试的维度不交给 judge；改动（prompt/model config/tool/RAG）不过闸不发布。
6. [K-0001 空集合断言必须显式](../notes/K-0001-absence-assertions.md)
   保证 eval 自己不会假通过：`None` 和 `[]` 的语义要分开。
7. [K-0004 回归测试必须在旧代码上失败](../notes/K-0004-regression-fails-on-old-code.md)
   保证回归真的锁定 bug；mutation check 是同一原则的加强版。
8. [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](../notes/K-0009-evaluator-optimizer.md)
   generator/evaluator 循环不是默认；没有标准/baseline 就只是转移不可信判断。
9. [K-0005 前视/样本内验证是假验证](../notes/K-0005-lookahead-in-sample.md)
   金融场景里，验证集的时间边界和样本边界同样会制造假通过。
10. [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](../notes/K-0011-deterministic-runtime-agent-dev-loop.md)
   高风险落地：生产确定性、agent 用于开发迭代，但仍需 eval/审阅/回滚。
11. [K-0016 衡量 AI 采用：自评会高估，用任务级 usage 补](../notes/K-0016-measuring-ai-adoption.md)
   自评、任务级 usage、结果指标三层分开；相对份额不等于绝对产出。

> 合并记录：2026-12-13 计划过 K-0006「评估先证明能抓到已知坏案例」，复核判定为 K-0004 的 scope 变体，不建卡；mutation/negative 规则见 K-0004。

## 待解问题

- 多 agent delegation 的最小 eval 是什么？outcome 够不够，还是必须看子任务轨迹？
- trajectory 评分如何避免 exact-match 的脆弱？哪些步骤可以等价替换？
- 金融数字如何做独立实现对照（不共用同一公式代码）？
- 真实模型 eval 的成本/延迟如何进入门槛，而不是只记录？
- workflow vs agent 的总成本怎么量（含错误、复核、重试、延迟）？
- 个人项目没有 live 流量时，如何用历史 case 模拟 shadow mode？
- RSI 自改进：memory/skills/code 的改动如何过 keep/revert eval gate 并版本化？
- release gate 的判定标准是什么：judge 分数阈值还是人工放行？mini_agent 能否做最小版（确定性 case 先行，judge 只加一个维度）？（K-0018）
- waku-agent 的确定性测试在旧代码上会失败吗？（K-0004 复核，仓库未 clone）
- cheap score / mistakes caught / repeats daily 三判据给 mini_agent、mini_fin、Jarvis 各打多少？
- 自评提效与任务级 usage/outcome 指标怎么一起记，避免“感觉很快”？

## 相关

- [eval/README.md](../../eval/README.md) — 最小 eval 五件套与现有资产
- [eval/ledger.md](../../eval/ledger.md) — 运行记录
- [branches/agent-harness.md](../../branches/agent-harness.md) — 当前练习场
- [knowledge/index.md](../index.md)
