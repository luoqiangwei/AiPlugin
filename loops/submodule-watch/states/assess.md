---
state: assess
plan: plans/upstream-diff-review.md
skills: []
transitions:
  - when: vars.verdicts 覆盖 vars.drift 全部条目
    to: summarize
  - when: 重试后仍无任何条目产出 verdict
    to: aborted
---

## 进入条件

由 `collect` 进入，要求 `vars.drift` 非空且每项含 `{path, url, base, head}`。

## 要做的事

对 `vars.drift` 每一条调用 `plans/upstream-diff-review.md`：

- 传参：`submodule = path`、`base = base`、`head = head`（`head` 为 `null` 时不传，由方案自行判为 `unknown`）
- 回收：把方案产出的 `verdict` 与 `summary` 写入 `vars.verdicts`，条目形态 `{path, verdict, summary}`
- 串行执行，一条完成再处理下一条；单条失败不影响其余条目

## 判定

- 每条 `drift` 都有对应 `verdicts` 条目（含 `unknown`）→ `summarize`
- 全部条目重试一次后仍无产出 → `aborted`，`vars.error` 记首个失败原因

「有 `unknown`」不算失败：上游不可达是外部事实，简报里单列即可。
