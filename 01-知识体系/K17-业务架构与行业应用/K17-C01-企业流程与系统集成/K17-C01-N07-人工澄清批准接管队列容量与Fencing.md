---
id: K17-C01-N07
title: 人工澄清批准接管队列容量与Fencing
type: knowledge
domain: K17-业务架构与行业应用
topic: 企业流程与系统集成
level: advanced
status: reviewed
aliases: [企业流程人工接管, Human Handoff Queue]
tags: [human/handoff, workflow/fencing]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 人工澄清、批准、接管队列、Owner、容量、SLA、Control Epoch 与 Fencing

## 一句话结论

“转人工”不是结束状态：澄清、批准和接管是不同工作队列，必须有 owner、技能、优先级、证据包、容量、时限、替补和客户/员工可见状态；人工接管后需用 control epoch/fencing 阻止 Agent 继续写入。

## 前置知识

- [[K17-C01-N05-主体委托权限批准职责分离与Payload绑定|批准合同]]。
- [[K17-C01-N06-业务动作状态幂等对账补偿与权威终态|动作状态与对账]]。
- [[K14-领域地图|安全权限与治理]]：通用审批和紧急停止控制。

## 三类人工任务

| 队列 | 人类要做的决定 | 接管包必须包含 |
|---|---|---|
| 澄清 | 补事实、解冲突、确认意图 | 原文、候选字段、冲突、unknown、截止 |
| 批准 | 接受/拒绝特定 payload 与风险 | 主体、权限、版本、diff、影响、有效期 |
| 接管 | 接受流程控制并继续处理 | 时间线、SoR 快照、已做动作/回执、禁做项、下一步 |

入队或 `assigned` 不等于有人已接受。接管完成需显式 `accepted_by_human`、新的 control epoch 和写权限 fencing；旧 epoch 的 Agent 尝试必须被拒绝。SLA、容量和升级阈值来自现场基线或 `policy`，否则写 `calibration_required`。

## 接管状态

```text
NEEDS_HUMAN -> QUEUED -> ASSIGNED -> ACCEPTED_BY_HUMAN
            -> EXPIRED / REASSIGNED / EMERGENCY_ESCALATED

每次控制权变化：epoch += 1；旧 epoch 禁止写入。
```

## 最小可验证示例

Agent 发现订单地址冲突，生成澄清包并入队。值班人员接受后 epoch 从 4 变为 5；Agent 稍后收到旧工具回调并尝试用 epoch 4 更新订单，执行层拒绝。人员修改完成后，以新版本和回执决定是否恢复 Agent，而非并行抢写。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 入队当接管 | 工单长期无人看 | 查 accepted_by_human 与容量 |
| 三类任务混队 | 批准人缺上下文 | 分类技能与证据包 |
| 人机同时写 | 状态来回覆盖 | 检查 epoch/fencing |
| SLA 无容量模型 | 高峰全部过期 | 测到达率、处理时长、替补 |

## 验证清单

- [ ] 澄清、批准、接管任务和责任不同。
- [ ] owner、替补、技能、优先级、容量和升级明确。
- [ ] queued/assigned/accepted_by_human 分离。
- [ ] 接管包含时间线、SoR、回执、unknown 与禁做项。
- [ ] control epoch/fencing 阻止过期 Agent 继续副作用。

## P0–P4 与项目连接

- P0：用离线任务包测试人工可理解性。
- P1：实现三类队列和接管确认。
- P2：影子试点测容量、过期和重新分配。
- P3：演练高峰、人员不可达和人机抢写。
- P4：平台化队列能力但保留业务技能与 owner。

## 面试连接

关联：[[QB-K04-Agent系统架构#Q-K04-015：人工审批在状态机中应是什么对象，而不是一个布尔值？|Q-K04-015]] · [[QB-K17-业务架构与行业应用#Q-K17-006：办公自动化如何处理跨系统长事务和部门交接？|Q-K17-006]]

回答必须说清“谁何时真正接管”以及旧 Agent 如何被 fencing。

## 参考资料

1. OMG, [BPMN 2.0.2](https://www.omg.org/spec/BPMN/)，核验日期：2026-09-02，正式版本 2.0.2。**范围与外推边界**：可表达人工任务、消息和升级流程，不定义组织队列容量、SLA 或 control epoch 实现。
2. NIST, [AI RMF 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)，核验日期：2026-09-02，AI 100-1（2023）。**范围与外推边界**：支持角色、监督和风险处置，不证明某人工接管设计有效或给固定时限。

## 相关导航

上级：[[K17-C01-章节导读|企业流程与系统集成]]

前后：[[K17-C01-N06-业务动作状态幂等对账补偿与权威终态]] · [[K17-C01-N08-端到端流程观测证据包一致性偏差与责任审计]]

相关：[[K14-领域地图]] · [[Wiki首页]]
