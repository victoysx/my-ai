---
id: K17-C05-N02
title: CRM业务对象SoR与身份解析
type: knowledge
domain: K17-业务架构与行业应用
topic: 销售
level: advanced
status: reviewed
aliases: [CRM对象合同, CRM System of Record]
tags: [sales/crm, data/identity-resolution]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# CRM 业务对象 SoR 与身份解析

## 一句话结论

lead、account、contact、opportunity 和 activity 是职责不同的业务对象；CRM memory、对话历史或向量召回都不是 System of Record，任何合并、转化和写入都必须回到权威对象、稳定身份与当前版本。

## 前置知识

- [[K17-C05-N01-销售任务自治分层与商业承诺边界|销售自治分层]]。
- [[K10-领域地图|记忆系统]]：模型记忆与持久状态。
- [[K05-领域地图|上下文工程]]：上下文不是权威数据库。

## 对象边界

| 对象 | 业务含义 | 常见混淆 |
|---|---|---|
| lead | 尚待资格确认的线索 | 不等于已识别 contact 或有许可联系人 |
| account | 组织、家庭或业务关系主体 | 公司名相同不代表同一法律/业务实体 |
| contact | 与账户关联的自然人及角色 | 邮箱相同也可能变更主体或用途 |
| opportunity | 某次潜在交易及阶段、价值、owner | 不等于 account 的永久价值 |
| activity | 通话、会议、邮件或任务事件 | 事件记录不证明内容真实或达成承诺 |

## SoR 与身份解析合同

每个对象至少记录 `source_system`、稳定 ID、租户、schema/version、owner、last_modified_at、来源和冲突状态。身份解析输出应是“候选匹配 + 依据 + 冲突”，不是模型直接覆盖主记录。

```text
NEW_CANDIDATE -> POSSIBLE_MATCH -> HUMAN_CONFIRMED
       |               |-> CONFLICT / SPLIT
       +-> NEW_RECORD  +-> MERGED_WITH_RECEIPT
```

合并必须保留原始标识、字段级 provenance、撤销/拆分能力和下游影响清单。CRM 缓存或模型记忆仅能加速定位，不能在权威记录冲突时胜出。

## 最小可验证示例

两个同名联系人分别属于母子公司，且共享前台邮箱。Agent 应返回两个候选和证据差异，停止自动合并；销售确认稳定身份后，才可关联对应机会并保存合并/不合并决定。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| memory 当 SoR | 对话中的旧职务覆盖 CRM | 查权威 ID、版本和更新时间 |
| 名称即身份 | 同名账户被合并 | 比较注册标识、域名、地址和 owner |
| lead 等同 contact | 未确认主体进入外联 | 查转化与许可状态 |
| 活动当承诺 | 会议提及写成已同意 | 回看原始证据和批准 |

## 验证清单

- [ ] 五类核心对象职责与关系清晰。
- [ ] 每个对象有稳定 ID、租户、owner 和版本。
- [ ] 身份解析保留候选、依据、冲突与人工决定。
- [ ] 合并可追踪、可拆分并评估下游影响。
- [ ] CRM memory 未被当作 SoR。

## P0–P4 与项目连接

- P0：用同名、共享邮箱、换职和母子公司夹具测试。
- P1：实现对象 schema、identity candidate 和冲突状态。
- P2：接入只读 CRM 并输出可审查匹配。
- P3：在 [[P3-项目地图|P3-SALES 销售协同系统]]验证真实对象关系。
- P4：平台复用解析框架，租户决定 SoR 与合并政策。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-005：销售 Agent 写 CRM 时怎样保证数据与承诺边界？|Q-K17-005]]

高频回答要先区分对象和 SoR，再说明候选匹配、人工确认及可逆合并。

## 参考资料

1. W3C, [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/)，核验日期：2026-09-02，W3C Recommendation（2013-04-30）。**范围与外推边界**：提供 provenance 表达词汇，不定义 CRM 对象 schema，也不证明身份匹配正确。
2. NIST, [Privacy Framework 1.0](https://www.nist.gov/privacy-framework/privacy-framework)，核验日期：2026-09-02，稳定版本 1.0（2020-01）。**范围与外推边界**：支持隐私风险管理，不规定 CRM 必须采用何种对象模型或身份合并规则。

## 相关导航

上级：[[K17-C05-章节导读|销售]]

前后：[[K17-C05-N01-销售任务自治分层与商业承诺边界]] · [[K17-C05-N03-销售数据来源联系许可同意地域用途抑制与删除]]

相关：[[K10-领域地图]] · [[K05-领域地图]] · [[Wiki首页]]
