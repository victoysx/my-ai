---
id: K17-C03-N08
title: 客服ResolvedClosedReopened终态与服务恢复纠正
type: knowledge
domain: K17-业务架构与行业应用
topic: 客服
level: advanced
status: reviewed
aliases: [客服工单终态, Customer Service Resolution Lifecycle]
tags: [customer-service/state, service-recovery/correction]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 客服 Resolved Closed Reopened 终态与服务恢复纠正

## 一句话结论

`closed` 是工单管理状态，不等于客户问题已 `resolved`；解决必须绑定具体诉求、证据、外部动作终态与客户可理解通知，错误承诺、动作失败或复发应触发 reopened、纠正和服务恢复，而不是覆盖历史。

## 前置知识

- [[K17-C03-N05-客服受控动作权限审批幂等PartialUnknown对账补偿|受控动作终态]]。
- [[K17-C03-N07-人工接管队列Owner技能容量客户可见性与Fencing|人工接管队列]]。

## 工单与问题状态

| 状态 | 语义 | 不能推断 |
|---|---|---|
| pending_customer | 等待客户补充且已明确缺口/期限 | 客户沉默不等于同意或解决 |
| pending_internal | 等待内部系统/团队 | 不能对客户声称已完成 |
| resolved | 所有范围内诉求有证据完成或明确决定 | 不等于工单已归档 |
| closed | 工单按 policy 归档/停止活跃处理 | 不证明客户满意或外部动作成功 |
| reopened | 新证据、复发、未完成或客户异议 | 不应抹掉原解决记录 |
| corrected | 错误内容/动作已更正并通知 | 不保证所有下游影响消失 |

## 解决证据包

按诉求列出 `request_id`、期望结果、实际结果、SoR 回执、客户通知、剩余 unknown、无法满足原因、owner 和复开条件。多诉求会话不能因其中一项完成而整体 resolved。

```text
IN_PROGRESS -> PENDING_* -> RESOLVED -> CLOSED
                      |          |         |-> REOPENED
                      |          +-> CORRECTION_REQUIRED
                      +-> PARTIAL/UNKNOWN
```

## 服务恢复

发现错误承诺、隐私泄露、越权动作或漏转后，应冻结相关自治、保留证据、纠正错误信息、对账实际影响、通知受影响客户、执行经授权补救并进入复盘。补救不等于删除历史，也不保证恢复原状。

## 最小可验证示例

Agent 回答退货流程后自动关单，但退款仍 `UNKNOWN`。正确状态是 `PENDING_INTERNAL/PARTIAL`；对账资金与订单，通知客户当前进展。若后来发现重复退款，reopen 并执行纠正，不能保留 closed 来美化 FCR。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| closed 当 resolved | 客户复开但指标仍算一次解决 | 检查诉求级证据 |
| 客户沉默即完成 | 仍有未决动作 | 查 pending 原因和通知 |
| 多诉求被吞 | 次要问题完成即关单 | 对照 request list |
| 纠正覆盖历史 | 找不到错误承诺 | 保留版本与审计事件 |

## 验证清单

- [ ] 每个客户诉求有独立解决/未决状态。
- [ ] resolved 绑定 SoR 回执、通知和剩余 unknown。
- [ ] closed、满意、解决和外部成功未混淆。
- [ ] reopened/corrected 保留历史与影响对账。
- [ ] 自动关单不会隐藏 partial、unknown 或客户异议。

## P0–P4 与项目连接

- P0：用多诉求、客户沉默、退款 unknown 和复发夹具测试。
- P1：实现诉求级状态、解决证据包和复开事件。
- P2：先影子建议 resolved，不自动 close。
- P3：在 [[P3-CS-项目总览|P3-CS 智能客服 Agent]]验证工单闭环。
- P4：平台复用状态模型，租户配置关闭与恢复 policy。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-003：客服 Agent 如何在自动解决率与误操作风险间设边界？|Q-K17-003]]

回答必须明确 closed 不等于 resolved，并用诉求级证据、复开和纠正收尾。

## 参考资料

1. ISO, [ISO 10002:2018](https://www.iso.org/standard/71580.html)，核验日期：2026-09-02。**范围与外推边界**：投诉处理指南支持组织过程改进，但不定义本系统 resolved/closed 状态、FCR 口径或法律补救义务。
2. OMG, [BPMN 2.0.2](https://www.omg.org/spec/BPMN)，核验日期：2026-09-02。**范围与外推边界**：流程事件表示不证明客户问题已解决或外部动作完成。

## 相关导航

上级：[[K17-C03-章节导读|客服]]

前后：[[K17-C03-N07-人工接管队列Owner技能容量客户可见性与Fencing]] · [[K17-C03-N09-客服AgentOfflineShadow双轨严重错误体验与推广门禁]]

相关：[[K13-领域地图]] · [[Wiki首页]]
