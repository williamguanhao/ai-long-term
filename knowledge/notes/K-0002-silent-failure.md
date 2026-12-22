---
id: K-0002
title: 静默失败比抛错更危险
type: failure-mode
domains: [agent-runtime, verification]
status: growing
evidence: project-record
created: 2026-12-13
updated: 2026-12-13
aliases: ["silent tool failure", "ddgs zero rows", "静默失败"]
origin: "my_mini_multi_agent web_search / ddgs migration"
first_seen:
  date: 2026-09-13
  kind: project
  ref: "my_mini_multi_agent/LEARNING_PATH.md:32-44"
  note: "duckduckgo_search 改名后静默返回零结果，agent 只能说搜索不工作"
reencounters: []
sources: []
related: [K-0003]
---
# 静默失败比抛错更危险

> 首次出现：2026-09-13 · my_mini_multi_agent/web_search · 再遇：暂无

## 主张

工具返回“空结果”时，agent 必须能区分“真的没有结果”和“工具坏了/依赖失效”。无法区分的空结果会把基础设施故障伪装成业务结论。

## 为什么重要

Agent 的推理建立在工具输出上。一个静默失败的工具会让模型基于“没有数据”继续编造解释，用户看到的是自信的错误答案，而不是错误。

## 机制

- `duckduckgo_search` 包改名为 `ddgs`，旧 DuckDuckGo 后端停止返回数据。
- 库没有抛异常，而是返回零行。
- 工具层把零行当成正常结果；agent 只能说“搜索不工作”，无法给出根因。
- 修复：迁移到 `ddgs>=9`；错误信息区分“无结果/工具错误”；端到端验证。

## 证据

- `~/Desktop/coding-projects/my_mini_multi_agent/LEARNING_PATH.md:32-44`
- 相关 failure case：[FC-0002](../../eval/failure-cases.md)

## 做法/检查

- 工具返回值带状态：`ok_empty` / `error` / `timeout`，不要只返回 `[]`。
- 依赖升级后跑一个已知非空查询；空结果和错误分别断言。
- 在 eval 里放一个“工具坏了”的负例，确认 agent 会如实说失败。
- 日志里记录工具名、耗时、返回条数、错误类型。

## 边界

有些工具确实用空结果表示“没有匹配”，这时要在 schema 里显式定义，并让 agent 看到“这是正常空集，不是错误”。

## 我何时会再用到

- 任何搜索/数据库/API 工具的空返回值。
- MCP server 的错误传播。
- 语音链路里 STT 返回空文本 vs 识别失败。

## 相关

- [K-0003 “已完成”自述不可信](K-0003-false-completion.md)
