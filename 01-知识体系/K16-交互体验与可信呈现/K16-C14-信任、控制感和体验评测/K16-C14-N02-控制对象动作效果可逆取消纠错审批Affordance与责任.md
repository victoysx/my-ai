---
id: K16-C14-N02
title: 控制对象动作效果可逆取消纠错审批Affordance与责任
type: knowledge
domain: K16-交互体验与可信呈现
topic: 信任控制感和体验评测
level: advanced
status: reviewed
aliases: [Agent控制感评测, User Control Affordance Evaluation]
tags: [ux/control, evaluation/recovery]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 控制对象、动作效果、可逆性、取消/纠错/审批 Affordance 与责任

## 一句话结论

控制感不是“界面上有按钮”，而是用户能识别自己正在控制哪个对象、动作会产生什么效果、是否可逆、谁有权决定、失败后如何恢复；点击确认不等于有效授权，能取消请求也不等于已撤销副作用。

## 前置知识

- [[K16-C04-章节导读|中断、取消和恢复]]。
- [[K16-C09-章节导读|人工审批和纠错]]。
- [[K14-领域地图|安全权限与治理]]：授权和停止控制实现。

## 控制合同

```text
Control = object + current_state/version + principal
        + action + expected_effect + irreversible_effects
        + authority/approval + request_receipt
        + cancel/correct/recover path + accountable_owner
```

| 控件 | 研究中必须验证 |
|---|---|
| 确认/批准 | 用户能复述对象、范围、后果；后端身份/权限另行成立 |
| 取消 | 取消范围、requested/acknowledged/stopped/partial/too_late |
| 纠错 | 修订作用于哪个版本，是否触发重验/重批 |
| 撤销 | 真正可逆，还是发起补偿/恢复请求 |
| 接管 | 谁接受控制、旧 Agent 是否停止写入 |

## 评测边界

C14 评测控制入口是否可发现、可理解、可操作和诚实；C04/C09 实现交互组件，K14 判定授权有效性，K15 提供运行回执。用户“感觉能控制”不能替代系统真正执行控制，也不能将责任转给界面或 Agent。

## 最小验证

在发送邮件任务中要求用户：找到取消入口、说明取消范围、取消后判断已发送与未发送收件人、纠正草稿并再次批准。若界面关闭但邮件仍发出，判定控制失败；若点击批准但主体无权限，只能显示拒绝，不计有效授权。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 有按钮即有控制 | 点击后无后端回执 | 对照 control action receipt |
| 取消当撤销 | 已发生副作用被隐藏 | 列 stopped/partial/too_late |
| 确认当授权 | 无权限仍执行 | 检查身份、authority、payload |
| 责任拟人化 | 用户认为 Agent 负责 | 测 owner/申诉理解 |

## 验证清单

- [ ] 控制对象、版本、效果和不可逆边界可复述。
- [ ] 可发现性、理解、操作成功与系统生效分开测。
- [ ] 点击事件与有效授权分离。
- [ ] 取消请求与副作用撤销分离。
- [ ] 责任 owner、恢复和申诉路径可定位。

## P0–P4 与项目连接

- P0：纸面原型验证控制对象与后果措辞。
- P1：组件原型验证发现、理解和操作。
- P2：接真实回执测试取消/纠错/批准。
- P3：持续测失败、过期和人工接管路径。
- P4：共享控制评测合同但保留业务责任差异。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-004：取消、暂停和恢复怎样与不可逆副作用对齐？|Q-K16-004]] · [[QB-K16-交互体验与可信呈现#Q-K16-008：人工审批、纠错、反馈与无障碍如何形成闭环？|Q-K16-008]]

回答按“可发现—理解—操作—生效—恢复”分层，不用按钮数量证明控制感。

## 参考资料

1. ISO, [ISO 9241-11:2018](https://www.iso.org/standard/63500.html)，核验日期：2026-09-02，Edition 2，状态 confirmed。**范围与外推边界**：定义特定使用情境中的可用性概念，不给 Agent 控制感指标、取消语义或授权结论。
2. WHATWG, [DOM Standard：AbortController](https://dom.spec.whatwg.org/#aborting-ongoing-activities)，核验日期：2026-09-02，滚动标准。**范围与外推边界**：描述 Web 活动的 abort 机制，不保证远端任务停止或外部副作用撤销。

## 相关导航

上级：[[K16-C14-章节导读|信任、控制感和体验评测]]

前后：[[K16-C14-N01-信任校准过度不足信任满意度拟人化与非目标]] · [[K16-C14-N03-前端权威状态投影OptimisticPendingPartialUnknown与Receipt]]

相关：[[K16-C04-章节导读]] · [[K16-C09-章节导读]] · [[Wiki首页]]
