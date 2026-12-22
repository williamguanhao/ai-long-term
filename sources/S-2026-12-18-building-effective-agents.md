---
id: S-2026-12-18-building-effective-agents
title: "Building effective agents"
url: https://www.anthropic.com/research/building-effective-agents
author: "Erik S. and Barry Zhang (Anthropic Engineering)"
published: 2024-12-19
accessed: 2026-12-18
type: blog
domains: [agent-runtime, eval, engineering]
credibility: medium
freshness: versioned
status: integrated
extracted_notes: [K-0007, K-0008, K-0009, K-0011]
---
# Building effective agents

## 5 行 TL;DR

- 成功的 agent 系统靠 "simple, composable patterns"，不是复杂框架；核心建议是 "find the simplest solution possible, and only increasing complexity when needed"。
- Workflow = LLM/tools 由预定义代码路径编排；agent = 模型动态决定流程与工具使用。
- 已知、可预测的任务用 workflow；开放式、步骤不可硬编码的问题才用 agent；agent 更贵、错误会复合。
- 五种 workflow：prompt chaining、routing、parallelization、orchestrator-workers、evaluator-optimizer。
- 工具设计（ACI）与 prompt 同等重要：示例、边界、输入格式、自然文本、留思考空间、测试与 poka-yoke。

## 关键主张

- "simple, composable patterns"；"finding the simplest solution possible, and only increasing complexity when needed" — reported
- Workflows："systems where LLMs and tools are orchestrated through predefined code paths" — reported
- Agents："systems where LLMs dynamically direct their own processes and tool usage" — reported
- Workflows 适合 well-defined、predictable tasks；agents 适合 open-ended、步骤不可硬编码、需要 flexibility/model-driven decisions at scale — reported
- Agents 适合 trusted environments + guardrails/sandboxing，但成本更高、有 compounding errors — reported
- 很多应用只需要单次 LLM 调用 + retrieval/examples — reported
- 五模式：prompt chaining（含 gates）、routing、parallelization（sectioning/voting）、orchestrator-workers、evaluator-optimizer — reported
- 工具：像对新员工解释；给示例/边界/输入格式；区分相似工具；自然文本格式；留思考空间；在大量输入上测试；poka-yoke；ACI 投入不亚于 HCI — reported
- SWE-bench 案例：花在优化工具上的时间多于整体 prompt；文件工具改为必须绝对路径 — reported

## 提取的知识

- [K-0007 先排除更简单的方案；默认 workflow](../knowledge/notes/K-0007-workflow-first-decision.md)
- [K-0008 工具接口要 poka-yoke](../knowledge/notes/K-0008-poka-yoke-tools.md)
- [K-0009 Evaluator-optimizer 只在标准明确且改进可测时成立](../knowledge/notes/K-0009-evaluator-optimizer.md)
- [K-0011 高风险场景：agent 放在开发/迭代环，生产执行保持确定性](../knowledge/notes/K-0011-deterministic-runtime-agent-dev-loop.md)（synthesis）

## 与主线/分支的关系

- T1 Eval：evaluator-optimizer 的评估标准；从最简方案开始。
- T2 验证：工具接口防呆；workflow vs agent 的验收边界。
- T3 Agent runtime：模式选择、工具设计。
- 分支 A agent-harness：现有 graph/multi-agent 是否该保留/删除的判据；分支 B finance-quant：workflow-first。

## 可信度与时效

- 第一方工程文章，引用 Anthropic 自身实现与客户案例；厂商作者、缺独立定量数据 → `medium`。
- 页面提示工具生态已变化、链接到 Managed Agents；模式与判据仍有用，但具体工具/模型细节 versioned。

## 可能的验证/练习

- 给 mini_agent 的现有工具/描述做 poka-yoke 审计，测工具选择正确率。
- 给 writer↔critic 加 baseline 与停止规则，测是否有可测增益。
- 不生成新 LP；当前 primary 不变。

## 处置

- **later / reference**：经典方法论，已提取 K-0007/K-0008/K-0009/K-0011；不改变当前 P0。
- LP（最多 1 个）：无；候选见相关 branch。
