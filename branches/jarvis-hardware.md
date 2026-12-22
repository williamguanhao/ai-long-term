# Branch C — jarvis-hardware

> 项目：
> - `~/Desktop/ESP32/capstone_mini_jarvis`（固件）
> - `~/Desktop/ESP32/esp32_backend_v2`（后端）
> 角色：具身/实时约束。状态：maintenance。最后核对：2026-12-13（据文档与探索报告，未上真机）。

## 一句话

语音 round trip 已跑通、后端评测最扎实；下一步不是加功能，而是固件加固 + 真机端到端 eval。

## 已验证现状

### 固件

- 只有 `capstone_mini_jarvis.ino`（~545 行）+ `ack_pcm.h`；无 README，文档在上一级 `ESP32/`。
- Arduino C++ / ESP32-S3；INMP441 麦克风（I2S_NUM_0）+ MAX98357A 功放（I2S_NUM_1）；16 kHz/16-bit/mono。
- 完整 round trip：串口 `r` 触发 → 录音 5 s（含语音检测/静音尾提前停）→ start/chunk/finish → 轮询 status → 播 ack → 拉 WAV → 跳过 44 字节 → I2S 播放。
- MVP 已验收；TODO 注释是学习脚手架，不是未完成代码。
- 已知未做：F0 固件小修（4 处 `Serial.printf` 缺 `\n`、`deserializeJson()` 返回值未检查、Wi-Fi 明文）；F3 流式播放；F4 先问再做；F5 按键/LED/NVS/24 kHz/FreeRTOS；F6 Project C。

### 后端 v2

- 250 个离线 pytest；38/38 mutation checks caught。
- STT：Qwen3-ASR-0.6B + Silero VAD；整句全对 38/39（97%），CER 0.2%，中位 0.36 s。
- Brain：mini_agent + MiniMax；工具选择 57/57；无“没做却说做了”。
- 延迟：闲聊 1.47 s、带一轮工具 2.51 s、端到端 4.3 s（STT 0.39 + brain 1.87 + TTS 2.08）。
- **尚未在真机上做语音实测**；固件 F0 未修，F3/F4 未做。

## 当前缺口

1. 固件 F0 小修（低风险、可快速清掉）。
2. 真机端到端：延迟、误识别、首声时间、静音误触发。
3. F3 边想边说（首声 ≤3.5 s、分段播放无卡顿）。
4. F4 先问再做（否定词优先、30 s 超时、resume 循环）。
5. 后端 v2 的强 eval 还没变成全系统的可复用标准；只停在 jarvis 项目。

## 相关知识

| 知识 | 关系 | 证据 |
|---|---|---|
| [K-0003 “已完成”自述不可信](../knowledge/notes/K-0003-false-completion.md) | 首次出现于 1.5B 工具实验 | `MINI_JARVIS_FUSION_PLAN.md` §1（64 次 0 工具调用） |
| [K-0004 回归测试必须在旧代码上失败](../knowledge/notes/K-0004-regression-fails-on-old-code.md) | 2026-12-06 在本项目再遇（mutation checks） | `esp32_backend_v2/eval/reports/` |
| [K-0002 静默失败比抛错更危险](../knowledge/notes/K-0002-silent-failure.md) | VAD/STT 的空结果 vs 失败可复用此原则 | 待验证 |
| [K-0007 先排除更简单的方案；默认 workflow](../knowledge/notes/K-0007-workflow-first-decision.md) | 语音 pipeline 是确定性 workflow + agent brain 的混合结构 | FUSION_PLAN 架构 |
| [K-0013 RSI 三判据：cheap score / mistakes caught / repeats daily](../knowledge/notes/K-0013-rsi-three-criteria.md) | 语音助手每天用、有端到端 eval：典型高频反馈场景 | S-video |

## 本项目再遇

| 知识 | 首次出现 | 在本项目再遇 | 证据 |
|---|---|---|---|
| K-0003 | 2026-12-05 · 本项目模型选型 | —（首次） | FUSION_PLAN §1 |
| K-0004 | 2026-09-05 · learns-to-quant | 2026-12-06 · 后端 v2 mutation checks 38/38 | FUSION_PLAN / eval reports |
| K-0002 | 2026-09-13 · my_mini_multi_agent | 待发生：STT 空文本/失败区分 | — |

## 候选学习点（按优先级）

1. **F0 固件小修（P2，shallow，30 min）**：Serial newline、JSON 检查、secrets 外置；产出：编译通过 + 串口输出不粘行。
2. **真机端到端 eval（P2，deep，90 min）**：从设备实测首声/轮询/误识别；产出：一份设备内 ledger + 一个新 K 卡/再遇。
3. **F3 流式播放（P2，deep）**：后端分句 + `/api/answer/part` + 固件 `playParts()`；验收首声 ≤3.5 s。
4. **F4 先问再做（P2，deep）**：interrupt/resume + 否定词优先 + 30 s 超时。
5. **F5 UX（Parked）**：按键、LED、NVS、24 kHz、FreeRTOS。
6. **wake word / full-duplex（Parked）**：明确不做，直到 F3/F4 稳定。

## 证据路径

- `~/Desktop/ESP32/capstone_mini_jarvis/capstone_mini_jarvis.ino`
- `~/Desktop/ESP32/MINI_JARVIS_FUSION_PLAN.md`
- `~/Desktop/ESP32/ESP32_30_Day_Learning_Plan.md`
- `~/Desktop/ESP32/esp32_backend_v2/eval/reports/`
- `~/Desktop/ESP32/esp32_backend_v2/app/`
