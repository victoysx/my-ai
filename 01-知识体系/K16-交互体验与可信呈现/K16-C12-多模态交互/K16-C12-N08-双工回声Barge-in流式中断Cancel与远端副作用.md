---
id: K16-C12-N08
title: 双工回声Barge-in流式中断Cancel与远端副作用
type: knowledge
domain: K16-交互体验与可信呈现
topic: 多模态交互
level: advanced
status: reviewed
aliases: [实时语音中断控制, Full Duplex and Barge-in]
tags: [ux/multimodal, runtime/cancellation]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 双工、回声、Barge-in、流式中断、Cancel 与远端副作用

## 一句话结论

实时多模态交互要把采集、识别、生成、播放、工具动作和远端副作用作为独立可取消阶段；barge-in 或“停止”应立刻停止可控的未来工作，但不能被呈现为已撤销先前发送、写入或现实世界后果。

## 双工状态机

```text
capture -> ASR partial/final -> plan -> response stream -> playback
                            \-> controlled action -> remote receipt

barge-in may stop: playback, generation, future capture routing
cancel action may yield: cancelled | too_late | partial | unknown
```

- 回声消除、降噪和语音活动检测属于信号处理候选，可能截断轻声、混淆扬声器回放或影响不同设备/语言，不能把处理后无声当“用户未说话”。
- Barge-in 要定义触发主体、触发信号、去抖、被中断对象和 control epoch；旧流的迟到 token、音频帧或工具结果必须被 fencing，不能污染新 turn。
- ASR partial 只可驱动字幕/候选，不可触发不可逆动作；final 也仍需关键实体与授权门禁。
- UI 的 speaking/listening/stopping/cancelled 投影浏览器、设备和后端状态；本地停止播放不等于服务端生成或远端动作已停。

## 副作用与恢复语义

对工具动作记录 `action_id/attempt_id/control_epoch/cancel_requested_at/execution_state/remote_receipt`。若提交前取消，可阻断；提交后可能 `too_late`，需对账、补偿或人工补救。补偿是新业务动作，不保证回到原状态。无法确认远端状态时显示 `unknown` 并冻结依赖动作。

## 最小验证

注入回声、双人重叠、网络抖动、ASR partial 修订、播放中 barge-in、工具提交前/后 cancel 和迟到事件。断言旧 epoch 输出不可见、播放/采集状态与真实组件一致、partial transcript 不执行动作、远端未知进入对账队列，且 UI 不显示“全部撤销”。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 停播放等于停后端 | 用户听不到但工具仍执行 | 分别查 playback/generation/action 状态 |
| partial transcript 触发动作 | 词元修订后对象已写错 | 查 ASR final/approval 门禁 |
| 旧流迟到污染新轮次 | 中断后继续播旧回答 | 检查 turn id/control epoch/fencing |
| cancel=success 无远端 receipt | 账务/消息仍发生 | 查 accepted 时点与对账/补救 |

## 验证清单

- [ ] capture/ASR/generation/playback/action 状态分离。
- [ ] Barge-in 绑定 turn 与 control epoch。
- [ ] partial transcript 不触发写操作。
- [ ] Cancel 返回 cancelled/too_late/partial/unknown。
- [ ] 停止请求不被描述为远端副作用已逆转。

## P0–P4 与项目连接

- P0：定义双工状态机和 cancel 语义。
- P1：建立回声、重叠语音、迟到流与 fencing 夹具。
- P2：用只读/可逆动作验证人工恢复和对账。
- P3：监测旧 epoch 泄漏、取消延迟与 unknown 积压。
- P4：平台统一控制协议，不承诺所有外部系统可撤销。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-004：取消、暂停和恢复怎样与不可逆副作用对齐？|Q-K16-004]] · [[QB-K16-交互体验与可信呈现#Q-K16-002：流式输出如何既缩短等待感又避免“半句话已执行”？|Q-K16-002]]

回答要拆分五类状态、说明 control epoch/fencing、取消时点、远端 receipt 和 `too_late/unknown`，不能只谈低延迟。

## 参考资料

1. W3C, [WebRTC 1.0](https://www.w3.org/TR/webrtc/)，核验日期：2026-09-02，Recommendation（2025-03-13）。**范围与外推边界**：定义浏览器实时通信和媒体处理接口，不定义 Agent 工具动作、barge-in 产品语义或业务补偿。
2. W3C, [Media Capture and Streams](https://www.w3.org/TR/mediacapture-streams/)，核验日期：2026-09-02，Candidate Recommendation Draft（2025-10-09）。**范围与外推边界**：覆盖 track、约束及媒体采集状态，不保证服务端生成或第三方动作随 track 停止。
3. RFC Editor, [RFC 8825](https://www.rfc-editor.org/rfc/rfc8825.html)，核验日期：2026-09-02，Standards Track（2021-01）。**范围与外推边界**：解释低时延浏览器实时通信协议套件，不规定应用层取消、幂等、补偿和终态。

## 相关导航

上级：[[K16-C12-章节导读|多模态交互]]

前后：[[K16-C12-N07-候选意图Canonical-Payload预览审批与媒体注入隔离]] · [[K16-C12-N09-字幕转写音频描述替代模态与可访问源定位]]

相关：[[K16-C02-章节导读|流式输出]] · [[K16-C04-章节导读|中断、取消和恢复]] · [[Wiki首页]]
