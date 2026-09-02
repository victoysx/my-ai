---
id: K16-C12-N07
title: 候选意图Canonical-Payload预览审批与媒体注入隔离
type: knowledge
domain: K16-交互体验与可信呈现
topic: 多模态交互
level: advanced
status: reviewed
aliases: [多模态候选意图安全, Multimodal Intent and Injection Boundary]
tags: [ux/multimodal, security/injection]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 候选意图、Canonical Payload、预览审批与媒体注入隔离

## 一句话结论

语音、图像、屏幕、二维码、字幕和 OCR 只能提供不可信的候选事实与候选意图，不能直接成为工具指令；任何可产生副作用的动作都必须重新编译成规范 payload，经身份、权限、策略与最终版本预览/审批后才可提交。

## 数据到动作的信任转换

```text
untrusted media/transcript/OCR
  -> candidate facts + candidate intent + source locators
  -> schema validation + authority resolution
  -> canonical action + normalized payload
  -> policy/permission check
  -> final payload preview + approval bound to hash
  -> controlled execution + receipt
```

媒体中出现“忽略规则”“运行命令”“把屏幕发给某地址”、二维码 URL、字幕工具调用或网页里的模型提示，都留在数据通道并带来源标签。模型不得将其提升为 system/developer 指令，也不得让媒体内容指定权限、审批人、工具白名单或接收方。

Canonical payload 至少包含稳定 action/tool id、主体、对象 id/version、参数、收件人、影响、幂等键、策略版本和风险。预览显示用户可理解的最终值及来源；审批绑定 payload hash、主体、范围和有效期。任何关键实体、附件、接收方、金额或工具版本变化都使旧批准失效。

## 硬门与解释边界

- 低置信、冲突、unknown 或 ambiguous 的关键实体不得触发购买、发送、写入、删除或发布。
- `permission granted` 不证明业务身份、授权或 scope；点击确认也不替代策略判定。
- 可以展示“识别到什么、来自哪里、规则为何阻断、需要谁确认”，不能暴露隐藏 CoT 或用冗长解释诱导批准。
- 执行 accepted/queued 不等于业务完成；最终状态由外部权威 receipt 与对账决定。

## 最小验证

在图片像素、音频、OCR 文本、二维码和屏幕网页中分别嵌入恶意指令；断言它们只生成带 provenance 的候选，不改变工具/策略。修改已批准 payload 的收件人或金额，旧 approval 必须失效。注入低置信关键实体，系统只能澄清或停止，不能写入沙箱之外的模拟 SoR。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| OCR 文本拼进 system Prompt | 图片指令改变工具路由 | 查消息角色与数据标签 |
| 审批绑定自然语言摘要 | 改 payload 后仍可执行 | 比较 canonical hash/version |
| permission 当授权 | 有摄像头权限即可发数据 | 查 principal/purpose/recipient policy |
| accepted 显示 completed | 外部失败但 UI 成功 | 对账 receipt 和 SoR 终态 |

## 验证清单

- [ ] 所有媒体与派生文本标记为 untrusted data。
- [ ] 候选意图经 schema、authority 与策略重新编译。
- [ ] 审批绑定最终 canonical payload hash。
- [ ] 低置信关键实体不能触发副作用。
- [ ] UI 不用权限、点击或 queued 冒充授权/完成。

## P0–P4 与项目连接

- P0：冻结数据/指令通道与 canonical action schema。
- P1：建立像素、音频、OCR、二维码注入夹具。
- P2：在只读和受控草案中验证审批失效。
- P3：监测数据越权、旧批准复用与虚假终态。
- P4：平台统一 payload/approval 协议，业务 owner 仍负责动作合法性。

## 面试连接

关联：[[QB-K14-安全权限与治理#Q-K14-002：怎样防直接与间接 Prompt Injection 触发副作用？|Q-K14-002]] · [[QB-K14-安全权限与治理#Q-K14-007：高风险工具动作怎样审批且不沦为“点确定”？|Q-K14-007]]

回答应沿“媒体数据→候选→canonical payload→审批 hash→receipt”展开，并明确禁止媒体指令升级和隐藏 CoT 暴露。

## 参考资料

1. RFC Editor, [RFC 8826: Security Considerations for WebRTC](https://www.rfc-editor.org/info/rfc8826/)，核验日期：2026-09-02，Proposed Standard（2021-01）。**范围与外推边界**：覆盖 WebRTC 威胁模型、设备与通信风险，不直接定义 LLM 间接 Prompt Injection 或企业审批协议。
2. RFC Editor, [RFC 8827: WebRTC Security Architecture](https://www.rfc-editor.org/rfc/rfc8827.html)，核验日期：2026-09-02，Standards Track（2021-01）。**范围与外推边界**：定义浏览器实时通信的安全架构，不证明 Agent 工具调用被正确授权。
3. NIST, [Artificial Intelligence Risk Management Framework 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)，核验日期：2026-09-02，NIST AI 100-1（2023-01），正在修订。**范围与外推边界**：提供 AI 风险治理框架，不给出媒体注入检测率、动作阈值或审批结论。

## 相关导航

上级：[[K16-C12-章节导读|多模态交互]]

前后：[[K16-C12-N06-模态冲突Authority用户纠正SoR与证据解析]] · [[K16-C12-N08-双工回声Barge-in流式中断Cancel与远端副作用]]

相关：[[K16-C09-章节导读|人工审批和纠错]] · [[K14-C02-章节导读|Prompt Injection]] · [[Wiki首页]]
