---
id: K-0001
title: 空集合断言必须显式
type: failure-mode
domains: [eval, verification]
status: seed
evidence: code-read
created: 2026-12-13
updated: 2026-12-13
aliases: ["no_tool false pass", "empty expected_tools", "空集合断言"]
origin: "my_mini_multi_agent eval harness"
first_seen:
  date: 2026-12-13
  kind: project
  ref: "my_mini_multi_agent/mini_agent/eval/runner.py:91-96"
  note: "expected_tools=[] 被当成'不检查工具'，no_tool case 假通过"
reencounters: []
sources: []
related: [K-0004]
---
# 空集合断言必须显式

> 首次出现：2026-12-13 · my_mini_multi_agent/eval · 再遇：暂无

## 主张

当测试想表达“不应该发生某个副作用”时，空集合不能被解释为“不检查”。必须区分“无期望”（`None`）和“期望为空”（`[]`）。

## 为什么重要

假通过的 eval 比没有 eval 更危险：它给出绿色的安全感，却不锁定任何行为。`no_tool` 用例本应验证“不该调用工具”，但实现让任何工具调用都通过。

## 机制

- `EvalCase.expected_tools` 默认 `[]`（`case.py:12-14`）。
- `check_tools` 用 `if not case.expected_tools: return True`（`runner.py:91-96`），把空列表当成“跳过检查”。
- `cases.py` 的 `no_tool` 用例显式写 `expected_tools=[]`，语义是“必须不调用工具”，但实际永远通过。

## 证据

- `~/Desktop/coding-projects/my_mini_multi_agent/mini_agent/eval/case.py:12-14`
- `~/Desktop/coding-projects/my_mini_multi_agent/mini_agent/eval/runner.py:91-96`
- `~/Desktop/coding-projects/my_mini_multi_agent/mini_agent/eval/cases.py:18-22`

## 修法

1. 把“无期望”改成 `None`，`[]` 只表示“期望为空”。
2. `check_tools` 只在 `expected_tools is None` 时跳过；否则比较实际列表。
3. 加 mutation check：临时恢复旧逻辑，`no_tool` 必须失败；恢复修复后必须通过。

## 边界

不是所有空集合都表示“必须为空”。关键是 API 语义显式：调用方要能区分“不关心”和“必须没有”。

## 我何时会再用到

- 权限/工具调用/告警/日志的“无副作用”断言。
- 任何 negative test：不应发请求、不应写库、不应触发通知。
- 代码评审时看到 `if not expected: return True` 这类短路。

## 相关

- [K-0004 回归测试必须在旧代码上失败](K-0004-regression-fails-on-old-code.md)
