---
name: upstream-diff-review
version: 1
description: 对比子模块当前固定提交与上游最新提交，判断是否值得跟进
inputs:
  - name: submodule
    required: true
    desc: 子模块仓库路径，如 skills/superpowers
  - name: base
    required: false
    desc: 基线提交；缺省取仓库当前固定的提交
  - name: head
    required: false
    desc: 目标提交；缺省取上游默认分支最新提交
outputs:
  - name: verdict
    desc: 结论枚举 follow | watch | skip | unknown，附一句理由
  - name: summary
    desc: 变更摘要与风险点，纯文本，不超过 10 行
skills: []
loops:
  - loops/submodule-watch/
---

## 适用场景

需要判断「某个子模块从 {{base}} 到 {{head}} 的变化是否值得跟进」时使用。适用于本仓库固定提交的上游技能、Agent 源码、训练与推理框架。

不适用：子模块本身未初始化（先 `git submodule update --init`）；需要真正执行升级并验证（那是升级任务，本方案只出判断）。

## 前置条件

- `{{submodule}}` 在 `.gitmodules` 中登记，且工作区可读。
- 上游地址可达；不可达时直接产出 `verdict: unknown`，不进入步骤 3。

## 步骤

1. **取基线提交**
   - 输入：`{{submodule}}`，可选 `{{base}}`
   - 产出：40 位 commit sha
   - 校验：`git ls-tree HEAD {{submodule}}` 能解析出该 gitlink，且 sha 与 `.gitmodules` 记录一致

2. **取上游最新提交**
   - 输入：`.gitmodules` 中的 url
   - 产出：上游默认分支 HEAD 的 sha
   - 校验：`git ls-remote {{url}} HEAD` 有输出；与基线相同则直接产出 `verdict: skip`，理由「无新提交」，结束

3. **收集差异事实**
   - 输入：两个 sha
   - 产出：提交条数、`--stat` 汇总、变更文件的顶层目录分布、最近 10 条提交标题
   - 校验：至少拿到提交条数与 stat 汇总；只取标题与统计，不逐行读 diff

4. **按规则定级**
   - 输入：步骤 3 的事实
   - 产出：`verdict` 与一句理由
   - 校验：命中且只命中下表一行

   | 条件 | verdict |
   |---|---|
   | 变更全部落在文档、CI、测试、示例目录 | skip |
   | 有缺陷修复，且涉及本仓库实际使用的模块 | follow |
   | 有新增能力，不改动既有接口 | watch |
   | 主版本跃迁、目录重构、许可证变更、依赖大改 | watch，并在 summary 标出风险 |
   | 上游归档或转向新仓库 | skip，并在 summary 注明后继地址 |

5. **产出摘要**
   - 输入：步骤 3 事实与步骤 4 结论
   - 产出：`{{summary}}`
   - 校验：≤ 10 行；含提交条数、主要变更面、一句跟进建议；不含 diff 原文

## 完成判据

`verdict` 属于枚举之一且理由非空；`summary` 已生成且不超过 10 行。上游不可达时同样算完成（`verdict: unknown`），不阻塞调用方。

## 失败与回滚

- 上游不可达、认证失败 → 产出 `unknown`，记录错误原文，结束。不重试超过一次。
- 基线 sha 解析失败 → 终止，不上报 `skip`（无法对比不等于没有变化）。
- 本方案只读，无回滚动作：不 fetch 到工作区，不修改任何子模块指针。

## 派生的调度

无。周期触发由 `schedules/weekly-submodule-watch.md` 统一管理，本方案自身不创建调度。
