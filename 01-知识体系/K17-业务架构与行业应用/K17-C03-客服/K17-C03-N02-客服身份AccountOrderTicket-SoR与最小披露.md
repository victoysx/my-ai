---
id: K17-C03-N02
title: 客服身份AccountOrderTicket-SoR与最小披露
type: knowledge
domain: K17-业务架构与行业应用
topic: 客服
level: advanced
status: reviewed
aliases: [客服身份与对象合同, Customer Service Identity Boundary]
tags: [customer-service/identity, privacy/minimal-disclosure]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 客服身份 Account Order Ticket SoR 与最小披露

## 一句话结论

会话中的姓名、订单号、截图和陈述都是 untrusted data，不能单独证明主体；客服 Agent 必须从认证上下文解析 subject/account/order/ticket 的权威关系，并按当前动作最小披露，防止跨主体、跨账户和跨租户串读。

## 前置知识

- [[K17-C03-N01-客服任务自治分层与服务承诺边界|客服自治边界]]。
- [[K11-领域地图|安全、隐私与治理]]：身份、授权与隐私。

## 四类权威对象

| 对象 | SoR 需要确认 | 不可信替代 |
|---|---|---|
| subject | 认证主体、会话强度、代理/监护关系 | 文本自称、显示名、截图头像 |
| account | 稳定 ID、租户、角色、状态、owner | 邮箱相似、历史对话记忆 |
| order/service | 稳定 ID、账户关系、版本、金额/权益/状态 | 用户提供的编号或图片 |
| ticket/case | case ID、请求者、参与者、可见范围、状态 | 聊天线程号或模型摘要 |

认证回答“谁在交互”，授权还需回答“能对哪个对象执行什么”。知道订单号不等于有权查看；同一家庭、企业或代理关系也必须由权威授权记录证明。

## 最小披露合同

每次响应固定 `subject_id`、tenant、目的、对象、字段白名单和可见范围。先确认必要事实，再只返回完成任务所需字段；错误消息也不得泄露对象存在、他人姓名、地址或账户状态。

```text
UNVERIFIED -> AUTHENTICATED -> OBJECT_BOUND -> ACTION_AUTHORIZED
     |              |              |-> DENIED / CONFLICT
     +-> PUBLIC_INFO_ONLY           +-> STEP_UP_REQUIRED
```

## 最小可验证示例

用户给出他人订单截图并准确说出收件人姓名。Agent 仍只能提供公开流程；权威 account-order 关系不匹配时停止，不能确认订单是否存在，更不能披露物流或发起退款。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 截图当身份 | 凭图片读取订单 | 查认证 subject 与对象绑定 |
| 对象存在性泄漏 | 错误提示确认他人订单 | 检查 deny response |
| 对话 memory 当 SoR | 旧账户关系继续有效 | 查权威版本和时点 |
| 跨租户串读 | 同邮箱命中另一组织 | 固定 tenant 与稳定 ID |

## 验证清单

- [ ] subject、account、order 和 ticket 使用稳定权威 ID。
- [ ] 认证、对象绑定和动作授权分层。
- [ ] 用户文本/截图仅作线索，不能决定身份。
- [ ] 每个响应按目的和字段白名单最小披露。
- [ ] deny/错误响应不泄露对象存在或他人数据。

## P0–P4 与项目连接

- P0：用共享订单号、同名、代理关系和跨租户夹具测试。
- P1：实现 subject-object binding 与字段级披露。
- P2：接只读 SoR 并限制公共/认证两类回答。
- P3：在 [[P3-CS-项目总览|P3-CS 智能客服 Agent]]验证真实账户模型。
- P4：平台复用身份能力，租户决定代理和披露政策。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-003：客服 Agent 如何在自动解决率与误操作风险间设边界？|Q-K17-003]] · [[QB-K17-业务架构与行业应用#Q-K17-009：金融、医疗、法律等高影响行业怎样划定辅助边界？|Q-K17-009]]

回答强调“知道信息不等于拥有对象”，并区分认证、授权和最小披露。

## 参考资料

1. NIST, [SP 800-63-4: Digital Identity Guidelines](https://csrc.nist.gov/pubs/sp/800/63/4/final)，核验日期：2026-09-02，Final（2025-07）。**范围与外推边界**：覆盖数字身份、认证与联邦，不定义客服业务对象授权、代理关系或具体披露政策。
2. NIST, [Privacy Framework 1.0](https://www.nist.gov/privacy-framework/privacy-framework)，核验日期：2026-09-02，稳定版本 1.0（2020-01）。**范围与外推边界**：用于隐私风险管理，不给具体客服字段、法域结论或保留期限。

## 相关导航

上级：[[K17-C03-章节导读|客服]]

前后：[[K17-C03-N01-客服任务自治分层与服务承诺边界]] · [[K17-C03-N03-意图紧急度影响置信技能组路由与关单边界]]

相关：[[K11-领域地图]] · [[Wiki首页]]
