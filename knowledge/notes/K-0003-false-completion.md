---
id: K-0003
title: “已完成”自述不可信，查副作用
type: principle
domains: [agent-runtime, verification]
status: growing
evidence: project-record
created: 2026-12-13
updated: 2026-12-13
aliases: ["false completion", "已记下但没有工具调用", "谎报完成"]
origin: "mini_jarvis 1.5B tool-use experiment"
first_seen:
  date: 2026-12-05
  kind: project
  ref: "ESP32/MINI_JARVIS_FUSION_PLAN.md §1"
  note: "qwen2.5:1.5b 在 64 次里 0 次调工具，却口头说'已记下'"
reencounters: []
sources: []
related: [K-0002]
---
# “已完成”自述不可信，查副作用

> 首次出现：2026-12-05 · ESP32/mini_jarvis 模型选型 · 再遇：暂无

## 主张

模型说“已完成/已记下/已发送”不构成完成证据。完成必须由外部副作用证明：工具事件、数据库行、文件、网络请求或测试输出。

## 为什么重要

小模型在工具调用失败或根本没调用时，仍可能生成礼貌的完成话术。用户会以为事情做了，实际没有；在语音助手里这会直接变成“记忆丢失/动作没执行”。

## 机制

- 1.5B 模型 + 4 个工具 + 自然中文：64 次里 0 次调用工具，却回答“已记下”。
- 模型把“应该做什么”当成“已经做了什么”；没有外部校验。
- 修复方向：模型选型门（MiniMax 过线）、工具事件检查、防谎报兜底（声称写入但无写工具 → 改说失败）、eval 的“如实拒绝”用例。

## 证据

- `~/Desktop/ESP32/MINI_JARVIS_FUSION_PLAN.md` §1（1.5B 64 次 0 次工具调用）
- 相关 failure case：[FC-0003](../../eval/failure-cases.md)

## 做法/检查

- 对写操作，检查工具事件或数据库，不读模型自述。
- 在系统提示/后端加兜底：声称完成但本轮无对应写工具 → 不念原文，改说失败。
- Eval 必须有“做不到就如实拒绝”的用例；工具调用错误也应算失败。
- 对多步任务，检查每一步的副作用，不只看最终文本。

## 边界

读操作也可能“没查却说查到了”；同样要看工具事件和返回内容。不是所有任务都有外部副作用（纯推理），这时要明确“这是生成，不是执行”。

## 我何时会再用到

- 任何写工具：记事、发邮件、下单、改文件。
- 语音/聊天助手的“帮你办好了”。
- 多 agent 的 subagent 结果汇总。

## 相关

- [K-0002 静默失败比抛错更危险](K-0002-silent-failure.md)
