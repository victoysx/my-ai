---
id: K17-C04-N07
title: 审核批准FinalAssetPayloadHash有效期与职责分离
type: knowledge
domain: K17-业务架构与行业应用
topic: 营销与内容
level: advanced
status: reviewed
aliases: [营销内容批准证据, Content Approval Evidence]
tags: [content/approval, governance/separation-of-duties]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 审核批准 Final Asset Payload Hash 有效期与职责分离

## 一句话结论

批准必须绑定最终资产、完整 payload、渠道、受众、地域、时点和 hash；批准某个版本不等于批准后续文案、素材、收件/受众、附件、链接或渲染变化，内容变化后必须重新判断批准是否失效。

## 前置知识

- [[K17-C04-N03-Claim-Evidence断言产品事实SoR与夸大主张门禁|断言证据门禁]]。
- [[K17-C04-N04-素材RightsManifest版权肖像地域渠道期限与署名|Rights Manifest]]。
- [[K17-C06-N05-审批主体权限对象版本有效期撤回与职责分离|通用审批证据]]。

## 审核包与批准证据

| 内容 | 必需字段 |
|---|---|
| final asset | 所有媒体文件 ID/hash 和 lineage |
| payload | 标题、正文、受众、渠道、链接、附件、排期整体 hash |
| checks | 事实、权利、品牌、隐私、安全、可访问性结果与版本 |
| unresolved | unknown、例外、限定语和人工接受的残余风险 |
| approver | 验证主体、角色、租户和授权范围 |
| decision | approve/reject/revise、理由和条件 |
| validity | 发出、过期、撤回、替代和复核触发条件 |
| receipt | 权威审批系统的 decision ID 与时间 |

## 职责分离与失效

内容创作者、事实/权利/品牌 reviewer、批准人、发布执行者和发布后监测者应按风险分离。Agent 可汇总检查与路由，不能冒充任何批准主体。

```text
REVIEW_READY -> APPROVED(hash H1) -> READY_TO_PUBLISH(H1)
      |               |内容变化为 H2
      |               +-> APPROVAL_STALE -> RE-REVIEW
      +-> REJECTED / REVISE / UNKNOWN
```

## 最小可验证示例

文案 v5 已批准，投放工具随后自动替换链接参数、裁切封面并改变受众。若这些字段在批准范围内且可确定性验证，可生成派生证据；否则 hash/payload 变化应使批准过期，禁止复用 v5 批准。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 批准不绑版本 | 审批后仍可编辑 | 比较 final hash |
| 只批素材不批 payload | 收件/受众被更换 | 冻结全包字段 |
| Agent 冒充批准 | 决策主体是服务账号 | 追踪人类主体与 authority |
| 过期批准复用 | 政策/权利已变化 | 查 validity 和复核触发 |

## 验证清单

- [ ] 最终资产和发布 payload 整体 hash 固定。
- [ ] 各审核结果带 policy/source 版本和 unknown。
- [ ] 批准主体、范围、条件、有效期和撤回可核验。
- [ ] 任何非允许变更都会使批准 stale。
- [ ] 职责分离未被 Agent 或共享账号绕过。

## P0–P4 与项目连接

- P0：用批准后改文案、错受众、过期权利和共享账号测试。
- P1：实现审核包、payload hash 与批准状态机。
- P2：接权威审批系统但保持人工决定。
- P3：在 [[P3-项目地图|P3-MKT 营销内容系统]]验证真实职责矩阵。
- P4：平台复用批准证据，租户定义 reviewer 与 authority。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-004：营销内容 Agent 如何连接创意、审核、投放和反馈？|Q-K17-004]] · [[QB-K17-业务架构与行业应用#Q-K17-012：Agent 上线后如何重设计岗位分工、培训和升级路径？|Q-K17-012]]

高频回答用“谁批准哪个 hash、渠道、受众、时间”替代泛化的“有人审核”。

## 参考资料

1. NIST, [SP 800-63-4: Digital Identity Guidelines](https://csrc.nist.gov/pubs/sp/800/63/4/final)，核验日期：2026-09-02，Final（2025-07）。**范围与外推边界**：覆盖数字身份、认证与联邦，不定义营销批准权限、内容效力或组织 RACI。
2. C2PA, [C2PA Specifications 2.4](https://spec.c2pa.org/specifications/)，核验日期：2026-09-02。**范围与外推边界**：内容凭证可帮助绑定资产来源/历史，不替代业务审批身份和 payload 授权。

## 相关导航

上级：[[K17-C04-章节导读|营销与内容]]

前后：[[K17-C04-N06-多模态生成资产Lineage内容凭证与版本]] · [[K17-C04-N08-渠道适配可访问性发布回执监测撤回与更正]]

相关：[[K17-C06-N05-审批主体权限对象版本有效期撤回与职责分离]] · [[Wiki首页]]
