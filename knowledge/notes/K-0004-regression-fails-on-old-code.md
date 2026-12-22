---
id: K-0004
title: 回归测试必须在旧代码上失败
type: method
domains: [eval, verification]
status: growing
evidence: project-record
created: 2026-12-13
updated: 2026-12-21
aliases: ["regression fails on old code", "回归测试先失败", "mutation check"]
origin: "learns-to-quant audit + esp32_backend_v2 mutation checks"
first_seen:
  date: 2026-09-05
  kind: project
  ref: "learns-to-quant/AUDIT_PLAN.md P0"
  note: "P0 要求 fix + regression test that fails on old behavior"
reencounters:
  - date: 2026-12-06
    kind: project
    ref: "ESP32/esp32_backend_v2/eval/reports/"
    note: "38/38 mutation checks caught；同一原则用在测试套件级别"
  - date: 2026-12-20
    kind: project
    ref: "Client-Scenario-Studio (public repo)/eval/run_eval.mjs"
    note: "Client Scenario Studio eval：26 个单点 mutant（符号翻转、关闭 entitlement/staleness/limits、去 four-eyes、去 export gate、关 validator）26/26 被消灭；'被谁消灭'只统计在真实代码上通过的 case，避免坏 baseline 虚增 kill；第一次运行 golden test 就抓到 engine 100× coupon bug（AI 写的代码）"
  - date: 2026-12-21
    kind: project
    ref: "eval/failure-cases.md（FC-0007）"
    note: "proof-pack 第二个 engine bug（$m fact 文本未除以 1e6）不是 eval 抓到的，而是人工通读 engine 发布的 facts 发现的；修复前先加回归 E15 并确认旧代码失败，再加 mutant M27（复现旧代码）→ 42/42、27/27。新意：eval 全绿不等于输出全对；发布给下游的每个字段（含同一数字的不同单位）都要有断言"
sources: []
related: [K-0001, K-0005]
---
# 回归测试必须在旧代码上失败

> 首次出现：2026-09-05 · learns-to-quant 审计 · 再遇：2026-12-06 · esp32_backend_v2 变异检查；；2026-12-21 · proof-pack FC-0007 回归

## 主张

修 bug 时，回归测试必须先证明它能在旧代码上失败，再证明修复后通过。否则你只写了一个“描述新代码”的测试，没有锁定 bug。

## 为什么重要

“测试通过”很容易伪造：测试可以和新实现一起写，也可以只覆盖 happy path。旧代码上失败是唯一能证明测试真的能抓住这个 bug 的证据。

## 机制

- 先写一个针对缺陷的测试；在未修复代码上运行，必须失败。
- 修复后运行，必须通过。
- 对于评估/测试基础设施，用 mutation check：故意把代码改坏，测试必须抓到。
- 记录失败输出和通过输出，作为证据。

## 证据

- `~/Desktop/coding-projects/learns-to-quant/AUDIT_PLAN.md` P0 标题：fix + regression test that fails on old behavior。
- `esp32_backend_v2` 的 38/38 mutation checks caught（2026-12-06）。
- [Client Scenario Studio eval](../../Client-Scenario-Studio (public repo)/eval/ledger.md)：42 cases + 27 mutants 全灭（2026-12-21；首版 41 + 26）；golden oracle 独立用 Python Decimal 推导，首次运行抓到 100× coupon bug；2026-12-21 第二个 bug（[FC-0007](../../eval/failure-cases.md)：`$m` fact 缩放）由人工读 facts 发现、eval 没抓到，修复前先加回归 E15 并确认旧代码失败。
- 相关 failure cases：[FC-0001](../../eval/failure-cases.md)、[FC-0004](../../eval/failure-cases.md)。

## 做法/检查

1. 复现 bug；保存失败输出。
2. 写最小测试；确认旧代码失败。
3. 修复；确认测试通过。
4. 如果测试是评估器本身，做 mutation：把检查逻辑改坏，确认 eval 失败。
5. 在 ledger/FC 里记下“旧代码失败、修复后通过”。

## 边界

不是每个测试都需要在旧代码上失败；只有“这个 bug 的回归测试”需要。新功能的测试没有旧代码基线，用负例/边界/对照实现代替。

## 我何时会再用到

- 每个 P0 静默错误修复。
- Eval harness 自身的改动（假通过、评分逻辑）。
- 硬件/后端协议变更的兼容性测试。

## 相关

- [K-0001 空集合断言必须显式](K-0001-absence-assertions.md)
- [K-0005 前视/样本内验证是假验证](K-0005-lookahead-in-sample.md)
