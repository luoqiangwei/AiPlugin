---
name: submodule-watch
version: 1
initial: collect
terminal: [done, aborted]
current: collect
max_steps: 20
vars: {}
---

## 目的

每周扫一遍全部子模块，找出上游漂移，逐条定级，最后产出一份可以直接照着行动的简报。跨轮次保留游标，中途中断可从 `current` 续跑。

## 状态

| 状态 | 职责 | 使用的 plan | 出边 |
|---|---|---|---|
| collect | 列出全部子模块，取基线与上游 HEAD，筛出有漂移的 | — | assess, done, aborted |
| assess | 对每条漂移调方案定级 | `plans/upstream-diff-review.md` | summarize, aborted |
| summarize | 汇总成简报写入 artifacts/ | — | done |
| done | 终止，写运行记录 | — | — |
| aborted | 终止，记录失败原因，不产出简报 | — | — |

## 转换

```mermaid
stateDiagram-v2
    [*] --> collect
    collect --> assess: vars.drift 非空
    collect --> done: vars.drift 为空
    collect --> aborted: 无法读取 .gitmodules
    assess --> summarize: vars.verdicts 覆盖全部 drift 条目
    assess --> aborted: 重试后仍全部失败
    summarize --> done: 简报已落盘
    done --> [*]
    aborted --> [*]
```

## 变量

| 键 | 写入方 | 形态 |
|---|---|---|
| `vars.submodules` | collect | 对象数组，每项 `{path, url, base}` |
| `vars.drift` | collect | `vars.submodules` 的子集，仅含 base ≠ head 的项，附 `head` |
| `vars.verdicts` | assess | 对象数组，每项 `{path, verdict, summary}` |
| `vars.report` | summarize | 简报文件路径 |

## 运行记录

| 时间 | 起始 | 结束 | 步数 | 产物 |
|---|---|---|---|---|
