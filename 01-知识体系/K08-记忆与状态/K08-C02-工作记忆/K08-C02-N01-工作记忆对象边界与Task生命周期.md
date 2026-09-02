---
id: K08-C02-N01
title: 工作记忆对象边界与 Task 生命周期
type: knowledge
domain: K08-记忆与状态
topic: 工作记忆
level: advanced
status: reviewed
aliases:
  - Agent Working Memory Boundary
  - Task Scoped Working State
tags:
  - agent/memory
  - memory/working-state
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 工作记忆对象边界与 Task 生命周期

## 一句话结论

Agent 工作记忆是一个 `task_id` 生命周期内、由任务 Runtime 拥有的有限工作状态；对话历史是候选输入，渲染上下文是逐调用投影，运行状态是编排控制事实，长期记忆是跨任务门控对象，五者不能互换。

## 五对象边界

| 对象 | 回答的问题 | Owner | 生命周期 | 典型内容 |
|---|---|---|---|---|
| 对话历史 | 谁说/返回过什么 | 会话与消息系统 | 会话保留窗口 | 原始消息、工具 response |
| 工作记忆 | 当前任务还必须知道什么 | task runtime | 单个任务 | 目标、约束、事实引用、进度、未决项 |
| 渲染上下文 | 本次调用实际让模型看到什么 | context builder | 单次调用 | system/tool schema、状态投影、当前输入 |
| 运行状态 | 工作流处于哪个节点、可做何迁移 | orchestrator | 一次 run/workflow | node、attempt、locks、receipts |
| 长期记忆 | 哪些信息经准入后可影响未来任务 | memory service/业务 owner | 跨任务 | 情景、语义、程序性对象 |

`history != memory`，`working state != rendered prompt`。工作记忆可以引用历史消息或运行状态，却不能吞并其 Owner；render 里出现某字段也不证明它已被 canonical state 接纳。

## Task 生命周期

```text
created → initialized → active ↔ waiting
                         ├→ blocked
                         ├→ completed
                         ├→ cancelled
                         ├→ budget_exhausted
                         └→ unknown
terminal → clearing → cleared
```

- `created`：取得唯一 `task_id`，尚未接受业务目标。
- `initialized`：冻结主体/租户/用途、目标、策略和预算版本。
- `active/waiting`：只允许以当前 revision 更新；外部动作终态未知时保持 `unknown` 证据，不猜测成功或失败。
- `terminal`：禁止新业务步骤，但允许生成清理证据与长期候选。
- `cleared`：任务状态不再供新调用投影；这不等于消息、日志、checkpoint 或长期记忆已经依法删除。

## 最小对象合同

```yaml
task_scope:
  task_id: task_8f...
  run_id: run_31...
  tenant_id: tenant_a
  principal_id: user_17
  purpose: research_report
  opened_at: 2026-09-02T10:00:00+08:00
working_state_ref:
  revision: 12
  schema_version: wm.v1
  status: active
  owner: task_runtime
```

`thread_id/session_id/run_id/task_id` 都必须有明确定义；不能因为框架把 thread state 叫“short-term memory”，就默认一个 thread 等于本系统的一项任务。

## 最小可验证场景

研究 Agent 接受“只用官方一手资料，形成中文报告”的任务：

1. 原始用户消息属于 history。
2. “只用一手资料”和“中文”被接受为工作记忆硬约束。
3. 浏览器当前标签和工具 attempt 属于 runtime/工具轨迹。
4. 本次模型调用只投影当前问题、硬约束和已核验证据索引。
5. 任务完成后提出“用户偏好中文”为长期候选，但不能在 C02 直接提交。

若下一任务打开，旧 task state 必须默认不可见；即使使用同一 session，也要经过显式继承合同。

## 常见失败与诊断

- **全文历史直接当工作记忆**：检查是否存在 accepted/rejected 裁决；没有则只是 raw input。
- **prompt 是唯一状态源**：重启 context builder 后无法重建任务事实，说明 canonical state 缺失。
- **workflow checkpoint 被叫长期记忆**：检查未来用途和 C07 提交回执；没有则仍是恢复对象。
- **旧任务残留**：新 `task_id` 的首个 projection 含旧状态，沿 `source_task_id` 查泄漏路径。
- **清理成功误报删除完成**：核对 message/checkpoint/log/long-term 四个 Owner 的独立 receipt。

## 工程不变量

1. 每个 projection 绑定唯一 `task_id + state_revision`。
2. 新 task 默认零继承；显式继承只能传引用和裁决，不复制隐含 prompt。
3. task terminal 后不得再生成业务动作，除非建立新的恢复/补偿任务。
4. Runtime 控制状态不因写入工作记忆而改变其权威 Owner。
5. 工作记忆不承担跨会话持久化；需要恢复时调用 [[K08-C11-章节导读|C11]] 的 checkpoint 合同。

## 指标与分母

- **跨任务残留率**：分子为新任务首个 projection 中出现且无显式继承 receipt 的旧任务项数；分母为被审计的新任务首个 projection 数；按主体切换/同主体分层。
- **对象误归属率**：分子为 history/runtime/checkpoint/long-term 对象被工作记忆声明为权威源的裁决数；分母为完成 Owner 审查的工作状态项数。
- **生命周期终态覆盖率**：分子为具有终态和清理 receipt 的 task 数；分母为越过观察窗口且应终止的 task 数；观察窗和目标值为 `policy/calibration_required`。

## 验证清单

- [ ] history、working state、render、runtime 和 long-term 五个 Owner 可区分。
- [ ] task/thread/session/run 的对应关系有版本化合同。
- [ ] `unknown` 不被映射成 completed 或 failed。
- [ ] 新任务默认不继承旧工作状态。
- [ ] 清理 receipt 不被称为长期删除证明。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：用同一会话连续开两个 task，断言旧状态不进入新 projection。
- [[OC-P1-02-项目总览|OpenClaw Runtime 会话上下文与记忆]]：只作 task/session/runtime 映射案例。
- 面试题：[[QB-K08-记忆与状态#Q-K08-001：怎样区分上下文、长期记忆、RAG 与权威状态？|Q-K08-001]]。

## 权威资料与事实边界

- [Baddeley, Working Memory](https://doi.org/10.1126/science.1736359)（Science 255, 1992；核验：2026-09-02）：支撑人类认知中临时保持与加工的术语背景；本文 task lifecycle 是工程模型，不是认知科学结论。
- [LangGraph Memory](https://docs.langchain.com/oss/python/concepts/memory)（官方文档；核验：2026-09-02）：其实现将 short-term memory 表达为 thread-scoped state 并可通过 checkpoint 持久化；这只是厂商实现，不规定本 Wiki 的 task/session 边界。

## 关联导航

[[K08-C02-章节导读|章节导读]] · [[K08-C01-N01-记忆与历史日志状态缓存外部知识的边界|分类总边界]] · [[K08-C02-N02-结构化Task-State槽位不变量与来源|下一页：结构化 Task State]] · [[K08-C11-章节导读|状态持久化与恢复]] · [[K08-领域地图]]
