# Log

> append-only。格式：`- YYYY-MM-DD [track] 做了什么 → 证据 | 学到什么 | 下一步`。
> 不改历史；回填必须标注来源与“未逐项复验”。

## 2026-12-13

- [meta] 建立 AI_longterm 学习系统骨架：能力主线 T1–T4、知识主线（S→K→MOC/index）、分支与状态文件 → 本仓库 | 设计取舍：一个 primary LP、资料先入库再分诊、知识卡记录首次出现/再遇 | 下一步：执行 LP-2026-12-13-eval-v0.2。
- [meta] 冷启动验证发现 K-0006 可能被 blog 分诊占用 → 在 `knowledge/index.md` 加“预留 ID”表，AGENTS/knowledge 规则同步；K-0006 预留给 LP，完成/取消后释放。
- [meta] blog 分诊 dry-run 通过（Anthropic “Building effective agents”）：S 卡 + 3 个候选 K 卡 + later，尊重 K-0006 预留；未落盘，sources 仍为 0。
- [meta] 学习更新 dry-run：计划中的 K-0006 与 K-0004 重复（K-0004 已含 mutation/negative 规则）→ K-0006 不建、号退役，改为 K-0004 learning-session 再遇；记录到 index 的“已合并/拒绝”表。
- [knowledge] 初始化知识库：K-0001…K-0005、3 张 MOC、index → `knowledge/` | K-0004 记录一次跨项目再遇（learns-to-quant 审计 → esp32_backend_v2 mutation checks） | 下一步：第一个 LP 产出 K-0006。

## Backfill（2026-12-13 回填；来源为各仓库文档，未逐项复验）

- 2026-09-13/14 [agent-harness] ROADMAP 10 项生产层改进完成；#11 writer↔critic 也完成 → `docs/ROADMAP.md`、`notebooks/IMPROVEMENTS.md`
- 2026-09-13 [agent-harness] web_search 静默失败修复（ddgs 迁移）；three real bugs 修复（tuple、max_steps=None、JSON trace）→ `LEARNING_PATH.md`
- 2026-09-05 [finance-quant] AUDIT_PLAN 批准方向，7 个 P0 未实施；三个测试固化 bug → `AUDIT_PLAN.md`
- 2026-12-06 [jarvis-hardware] 后端 v2 落地；F0 后端、F1、F1b、F2 完成并通过自动评测；固件 F0/F3/F4 未做 → `MINI_JARVIS_FUSION_PLAN.md`
- 截至 2026-12-13 [jarvis-hardware] 30 天计划 23/30 天，Week 5 4/4，J1–J7 7/7 → `ESP32_30_Day_Learning_Plan.md`

## 待记录

- LP-2026-12-13-eval-v0.2 的真实模型结果与知识提取。
- 第一次 blog 分诊（S 卡 + K 卡 + 处置）。

## 2026-12-14

- [meta] 增加多入口同步协议：`SYNC.md`、`BRIEF.md`、`templates/capture.md`；定义 ZCode=维护者、Hermes=capture/branch、ChatGPT=brief+capture；正式 K/S ID 只由维护者分配 → `SYNC.md` | 取舍：Git 私有远程为推荐底座，尚未 init/push | 下一步：选定远程平台后 `git init` + 首次提交。

## 2026-12-18


## 2026-12-19

- [knowledge] 入库 YouTube「You Can Learn Self-Improving AI Agents In 21 Min」（Sean's AI Stories，2026-12-16；21:42）→ S 卡 1 张、K-0012/K-0013 → `sources/S-2026-12-19-youtube-rsi-self-improving-agents.md`、`knowledge/index.md` | 核对：元数据 + 描述 + 英文 ASR 字幕 665 段；0:56–1:18、10:05–11:29、12:12–12:45、19:38–19:47 | 学到：RSI 只改 memory/skills/code/model；eval 不是第五种改法而是刹车/天花板（keep or revert）；三判据 cheap score / mistakes caught / repeats daily；视频引 SkillsBench 自写 skills -1.3 vs 人写 +16.2（未独立复验） | 下一步：当前 primary 不变；候选 `rsi_eval_gate_audit` / `rsi_three_criteria_finance`。
- [meta] 安装 YouTube 视频理解 skill `watch`（`bradautomates/claude-video` v0.3.2）→ `~/.zcode/skills/watch/`、`~/.config/watch/.env`、`~/.cache/watch/whisperx-venv`；依赖 ffmpeg + yt-dlp（含 deno/curl-impersonate）+ 本地 WhisperX small；修 2 处本地 bug：字幕自动选中阿拉伯语（应选声明语言 `-orig`）、21 分钟口播仅 8 帧（场景稀疏时回退均匀抽帧 → 68 帧）→ `local-patches.diff`、`LOCAL_PATCHES.md`；示例视频端到端 56s，20s 无字幕片段 WhisperX 验证通过 | 学到：字幕 + 抽帧能纠正 ASR 错名/漏掉的白板数据（如 OpenClaw 删 inbox、weak graders hacked、SkillsBench 数字）；纯字幕不足以理解画面 | 下一步：primary LP `LP-2026-12-13-eval-v0.2` 不变；等用户丢下一个视频链接。
- [analysis] 用 `watch` 看 YouTube「You Can Learn AI Agent Harness In Real Code In 20 Min」（Sean's AI Stories，2026-07-14；20:48；waku-agent 开源项目）→ 证据：`/tmp/watch-rvRy-report.md`（本地报告，英文原声字幕 739 段 + 抽帧 34 张，读完 07:39–20:48 区间）| 画面级收获（字幕里没有的）：白板架构图 = Harness(Loop/Working memory/Retrieval gate/LLM agent/Tools) + 记忆三支柱（Procedural=skills、Semantic:FTS5、Episodic）+ LLM Ops（Trace → Eval: LLM-as-judge → Gate → Release）；`eval/deterministic/`（test_apple_calendar.py、test_working_memory.py）+ `eval/judge/judge.py`（Anthropic judge）；loop 默认 max 10 iterations；`skills/schedule-meeting/SKILL.md` 现场新增 skill 并当场跑通（心跳 emoji、YouTube 标题 skill）；voice 唤醒词 "Waku Waku"；trace 页含工具/token/时延（对比 Langfuse/LangGraph 云端 tracing）；README 自述 local-first、eval 内建、release gate | 未入库：尚未建 S/K 卡，等用户决定是否分诊 | 下一步：若入库，建议 K 卡方向「harness 四件套 + release gate」「三支柱记忆 + 检索门」；不自动改 primary LP。

## 2026-12-20

- [knowledge] 入库 YouTube「You Can Learn AI Agent Harness In Real Code In 20 Min」（Sean's AI Stories，2026-07-14；20:48；开源项目 waku-agent 的代码走查）→ S 卡 1 张、K-0017/K-0018 新卡，再遇 K-0012/K-0009 → `sources/S-2026-12-20-youtube-waku-agent-harness.md`、`inbox/2026-12-20-youtube-waku-agent-harness.md`、`knowledge/index.md`、`knowledge/mocs/{eval,verification,agent-runtime}.md`、`branches/agent-harness.md`、`state.yaml` | 学到：记忆三支柱（procedural=skills / semantic=FTS5 durable facts / episodic=dated events）+ 检索门/合并门；双轨评测（确定性测试管硬规则 + Anthropic judge 管定性）→ release gate（改 prompt 版本/model config/tool/RAG top-k 不过闸不发布）；loop 默认 max 10 iterations | 证据边界：视频内代码与 README 可见，但仓库未 clone、未运行；闸门未展示负例（按 K-0004 待验证）；本次只看 07:39–20:48（链接带 t=459s），00:00–07:39 未看 | 下一步：primary LP `LP-2026-12-13-eval-v0.2` 不变；不新建 LP，参考实现挂在分支 A 候选 `rsi_eval_gate_audit`。
