---
id: K17-C05-N05
title: 会议邮件信号Provenance候选字段与人工确认
type: knowledge
domain: K17-业务架构与行业应用
topic: 销售
level: advanced
status: reviewed
aliases: [销售信号抽取, Sales Signal Extraction]
tags: [sales/extraction, provenance/human-review]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 会议邮件信号 Provenance 候选字段与人工确认

## 一句话结论

会议与邮件中的预算、需求、时间、竞争和下一步只能先成为带来源片段、时点、说话人/发送者与不确定性的候选字段；摘要或模型推断不能直接升级为 CRM 事实、客户承诺或机会阶段。

## 前置知识

- [[K17-C05-N02-CRM业务对象SoR与身份解析|CRM 对象与 SoR]]。
- [[K17-C06-N04-会议录音转写说话人异议决定与行动项|会议证据对象]]。

## 候选字段合同

| 字段 | 内容 |
|---|---|
| target object/field | 计划更新哪个 CRM 对象字段？ |
| source artifact | 邮件、附件、录音或转写的稳定 ID/版本 |
| source span | 时间码、段落或邮件 message-id |
| speaker/sender | 身份是否已验证，代表个人还是组织？ |
| extracted value | 原始表述与规范化候选值 |
| modality | 明示事实、意向、条件、疑问、否定或模型推断 |
| as-of/validity | 何时表达，是否已被后续消息替代？ |
| conflicts | 与 CRM、其他参与者或新邮件的冲突 |
| review state | 待确认、接受、修订、拒绝或过期 |

客户说“预算可能有”不能规范化为“预算已批准”；销售说“我争取下周报价”也不能写成客户交期承诺。说话人归属不确定时，必须保留候选而不是猜测。

## 从证据到写入

```text
原始材料 -> 候选字段 -> 冲突检查 -> owner 确认
                |-> unknown        |-> 接受/修订/拒绝
                                    -> CRM diff
```

## 最小可验证示例

会议中客户采购说“如果法务通过，可能在第四季度启动”，销售同事随后邮件写“客户 Q4 上线”。Agent 应保留条件语气和两条来源，标出简化冲突，要求 opportunity owner 确认，不能直接把 close date 改成 Q4。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 摘要变事实 | 找不到字段原文 | 要求 source span |
| 条件语气丢失 | “可能”变“确认” | 比较 modality |
| 说话人错配 | 销售意见当客户意见 | 核对身份与时间码 |
| 旧信号覆盖新信号 | 撤回后仍显示旧值 | 检查替代关系与 as-of |

## 验证清单

- [ ] 每个候选字段能定位原始材料和版本。
- [ ] 事实、意向、条件、否定和推断分层。
- [ ] 身份、时间与冲突显式可见。
- [ ] owner 可接受、修订、拒绝并留下原因。
- [ ] 候选未直接冒充 CRM 事实或客户承诺。

## P0–P4 与项目连接

- P0：用条件语气、否定、错说话人和撤回样本测试。
- P1：实现候选字段、provenance 和 review state。
- P2：交付只读抽取与人工确认工作台。
- P3：在 [[P3-项目地图|P3-SALES 销售协同系统]]连接真实会议与邮件。
- P4：平台复用候选 schema，业务租户定义字段 owner。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-005：销售 Agent 写 CRM 时怎样保证数据与承诺边界？|Q-K17-005]]

回答按“来源定位—模态—冲突—人工确认—diff”展开，避免只谈抽取准确率。

## 参考资料

1. W3C, [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/)，核验日期：2026-09-02，W3C Recommendation（2013-04-30）。**范围与外推边界**：PROV-O 支持实体、活动和主体的 provenance 表达，不证明邮件/录音真实、说话人正确或候选值适合写 CRM。

## 相关导航

上级：[[K17-C05-章节导读|销售]]

前后：[[K17-C05-N04-线索评分排序校准偏差漂移与解释边界]] · [[K17-C05-N06-CRM写入DiffSchemaOwnerCAS幂等回执与对账]]

相关：[[K17-C06-N04-会议录音转写说话人异议决定与行动项]] · [[Wiki首页]]
