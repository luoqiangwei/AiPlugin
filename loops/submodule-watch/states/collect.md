---
state: collect
plan: null
skills: []
transitions:
  - when: vars.drift 非空
    to: assess
  - when: vars.drift 为空
    to: done
  - when: .gitmodules 不存在或无法解析
    to: aborted
---

## 进入条件

初始状态，无前置变量。由 `schedules/weekly-submodule-watch.md` 以 `scope: all` 启动。

## 要做的事

1. 解析 `.gitmodules`，得到每个子模块的 `path` 与 `url`，写入 `vars.submodules`。
2. 对每一项取基线：`git ls-tree HEAD <path>` 解析 gitlink sha，写入该项的 `base`。
3. 对每一项取上游：`git ls-remote <url> HEAD`，写入该项的 `head`。不可达的项保留 `head: null` 并记 `error`，不中断整体。
4. 筛出 `head` 非空且 `base != head` 的项，组成 `vars.drift`；`head` 为 `null` 的项也计入 `drift`，交由 assess 产出 `unknown`。

这一步只查远程，不 fetch、不检出、不改动工作区。

## 判定

- `vars.drift` 长度 > 0 → `assess`
- 长度为 0 → `done`，理由「全部子模块无漂移」
- `.gitmodules` 缺失或解析失败 → `aborted`，`vars.error` 记原因
