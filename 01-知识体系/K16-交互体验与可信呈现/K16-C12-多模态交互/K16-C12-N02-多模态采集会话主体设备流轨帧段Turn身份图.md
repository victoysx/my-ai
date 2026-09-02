---
id: K16-C12-N02
title: 多模态采集会话主体设备流轨帧段Turn身份图
type: knowledge
domain: K16-交互体验与可信呈现
topic: 多模态交互
level: advanced
status: reviewed
aliases: [多模态身份图, Capture Identity Graph]
tags: [ux/multimodal, architecture/identity]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# Capture、Session、Principal、Device、Stream、Track、Frame、Segment、Turn 身份图

## 一句话结论

多模态交互不是“一个文件加一段话”，而是主体、采集会话、设备、媒体流、轨道、帧/片段与交互轮次组成的版本化身份图；不先固定这些关联，就无法判断谁采集了什么、哪一段被解释、授权覆盖到哪里。

## 身份与关联合同

```text
principal --starts--> capture_session --uses--> device
capture_session --produces--> media_stream --contains--> media_track
media_track --locates--> frame | segment
interaction_turn --selects--> frame | segment | derived_object
interaction_turn --belongs_to--> conversation_session
```

建议至少记录：

- `principal_id`：经认证的请求主体；不能由声音、脸或屏幕文本自行推断。
- `capture_session_id`：一次可审计的采集生命周期，含 origin、开始/停止、可见指示和同意版本。
- `device_id`：浏览器/系统提供的受限设备标识及类别；不得跨用途静默画像。
- `stream_id/track_id`：媒体容器与独立音视频轨道，保留 enabled/muted/ended 等实际状态。
- `frame_id/segment_id`：可定位的帧或时间段，绑定 track 与时间基准。
- `turn_id`：用户本轮实际提交的对象集合、纠正与候选意图；不是 capture 或 conversation 的同义词。

同一设备可产生多个 capture session；同一 stream 可有多条 track；同一 frame 可被多个派生对象引用；同一 turn 也可选多个来源。所有边均记录版本、时间与来源，防止“最近的摄像头画面”“当前用户”这种隐式关联。

## 状态与权限边界

- `permission=granted` 只说明浏览器/设备层某次访问被允许，不证明当前主体、业务范围、接收方、用途或写操作已授权。
- UI 的录制图标必须投影浏览器、设备和后端采集三侧真实状态；任一侧未知时呈现 `partial/unknown`，不能只按本地按钮切换。
- 设备 label、声纹、面部或环境特征可能成为识别/隐私风险；身份认证仍由 K14 的主体与凭证链负责。
- 关联断裂时不靠时间相近“猜回来”；高风险实体或动作必须澄清、重新选择或交给人工。

## 最小验证

构造两名主体、两个浏览器 tab、一个共享摄像头、音视频双轨和交错 turn。模拟换设备、track ended、tab 刷新与后端断联，断言旧 track 不被新 turn 静默复用，UI 不显示虚假录制/停止，跨主体对象无法访问，无法确认的关联保留 `unknown`。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| conversation id 当 capture id | 断线重连后媒体串段 | 对照 capture 生命周期与 stream id |
| 以人脸/声纹替代 principal | 误认导致跨账户动作 | 查认证链与推断特征用途 |
| device label 当稳定身份 | 浏览器清理后映射漂移 | 检查 origin、权限与重绑定流程 |
| UI 自行宣称 stopped | 后端仍收帧 | 对账 track ended、采集端和服务端 receipt |

## 验证清单

- [ ] 九类对象有独立 id、版本和生命周期。
- [ ] Turn 显式选择 frame/segment/派生对象。
- [ ] 主体来自认证，不从媒体内容推定。
- [ ] UI 采集状态投影浏览器、设备与后端权威状态。
- [ ] 关联断裂、重连和跨主体路径有停止条件。

## P0–P4 与项目连接

- P0：画出身份图并冻结唯一性、基数和生命周期约束。
- P1：实现多 tab、重连、换设备和 track ended 夹具。
- P2：验证租户/主体隔离和采集状态三方对账。
- P3：监测孤儿 stream、跨 turn 串段和状态漂移。
- P4：平台提供 identity graph 契约，不代替业务授权 owner。

## 面试连接

关联：[[QB-K14-安全权限与治理#Q-K14-005：身份与授权怎样贯穿 Agent 的多步委托？|Q-K14-005]] · [[QB-K16-交互体验与可信呈现#Q-K16-001：对话、任务和业务状态在界面上如何分层？|Q-K16-001]]

回答要画出对象图，并指出 permission、principal、turn、stream 与业务授权是不同状态机。

## 参考资料

1. W3C, [Media Capture and Streams](https://www.w3.org/TR/mediacapture-streams/)，核验日期：2026-09-02，Candidate Recommendation Draft（2025-10-09）。**范围与外推边界**：给出 MediaStream、MediaStreamTrack、设备与约束等 Web API 语义，不定义企业主体、租户或业务 Turn。
2. W3C, [WebRTC 1.0](https://www.w3.org/TR/webrtc/)，核验日期：2026-09-02，Recommendation（2025-03-13）。**范围与外推边界**：覆盖 PeerConnection、track 与实时传输接口，不证明远端主体身份或业务对象关联正确。
3. RFC Editor, [RFC 8825: Overview—Real-Time Protocols for Browser-Based Applications](https://www.rfc-editor.org/rfc/rfc8825.html)，核验日期：2026-09-02，Standards Track（2021-01）。**范围与外推边界**：解释 WebRTC 协议套件和浏览器 API/协议边界，不提供本知识库对象 id 或授权设计。

## 相关导航

上级：[[K16-C12-章节导读|多模态交互]]

前后：[[K16-C12-N01-源媒体派生表示与多模态Turn对象边界]] · [[K16-C12-N03-麦克风相机屏幕权限同意指示撤回停止与派生数据]]

相关：[[K16-C01-章节导读|对话和任务模型]] · [[K14-领域地图]] · [[Wiki首页]]
