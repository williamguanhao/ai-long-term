---
id: K-0010
title: 验收标准先写：生产同分布 eval + shadow mode
type: method
domains: [eval, agent-runtime, engineering]
status: seed
evidence: source-claim
created: 2026-12-18
updated: 2026-12-18
aliases: ["acceptance criteria first", "production-like evals", "shadow mode", "验收标准先写", "影子模式", "hillclimb", "FDE playbook"]
origin: "Anthropic — How Anthropic's engineers turn ideas into AI agents (2026-12-07)"
first_seen:
  date: 2026-12-18
  kind: source
  ref: "sources/S-2026-12-18-how-anthropics-engineers-turn-ideas-into-ai-agents.md"
  note: "5 阶段 13 步；先锁验收标准；生产同分布 eval；shadow mode；trace 聚类迭代"
reencounters:
sources: ["../../sources/S-2026-12-18-how-anthropics-engineers-turn-ideas-into-ai-agents.md"]
related: [K-0004, K-0009, K-0011, K-0012, K-0013]
---
# 验收标准先写：生产同分布 eval + shadow mode

> 首次出现：2026-12-18 · Anthropic FDE playbook · 再遇：

## 主张

做 agent/自动化之前，先把可观察的验收标准写成文字并与审批者对齐；用生产同分布的数据/快照做 eval；尽早进入 shadow mode，用 trace/失败聚类迭代；再 rollout、设 owner/rollback。

## 为什么重要

在低容错组织里，上线需要可证明、可审计、可回滚。不断移动的标准是 go-live 延迟的常见原因；只靠离线调优的系统会在真实分布上翻车。

## 机制/做法

- 五阶段：prioritize → discover/design → build/evaluate/prove → go live → sustain。
- 先观察现有流程、抓 baseline；写 Agent Requirement Document。
- 验收标准在 build 前书面写死，是门槛不是天花板；锁定后再做生产测试。
- Eval 用生产同分布快照/mock MCP；冻结 agent 实际看到的输入；保留 rationale 不只 label；版本化/lock eval set，留 held-out。
- Hillclimb：跑全量 eval → 读 trace → 聚类失败 → 改 prompt/tool/skill → 重跑查回归；设预算与停止规则。
- Shadow mode：让 agent 在真实流量上跑但不执行动作，SME 并排打分；越早越好；注意 ground truth 也可能错。
- 上线：phased rollout、rollback、named owner、runbooks；模型升级照常过 eval 套件；SOP 与 agent 指令双向同步。

## 证据

- [S-FDE](../../sources/S-2026-12-18-how-anthropics-engineers-turn-ideas-into-ai-agents.md)（2026-12-07）：五阶段/十三步、验收标准、生产 eval、shadow mode、rollout。
- `reported`（第一方经验总结，无独立量化数据）；待在自己的项目里简化验证。

## 边界/反例

- 不是每个低风险原型都需要完整五阶段；按风险/规模裁剪。
- Shadow mode 需要真实流量/SME 评分能力；个人项目可先用历史 case 模拟。
- Eval 标签/ground truth 会错；保留 rationale、抽查、版本化。
- 验收标准不是“只过线就行”，也不要无限加码；变更要显式记录。

## 我何时会再用到

- 把 agent/工作流从 prototype 推到生产。
- 银行/金融/风控的验收与审计设计。
- 给 mini_agent 的 eval 升级（当前 LP 之后可参考）。

## 相关

- [K-0004 回归测试必须在旧代码上失败](K-0004-regression-fails-on-old-code.md)
- [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](K-0009-evaluator-optimizer.md)
- [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](K-0011-deterministic-runtime-agent-dev-loop.md)
- [K-0012 RSI 只能改四样，eval 是刹车与天花板](K-0012-rsi-eval-ceiling.md)
- [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](K-0013-rsi-three-criteria.md)
