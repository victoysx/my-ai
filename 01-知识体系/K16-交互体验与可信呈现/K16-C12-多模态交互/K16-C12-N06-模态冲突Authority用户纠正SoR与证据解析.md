---
id: K16-C12-N06
title: 模态冲突Authority用户纠正SoR与证据解析
type: knowledge
domain: K16-交互体验与可信呈现
topic: 多模态交互
level: advanced
status: reviewed
aliases: [多模态冲突解析, Modality Conflict Resolution]
tags: [ux/multimodal, governance/authority]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 模态冲突、Authority、用户纠正、SoR 与证据解析

## 一句话结论

当图像、转写、用户陈述和权威系统冲突时，不能靠模型多数票或固定“视觉优先/语音优先”解决；应按字段和用途定义 authority policy，保留冲突与证据，用户纠正形成候选版本，只有具备责任的来源才能更新 SoR。

## 字段级权威解析

```text
claim(field, value, source, locator, observed_at, valid_at)
  -> conflict_set
  -> authority_policy(field, purpose, principal, freshness)
  -> resolved | needs_confirmation | unknown
  -> correction proposal -> owner review -> SoR receipt
```

| 来源 | 常见价值 | 固有边界 |
|---|---|---|
| 图像/视频 | 观察画面中可见状态 | 可能遮挡、过期、合成或缺上下文 |
| transcript/OCR | 提取可搜索候选文本 | 转换误差，不能证明身份/授权 |
| 用户纠正 | 表达用户对当前对象的更正 | 主体可能无权改该业务字段 |
| SoR | 给出特定业务字段的权威状态 | 也有版本、延迟、权限和适用范围 |

Authority 不是“更可信”的抽象分数，而是针对字段、用途、时间和责任主体的组织契约。比如屏幕截图可证明用户看到了某版本页面，却不能覆盖订单 SoR 的终态；SoR 也不能证明摄像头中现实世界对象当前未变化。

## 纠正与传播

纠正至少绑定 `target_object/version/field/old_value/new_value/evidence/principal/reason`。UI 显示 `proposed/accepted/rejected/partial/unknown`；写入 SoR 后以 receipt 更新权威状态，不能先乐观改成“已纠正”。依赖旧值的摘要、索引、payload 和批准需失效或重算，历史仍可审计。

若冲突不能解析，保留各候选、时间和适用范围；高风险动作停止，低风险输出以条件句说明。禁止生成隐藏思维过程来“证明”取舍，可展示字段级来源、规则与未知。

## 最小验证

用“截图价格、OCR 价格、用户口述价格、订单 SoR 价格”四方冲突夹具，分别测试查询、报价草案和真实下单用途。断言 authority policy 随字段/用途选择，用户纠正先成为 proposal；SoR 写入失败呈 `unknown`，旧批准失效且界面不宣称已更新。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 固定模态优先级 | 换任务后结论仍不变 | 查字段/用途 authority policy |
| 用户纠正直接覆盖 SoR | 无 owner 或 receipt | 查 principal、权限和写入版本 |
| 冲突被摘要吞掉 | 只剩一个流畅答案 | 检查 conflict_set 与源 locator |
| SoR 被当绝对真理 | 过期版本覆盖实时观察 | 比较 valid_at、freshness 和范围 |

## 验证清单

- [ ] Authority 按字段、用途、主体、版本和时间定义。
- [ ] 冲突源与候选不被模型摘要覆盖。
- [ ] 用户纠正是版本化 proposal，不自动成为 SoR。
- [ ] SoR 写入以 receipt 确认，失败保留 unknown。
- [ ] 依赖旧值的批准和派生对象可失效、重算和审计。

## P0–P4 与项目连接

- P0：列出关键字段及 authority/SoR owner。
- P1：建立冲突集、纠正 proposal 与版本夹具。
- P2：在只读/草案场景验证人工解析与回执。
- P3：监测未解析冲突、旧批准复用和 SoR 漂移。
- P4：平台提供冲突 schema，不统一替代各业务权威契约。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-009：用户纠正结果后，界面、任务状态和权威数据怎样同步？|Q-K16-009]] · [[QB-K16-交互体验与可信呈现#Q-K16-006：引用怎样证明“这句话由这段证据支持”？|Q-K16-006]]

回答要解释字段级 authority、SoR 的时效边界、纠正 proposal、receipt 和依赖失效，不能说“多模态投票”。

## 参考资料

1. NIST, [Artificial Intelligence Risk Management Framework 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)，核验日期：2026-09-02，NIST AI 100-1（2023-01），正在修订。**范围与外推边界**：支持治理、映射、测量与管理风险，不指定企业 SoR、字段权威优先级或具体审批责任。
2. W3C, [WebRTC 1.0](https://www.w3.org/TR/webrtc/)，核验日期：2026-09-02，Recommendation（2025-03-13）。**范围与外推边界**：定义媒体通信接口，不验证媒体内容、用户陈述或业务数据库谁是权威。
3. NIST, [Privacy Framework](https://www.nist.gov/privacy-framework)，核验日期：2026-09-02，PF 1.0 为已发布版本，PF 1.1 为 Initial Public Draft。**范围与外推边界**：可用于识别纠正和数据处理风险，不作法域权利或 SoR 更新流程结论。

## 相关导航

上级：[[K16-C12-章节导读|多模态交互]]

前后：[[K16-C12-N05-ASR-OCR视觉不确定性关键实体确认Unknown-Ambiguous与Authority边界]] · [[K16-C12-N07-候选意图Canonical-Payload预览审批与媒体注入隔离]]

相关：[[K16-C09-章节导读|人工审批和纠错]] · [[K14-领域地图]] · [[Wiki首页]]
