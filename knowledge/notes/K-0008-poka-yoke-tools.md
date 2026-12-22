---
id: K-0008
title: 工具接口要 poka-yoke：让错误调用难以发生
type: method
domains: [agent-runtime, verification]
status: seed
evidence: source-claim
created: 2026-12-18
updated: 2026-12-18
aliases: ["poka-yoke tools", "tool schema design", "工具接口防呆", "工具设计", "agent-computer interface"]
origin: "Anthropic — Building effective agents (2024-12-19)"
first_seen:
  date: 2026-12-18
  kind: source
  ref: "sources/S-2026-12-18-building-effective-agents.md"
  note: "工具设计=API/ACI 设计；示例、边界、格式、poka-yoke、绝对路径"
reencounters: []
sources: ["../../sources/S-2026-12-18-building-effective-agents.md"]
related: [K-0002, K-0007]
---
# 工具接口要 poka-yoke：让错误调用难以发生

> 首次出现：2026-12-18 · Building effective agents · 再遇：暂无

## 主张

工具定义是 agent 的 API（ACI），要像给新人写接口文档一样：用途、示例、边界、输入格式、与相似工具的区别；再用 schema/枚举/参数设计让可预测的错误难以发生（poka-yoke）。

## 为什么重要

工具调用错误往往静默、会复合；模糊的接口会让模型选错工具或传错参数。Prompt 再强也救不了含糊的 API。

## 机制/做法

- 站在模型角度写描述：它看到什么、需要决定什么。
- 给示例、边界情况、输入格式要求；区分相似工具的边界。
- 偏好接近自然文本的格式，避免转义/数行数等格式开销。
- 给模型留出思考空间，再让它提交结构化输出。
- 在大量输入上测试工具；用 schema/枚举/参数约束防止可预测错误（如绝对路径、必填、只读/写分级）。
- 投入 comparable effort 在 agent-computer interface 和 human-computer interface。
- 案例：SWE-bench 编码 agent 花在优化工具上的时间多于整体 prompt；文件工具改为必须绝对路径。

## 证据

- [S-Building effective agents](../../sources/S-2026-12-18-building-effective-agents.md)：工具设计建议、SWE-bench 案例。
- `reported`（第一方工程经验，无独立量化数据）；可在 mini_agent 的工具/描述/MCP schema 上用 eval 验证。

## 边界/反例

- 不是“工具越多越好”，而是更少、更清晰、更难用错。
- Schema 防呆不能替代 outcome eval；过度约束可能挡住合理用法。
- 若工具本身会静默失败，接口清晰也救不了；见 [K-0002](K-0002-silent-failure.md)。

## 我何时会再用到

- 设计 MCP server、agent 工具、参数 schema。
- 工具选择 eval 失败时，先查接口/描述，再怪模型。
- 语音助手的工具确认/权限分级。

## 相关

- [K-0002 静默失败比抛错更危险](K-0002-silent-failure.md)
- [K-0007 先排除更简单的方案](K-0007-workflow-first-decision.md)
