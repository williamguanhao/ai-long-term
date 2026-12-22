# NEXT — 唯一学习点

> 更新：2026-12-13 · active track：`agent-harness` · 下次复盘：2026-12-20
> 规则：一次只有一个 primary；完成后先记录证据，再换下一个。

## LP-2026-12-13-eval-v0.2

- **Track**：agent-harness
- **Energy**：deep
- **Timebox**：90 min（超时就拆成“eval 代码”+“知识提取”两次）
- **Why now**：mini_agent 的 eval 有一个已知假通过（`no_tool`），而且只有 3 个 case。它是主线练习场里最便宜、最高杠杆的修复；同时能把 backend v2 的 eval 纪律移植过来，产出第一份 ledger 和第一张“学习所得”知识卡。

### 动作（≤90 min）

1. 修 `EvalCase.expected_tools` 语义：`None` = 不检查；`[]` = 必须不调用工具。更新 `check_tools` 和现有 case。
2. 做 mutation check：临时恢复旧逻辑，确认 `no_tool` 失败；恢复修复，确认通过。保存两次输出。
3. 3 → 8 个 case：no-tool、多步计算、记事后读回、如实拒绝（做不到的事）、中文口语（现在几点）、读不存在的笔记、一个工具失败/空结果负例、一个多步工具序列。
4. 每例记录延迟和步数；输出 JSON 摘要（至少：name/passed/latency_ms/steps/tools/error），保留文本摘要。
5. 用真实 MiniMax 配置跑一次（`agent-eval`）；把结果写入 `eval/ledger.md`；发现的失败写入 `eval/failure-cases.md`。
6. 知识提取（≤15 min）：把 K-0001 的 evidence 升级为 `reproduced`；不新建 K-0006——复核判定它与 K-0004 重复（K-0004 已含 mutation/negative 规则），改为给 K-0004 追加一次 learning-session 再遇 + refinement；更新 `knowledge/index.md` 和 eval MOC。

### 完成标准（可观察）

- [ ] `agent-eval` 在 <5 min 内跑完 8 个 case。
- [ ] 旧 runner 下 `no_tool` 失败；修复后通过（mutation 证据）。
- [ ] `eval/ledger.md` 有一行真实模型结果（模型/日期/通过率/延迟）。
- [ ] 至少记录一条新 failure case，或确认没有新失败（写明“确认不存在”）。
- [ ] K-0001 证据升级；K-0004 再遇已记录；index/MOC 已更新（不新建重复卡）。

### 资源（≤2）

- `~/Desktop/coding-projects/my_mini_multi_agent/mini_agent/eval/runner.py`
- `~/Desktop/coding-projects/my_mini_multi_agent/mini_agent/eval/cases.py`
- 参考（不计入 2 个）：`~/Desktop/ESP32/esp32_backend_v2/eval/reports/`

### 证据落点

- 代码与输出：`my_mini_multi_agent/mini_agent/eval/` + 你的终端输出/JSON。
- 记录：`eval/ledger.md`、`eval/failure-cases.md`、`log.md`、`state.yaml`。
- 知识：`knowledge/notes/K-0001-absence-assertions.md`、K-0004 再遇、`knowledge/index.md`、`knowledge/mocs/eval.md`。

### 阻塞备选

API key/quota 不可用：先用 fake/回放 LLM 验证 harness 语义和 mutation，再标记真实模型跑为 pending；不要把 fake 结果写成真实模型结果。

## 5 分钟复现问题

- 为什么 `expected_tools=[]` 的 case 现在必然通过？
- 改成 `None`/`[]` 后，哪一个具体 case 会从“通过”变“失败”？
- 这个变化证明了 eval 抓住了什么？

## 本周期明确不做

- 不改 graph engine、不加新 agent 能力。
- 不碰 finance/hardware（只允许维护性小修）。
- 不做 dashboard/SRS/自动提醒。
- 不初始化 git/不提交。

## 完成之后

从 `MAP.md` 的 P1 队列选一个：金融 AUDIT P0 #1，或 agent 失败回归集。换之前先向用户确认。
