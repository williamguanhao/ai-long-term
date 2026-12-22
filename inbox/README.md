# Inbox — 未分诊投料

> 用户丢进来的链接/文件/长段资料先放这里。AI 分诊后：建 `sources/S-...md`，提取 K 卡，原记录标 `triaged` 并归档。

## 命名

`YYYY-MM-DD-slug.md`（原始投料，不是 S 卡）。

## Front-matter

```yaml
---
id: I-2026-12-13-slug
source: https://...
type: link | file | idea | question
entrypoint: zcode | chatgpt | hermes | other
why: 用户为什么丢它（一句话）
priority_hint: P0 | P1 | P2 | park | unknown
status: raw | triaged | archived
captured: 2026-12-13
---
```

## 正文

- 链接/文件路径
- 用户原话/摘录（如有）
- 期望：只是收藏 / 想学 / 想用到某个项目

模板：[templates/inbox-item.md](../templates/inbox-item.md)。

## 规则

- 默认“要入库”；只是随口提到先问。
- 7 天内分诊；过期提醒，不静默堆积。
- 外部入口（ChatGPT/Hermes）先用 `templates/capture.md` 输出；保存为 `YYYY-MM-DD-<entrypoint>-slug.md`，维护者再分诊。
- 分诊后：S 卡 + K 卡 + index/MOC + 处置；原记录标 `triaged`，链接到 S 卡。
- 抓不到：raw + 摘录，不编造。
- 一个来源最多 1 个 LP。
- 分诊流程见 [AGENTS.md](../AGENTS.md) §3。

## 当前

`inbox/` 不应该长期有 `raw`；有就说明该分诊了。
