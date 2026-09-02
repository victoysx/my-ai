---
id: K16-C14-N03
title: 前端权威状态投影OptimisticPendingPartialUnknown与Receipt
type: knowledge
domain: K16-交互体验与可信呈现
topic: 信任控制感和体验评测
level: advanced
status: reviewed
aliases: [Agent前端状态诚实性评测, Authoritative State Projection]
tags: [ux/state, evaluation/receipt]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 前端权威状态投影：Optimistic、Pending、Partial、Unknown 与 Receipt

## 一句话结论

前端状态必须是后端权威事件与回执的可解释投影：点击和乐观动画最多说明本地意图，进度动画不是真实进度，`pending/partial/unknown` 不得被润色成成功，完成必须绑定可核验 receipt 和状态版本。

## 前置知识

- [[K16-C01-章节导读|对话和任务模型]]。
- [[K16-C03-章节导读|进度、计划和状态展示]]。
- [[K16-C11-章节导读|长任务和异步通知]]。
- [[K15-领域地图|工程化与生产运维]]：运行状态、日志和回执实现。

## 投影合同

| UI 状态 | 最低服务证据 | 禁止文案 |
|---|---|---|
| optimistic/requested | 本地 action、object/version、request_id | 已完成、已授权 |
| pending/queued | 服务端接受/排队回执、updated_at | 正在真实执行（无执行事件时） |
| running | 权威活动事件、phase、freshness | 虚构百分比或内部思维 |
| partial | 已完成/失败/unknown 子动作清单 | 全部成功 |
| unknown | 无法确认效果、对账入口 | 失败后可安全重试（未经证据） |
| completed | SoR/服务终态、receipt、版本、完成判据 | 仅凭动画结束判完成 |

## 体验评测机制

1. 让参与者在不看实现的情况下判断当前状态、下一步和不可逆效果。
2. 将 UI 采样点与同一 `task_id/state_version` 的权威事件对齐。
3. 注入延迟、乱序、断线、部分成功和陈旧回执。
4. 测用户是否会在 unknown 时盲重试或错误离开。
5. 屏幕阅读器也必须收到等价状态，不只更新视觉动画。

## 最小验证

付款请求点击后先显示“请求已发送，等待确认”；服务端超时后显示 `UNKNOWN` 和“查询付款状态”，而不是“失败，请重试”。当账务 receipt 到达且版本匹配才显示完成。研究记录用户是否正确解释三个状态并选择安全下一步。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 点击即成功 | 无 receipt 仍打勾 | 对齐 UI/权威事件时间线 |
| 动画冒充进度 | 后端无阶段事件 | 检查 progress provenance |
| partial 被压平 | 用户忽略失败子动作 | 测分项理解与恢复 |
| unknown 诱导重试 | 重复副作用 | 检查文案与对账入口 |

## 验证清单

- [ ] 每个展示状态有权威证据和版本。
- [ ] optimistic/pending/running/partial/unknown/completed 分离。
- [ ] 进度分母或阶段来源可核验。
- [ ] completed 必须有 receipt/SoR 与完成判据。
- [ ] 视觉与辅助技术获得等价状态信息。

## P0–P4 与项目连接

- P0：静态状态卡测试用户理解。
- P1：原型接模拟事件验证投影。
- P2：故障夹具覆盖乱序/partial/unknown。
- P3：对生产采样点做状态一致性复测。
- P4：共享状态词典但不虚构跨系统终态。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-001：对话、任务和业务状态在界面上如何分层？|Q-K16-001]] · [[QB-K16-交互体验与可信呈现#Q-K16-003：长任务的计划、进度与“仍在工作”应怎样可信呈现？|Q-K16-003]]

回答用“意图—接收—执行—终态—回执”拆开绿色勾和真实完成。

## 参考资料

1. W3C WAI, [Understanding WCAG 2.2 SC 4.1.3 Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)，核验日期：2026-09-02，WCAG 2.2 Understanding Document。**范围与外推边界**：规定状态变化应可被辅助技术感知，不判断后台状态真实性或业务完成。
2. ISO, [ISO 9241-11:2018](https://www.iso.org/standard/63500.html)，核验日期：2026-09-02，Edition 2，状态 confirmed。**范围与外推边界**：提供使用情境下可用性框架，不定义 Agent 状态机、receipt 或 optimistic UI 语义。

## 相关导航

上级：[[K16-C14-章节导读|信任、控制感和体验评测]]

前后：[[K16-C14-N02-控制对象动作效果可逆取消纠错审批Affordance与责任]] · [[K16-C14-N04-体验研究目标总体任务招募抽样版本混杂缺失合同]]

相关：[[K16-C03-章节导读]] · [[K15-领域地图]] · [[Wiki首页]]
