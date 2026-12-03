---
state: summarize
plan: null
skills: []
transitions:
  - when: 简报文件已落盘且分节齐全
    to: done
  - when: 写入失败
    to: aborted
---

## 进入条件

由 `assess` 进入，要求 `vars.verdicts` 已覆盖全部 `vars.drift` 条目。

## 要做的事

创建 `artifacts/<YYYY-MM-DD>.md`（目录不存在则新建），按固定分节写入：

1. **概览** — 子模块总数、有漂移数、各 verdict 计数
2. **建议跟进** — `verdict: follow` 的条目，每条一段：路径、提交条数、一句话理由、上游地址
3. **继续观察** — `verdict: watch` 的条目，标出风险点（大版本、重构、许可证）
4. **暂不跟进** — `verdict: skip` 的条目，仅列路径与理由，不展开
5. **无法判定** — `verdict: unknown` 的条目，附错误原文

写入后把路径记入 `vars.report`。

## 判定

文件存在、五个分节标题齐全、条数与 `vars.verdicts` 一致 → `done`。写入异常 → `aborted`。
