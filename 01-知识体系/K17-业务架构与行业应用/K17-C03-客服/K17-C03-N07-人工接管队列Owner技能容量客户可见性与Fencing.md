---
id: K17-C03-N07
title: 人工接管队列Owner技能容量客户可见性与Fencing
type: knowledge
domain: K17-业务架构与行业应用
topic: 客服
level: advanced
status: reviewed
aliases: [客服人工接管队列, Customer Service Human Handoff]
tags: [customer-service/handoff, operations/fencing]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 人工接管队列 Owner 技能容量客户可见性与 Fencing

## 一句话结论

工单 created 或 queued 只证明进入系统，不等于有人接手；客服接管需要可见 owner/替补、所需技能、容量、认领回执、客户等待状态和 fencing，防止 Agent 与坐席同时回复或执行冲突动作。

## 前置知识

- [[K17-C03-N03-意图紧急度影响置信技能组路由与关单边界|风险与技能路由]]。
- [[K17-C03-N06-客服会话事实诉求动作回执Unknown与Provenance摘要|接管摘要]]。
- [[K15-领域地图|工程化与生产运维]]：通用队列与运行监控。

## 接管队列合同

| 字段 | 要求 |
|---|---|
| case/priority | 工单、影响、紧急度、等待开始和 policy 版本 |
| required skill | 产品、账务、语言、专业资质和权限 |
| owner/substitute | 当前负责人、替补、值班/离线状态 |
| queue state | created、queued、assigned、acknowledged、active |
| capacity | 到达率、处理分布、当前积压和可用技能容量 |
| handoff package | 原文、事实、诉求、动作、回执、unknown、禁做项 |
| customer visibility | 已入队、预计下一更新、可用替代渠道和变化通知 |
| fencing | 当前执行权、lease/token、Agent 禁止动作和释放条件 |
| escalation | 超时、无人认领、技能缺失和高风险升级路径 |

SLA、容量和超时阈值必须来自 `contract`/`policy` 与现场校准；否则写 `calibration_required`。

## 状态与执行权

```text
CREATED -> QUEUED -> ASSIGNED -> ACKNOWLEDGED -> ACTIVE -> RESOLVED
                |-> UNOWNED / SKILL_MISSING / ESCALATED

进入 ASSIGNED/ACKNOWLEDGED 后签发 human_fence；Agent 只读或暂停受控动作。
```

客户应看到“已排队、已认领、处理中”差异，而不是统一显示“已转人工”。坐席释放执行权或租约过期前，Agent 不应恢复写操作。

## 最小可验证示例

Agent 将高风险退款工单入队，但账务组已满。系统应显示 `QUEUED/SKILL_MISSING`、通知客户下一更新并升级替补；不能显示“专员处理中”。坐席认领后，fencing 阻止 Agent 同时重试退款。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| queued 当接手 | 无 owner/ack 仍称处理中 | 查 queue state 和 receipt |
| 技能不匹配 | 工单反复转派 | 核对 required skill |
| 无 fencing | Agent 与人重复回复/退款 | 查执行权 token/lease |
| 容量名义化 | 高风险队列持续积压 | 对照到达/处理/班次分布 |

## 验证清单

- [ ] created/queued/assigned/acknowledged/active 可区分。
- [ ] owner、替补、技能和升级路径经过演练。
- [ ] 客户能看到真实等待与状态变化。
- [ ] 人工接管时 Agent 写权限被 fencing。
- [ ] SLA/容量来自政策或标 `calibration_required`。

## P0–P4 与项目连接

- P0：用无人认领、技能缺失、队列拥塞和双写夹具测试。
- P1：实现队列状态、ack receipt 与 fencing token。
- P2：演练 owner/替补/升级和客户通知。
- P3：在 [[P3-CS-项目总览|P3-CS 智能客服 Agent]]校准坐席容量。
- P4：平台复用队列能力，租户维护技能和服务 policy。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-014：高影响行业的专业复核怎样进入服务容量和 SLA？|Q-K17-014]] · [[QB-K17-业务架构与行业应用#Q-K17-012：Agent 上线后如何重设计岗位分工、培训和升级路径？|Q-K17-012]]

回答应说清“入队不等于接管”和执行权 fencing，而不是只说失败转人工。

## 参考资料

1. OMG, [BPMN 2.0.2](https://www.omg.org/spec/BPMN)，核验日期：2026-09-02。**范围与外推边界**：可表达人工任务、角色和事件，不提供本组织坐席容量、SLA、认领语义或 fencing 实现。
2. ISO, [ISO 10002:2018](https://www.iso.org/standard/71580.html)，核验日期：2026-09-02。**范围与外推边界**：投诉处理指南不等于队列调度标准，也不给固定坐席时限。

## 相关导航

上级：[[K17-C03-章节导读|客服]]

前后：[[K17-C03-N06-客服会话事实诉求动作回执Unknown与Provenance摘要]] · [[K17-C03-N08-客服ResolvedClosedReopened终态与服务恢复纠正]]

相关：[[K15-领域地图]] · [[Wiki首页]]
