---
name: weekly-submodule-watch
enabled: true
cron: "0 9 * * 1"
timezone: Asia/Shanghai
catch_up: once
overlap: forbid
target:
  loop: loops/submodule-watch/
params:
  scope: all
---

## 目的

本仓库以子模块方式固定了大量上游技能、Agent 与框架的提交，上游变化不会自动可见。本任务每周拉取一次差异，产出「哪些子模块值得跟进」的简报，避免长期停留在陈旧提交上，也避免被无关变更淹没。

## 触发补充

`scope: all` 表示覆盖 `.gitmodules` 中的全部子模块。若上一轮简报已经给出 `follow` 结论、但对应子模块尚未升级，本轮仍需重跑——上游可能又有新提交，结论要按当期事实重判，不复用旧结论。

节假日不例外：查上游是只读操作，跳过反而会让漂移周期被拉长到两三周。

## 输入

- 仓库根目录的 `.gitmodules`
- 各子模块当前固定的提交（`git ls-tree HEAD <path>`）
- 上游默认分支可达（`git ls-remote`）

## 完成判据

`loops/submodule-watch/` 走到终止状态 `done`，且 `artifacts/<YYYY-MM-DD>.md` 已落盘。单个子模块上游不可达不构成失败，记为 `unknown` 并在简报中单列。

失败处理：网络类错误重试一次；仍失败则本轮整体标记为 `aborted`，写运行记录，不产出简报，等下周重跑。
