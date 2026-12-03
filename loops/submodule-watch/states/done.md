---
state: done
plan: null
skills: []
transitions: []
---

## 进入条件

由 `collect`（无漂移）、`assess`、`summarize` 进入。终止状态，无出边。

## 要做的事

1. 在 `loop.md` 运行记录表补一行：时间、起始状态、结束状态、步数、产物路径。
2. 把 `current` 重置为 `initial`，清空 `vars`，供下一轮从干净状态启动。
3. 向发起方回报一行结论：本轮漂移条数与简报路径。

## 判定

运行记录已补、游标已重置，即结束。本状态不产生新判断。
