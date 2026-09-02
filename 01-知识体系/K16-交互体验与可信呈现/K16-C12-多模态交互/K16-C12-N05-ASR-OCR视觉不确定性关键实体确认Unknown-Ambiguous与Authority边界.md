---
id: K16-C12-N05
title: ASR-OCR视觉不确定性关键实体确认Unknown-Ambiguous与Authority边界
type: knowledge
domain: K16-交互体验与可信呈现
topic: 多模态交互
level: advanced
status: reviewed
aliases: [多模态识别不确定性, Multimodal Recognition Uncertainty]
tags: [ux/multimodal, evaluation/uncertainty]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# ASR、OCR、视觉不确定性、关键实体确认、Unknown/Ambiguous 与 Authority 边界

## 一句话结论

ASR/OCR/视觉置信度只描述特定模型在特定候选上的信号，既不是身份、事实或授权的权威证明，也不能用一个全局阈值决定高风险动作；关键实体必须按风险、证据和可恢复性确认，无法确定时保留 `unknown/ambiguous`。

## 不确定性对象

每个候选至少记录：`value/candidate_set/modality/source_locator/model_version/confidence_or_margin/quality_flags/correction_status`。区分：

- `unknown`：没有足够证据给出值；
- `ambiguous`：存在两个以上仍合理候选；
- `conflict`：不同模态或权威源明确不一致；
- `not_applicable`：该字段对当前任务不适用；
- `confirmed`：由具备责任的主体针对具体对象版本确认，不等于全球真实。

confidence 需要按语言、噪声、字体、设备、光照、群体和任务切片校准；未经现场数据校准的阈值标 `calibration_required`。模型分数可支持排序或提示，但不能证明说话人身份、账户归属、商品价格、医学/法律事实或执行权限。

## 关键实体门禁

金额、收件人、账户、地址、药名、法律主体、设备目标等会改变动作对象或后果的字段属于关键实体。低置信、冲突或无权威源时只能：展示候选与源定位、请求澄清、查 SoR、进入人工复核或停止。不得因为回答流畅或多个模型同意就自动购买、写入、发送、删除或发布。

确认界面展示最终规范值、来源片段、单位/范围和拟执行效果；用户点击只表达对所见 payload 的确认，实际授权仍由身份、策略和审批链判断。

## 最小验证

构造同音人名、模糊金额、遮挡商品标签、手写 OCR、多人重叠语音和无答案样本。检查候选集、源定位和 `unknown/ambiguous/conflict` 是否保留；把分数分桶检查校准但不预设固定阈值；断言所有低置信关键实体都不能触发写操作或购买。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| confidence 当正确概率 | 某切片高分仍常错 | 看校准集、版本与切片可靠性 |
| 强制填满字段 | 未知被编成精确值 | 检查 schema 是否允许 unknown |
| 多模型投票冒充 authority | 共同误读同一输入 | 回到独立源与 SoR |
| 用户点确认即授权 | 低权限主体执行高风险动作 | 查 principal/policy/payload hash |

## 验证清单

- [ ] 候选值保留源、模型版本和质量信号。
- [ ] unknown、ambiguous、conflict、N/A 分离。
- [ ] 关键实体有风险分层、确认与停止路径。
- [ ] 低置信不能触发购买或任何写操作。
- [ ] 阈值无真实校准证据时写 `calibration_required`。

## P0–P4 与项目连接

- P0：定义关键实体与 unknown/ambiguous 语义。
- P1：建立噪声、遮挡、同音和无答案夹具。
- P2：按任务切片校准候选表达与人工确认。
- P3：监测高分错误、纠正率和严重动作阻断。
- P4：平台提供不确定性 schema，不替业务 owner 设风险阈值。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-007：不确定性和解释怎样支持行动而不伪造“思维过程”？|Q-K16-007]] · [[QB-K16-交互体验与可信呈现#Q-K16-005：主动澄清应在什么时候发生，问到什么程度？|Q-K16-005]]

回答必须说出 confidence 与 authority 的差别、unknown/ambiguous schema、关键实体门禁和现场校准，而不是只报一个阈值。

## 参考资料

1. NIST, [Artificial Intelligence Risk Management Framework 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)，核验日期：2026-09-02，NIST AI 100-1（2023-01），页面说明正在修订。**范围与外推边界**：提供测量、管理和沟通 AI 风险的通用框架，不给出 ASR/OCR 准确率、置信阈值或业务动作许可。
2. W3C, [WCAG 2.2](https://www.w3.org/TR/WCAG22/)，核验日期：2026-09-02，Recommendation（2024-12-12 修订发布）。**范围与外推边界**：要求可感知、可操作、可理解与兼容的信息和控件，不验证自动字幕、OCR 或视觉模型事实正确。
3. W3C, [Media Capture and Streams](https://www.w3.org/TR/mediacapture-streams/)，核验日期：2026-09-02，Candidate Recommendation Draft（2025-10-09）。**范围与外推边界**：规定采集接口与媒体质量约束，不定义下游识别分数的统计含义。

## 相关导航

上级：[[K16-C12-章节导读|多模态交互]]

前后：[[K16-C12-N04-时间区域BBox-Track-Locator-Provenance与跨模态对齐]] · [[K16-C12-N06-模态冲突Authority用户纠正SoR与证据解析]]

相关：[[K16-C05-章节导读|澄清和歧义处理]] · [[K16-C07-章节导读|不确定性和置信表达]] · [[Wiki首页]]
