# Eval Ledger

> 每次 eval 运行追加一行。日期 / 项目 / eval 集 / 模型配置 / 用例数 / 通过率 / 延迟 / 结论 / 证据。
> 规则见 [README](README.md)。真实模型运行单独标记。

| 日期 | 项目 | eval 集 | 模型/配置 | 用例 | 通过 | 延迟 | 结论 | 证据 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-06 | jarvis-hardware | backend v2 gate | Qwen3-ASR-0.6B + MiniMax + edge-tts | 250 pytest + 57/57 工具选择 | 250 tests pass; 57/57 tool; STT 97% | E2E 4.3 s（STT 0.39 + brain 1.87 + TTS 2.08） | 采用 | `MINI_JARVIS_FUSION_PLAN.md` §1–4 / `esp32_backend_v2/eval/reports/` |
| 2026-12-13 | agent-harness | eval v0.2 | TBD（MiniMax，真实模型） | 8（目标） | pending | pending | 待 LP 执行 | `mini_agent/eval/` |
| 2026-12-20 | client-scenario-studio | client-scenario-studio-v0.1 | none（确定性 engine + 规则 validator；Node v24.13.0；离线，无模型调用） | 41 cases + 26 mutants | 41/41；26/26 killed | 441–478 ms（4 次运行） | 采用为 baseline；首次运行抓到 engine 100× coupon bug；real-model narrative track NOT RUN | `Client-Scenario-Studio (public repo)/eval/ledger.md`、`eval/results/latest.json` |
| 2026-12-21 | client-scenario-studio | client-scenario-studio-v0.1 | none（确定性 engine + 规则 validator；Node v24.13.0；离线，无模型调用） | 42 cases + 27 mutants | 42/42；27/27 killed | 559 ms | baseline 更新：修复 engine `$m` fact 缩放错误（FC-0007，人工读 facts 发现，非 eval）；回归 E15 在旧代码上失败；浏览器 smoke 未在该构建上重跑 | `Client-Scenario-Studio (public repo)/eval/ledger.md`、`eval/results/2026-12-21T08-04-46-401Z.json` |

## 说明

- 第一行是从现有文档回填，不是本轮新跑；数字来源见证据。
- 第二行是 `LP-2026-12-13-eval-v0.2` 的目标；完成后原地填入真实结果，不新增重复行，并同步 `log.md` 和 `state.yaml`。
- 第三行是 Client Scenario Studio proof pack（公开仓库） 的离线确定性 eval，与真实模型行分开；它是 synthetic case 的证据，不是生产或用户采用证据。
- 第四行（2026-12-21）是修复 FC-0007 后的回归运行：回归 E15 先在旧代码上失败；浏览器 smoke 未在该构建上重跑。
- 不把“测试通过”写成“任务完成”；outcome 与测试分开记。
