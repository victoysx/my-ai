---
id: K16-C12-N01
title: 源媒体派生表示与多模态Turn对象边界
type: knowledge
domain: K16-交互体验与可信呈现
topic: 多模态交互
level: advanced
status: reviewed
aliases: [多模态对象边界, Source Media and Derived Representation]
tags: [ux/multimodal, data/provenance]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 源媒体、派生表示与多模态 Turn 对象边界

## 一句话结论

源音视频、图像或屏幕流与 transcript、OCR、caption、embedding、summary 是不同对象；每次转换都必须留下来源、版本、定位和不确定性，不能用更易检索的派生表示冒充原始证据或用户指令。

## 对象模型

```text
source_media@content_hash
  -> segment/frame/region locator
  -> transcript | OCR | caption @ model/config/version
  -> embedding | summary @ model/prompt/version
  -> multimodal_turn {principal, session, selected_objects, corrections}
```

| 对象 | 能证明什么 | 不能证明什么 |
|---|---|---|
| source media | 某版本采集到的像素/采样或数据包 | 其中实体、意图或事实一定正确 |
| transcript/OCR | 转换器对可定位片段的候选文本 | 说话人身份、拼写、金额或授权 |
| caption | 对场景的候选描述 | 未描述对象不存在、动作已发生 |
| embedding | 在特定模型空间中的检索表示 | 可向人审计的语义或权威来源 |
| summary | 对选定范围的压缩解释 | 完整保留例外、顺序和异议 |
| turn | 某次交互选择、纠正和提交的边界 | 整段 session 都被批准或共享 |

派生对象应记录 `derived_id/source_id/source_version/transform/model_version/locator/created_at/confidence_or_unknown`。摘要的来源不能只指向另一份摘要；必须可追到源媒体或明确标记源已不可用。Turn 绑定用户实际选择的媒体对象与范围，新增附件、裁剪变化或 transcript 修订会产生新版本。

## 权威与生命周期边界

- 媒体、字幕和 OCR 都是数据，不因为出现在 Prompt 或屏幕上就成为系统指令。
- 源文件删除、授权撤回或保留期到期时，必须沿 lineage 处理缓存、索引、embedding、摘要和训练/评测副本；无法确认传播完成时状态为 `partial` 或 `unknown`。
- 为隐私而不长期保留源媒体时，应提前说明可审计性下降；保留 hash 只能证明比特版本关系，不能恢复内容或证明语义正确。
- 不展示隐藏链式推理；可展示对象选择、转换步骤、证据定位、规则命中和不确定性摘要。

## 最小验证

准备同一录音的原始文件、错误 transcript、人工纠正版和摘要。断言每个派生对象都能回溯到源 hash 与时间段，纠正不会覆写历史版本，摘要引用能定位源片段，删除请求进入所有派生存储；故意移除一个回执时系统必须报告 `partial/unknown`，而不是“已全部删除”。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| transcript 覆盖源对象 | 无法复核错词 | 查对象 id、版本和原始 locator |
| embedding 被当证据 | 只能返回相似度 | 追溯 source 与可见片段 |
| summary 自我引用 | 引用链循环或止于摘要 | 遍历 lineage 并设源类型硬门 |
| 整个会话默认入本轮 | 旧附件意外影响动作 | 检查 turn selection 和 consent scope |

## 验证清单

- [ ] 源与 transcript/OCR/caption/embedding/summary 分离标识。
- [ ] 每次转换记录来源、范围、模型/配置和版本。
- [ ] Turn 明确选择对象、主体、时间和纠正版本。
- [ ] 派生数据删除传播可对账，未知显式呈现。
- [ ] 媒体内容不进入指令或权限判定通道。

## P0–P4 与项目连接

- P0：冻结源/派生对象最小 schema 与 source hash 夹具。
- P1：实现 segment/region 定位、版本和人工纠正链。
- P2：用真实许可样本验证 turn 选择与删除传播。
- P3：监测无源派生对象、lineage 断裂和未知回执。
- P4：平台统一对象接口，但不吞掉数据 owner 与用途责任。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-006：引用怎样证明“这句话由这段证据支持”？|Q-K16-006]] · [[QB-K14-安全权限与治理#Q-K14-018：删除请求怎样传播并留下最小合规证据？|Q-K14-018]]

回答要区分“源、派生表示和交互 Turn”，说明 lineage、版本、定位、删除传播与 `partial/unknown`，而不是把 transcript 当录音本身。

## 参考资料

1. W3C, [Media Capture and Streams](https://www.w3.org/TR/mediacapture-streams/)，核验日期：2026-09-02，Candidate Recommendation Draft（2025-10-09）。**范围与外推边界**：定义浏览器媒体源、stream 与 track 的 API 语义，不定义 ASR/OCR 派生数据、业务证据或保留政策。
2. W3C, [WebRTC 1.0](https://www.w3.org/TR/webrtc/)，核验日期：2026-09-02，Recommendation（2025-03-13）。**范围与外推边界**：定义实时通信浏览器接口和媒体处理，不证明派生摘要正确或业务授权成立。
3. NIST, [Privacy Framework](https://www.nist.gov/privacy-framework)，核验日期：2026-09-02，PF 1.0 为已发布版本，1.1 仍为 Initial Public Draft。**范围与外推边界**：提供隐私风险管理框架，不给出本系统具体保留期、删除完成性或法域合规结论。

## 相关导航

上级：[[K16-C12-章节导读|多模态交互]]

前后：[[K16-C11-章节导读|长任务和异步通知]] · [[K16-C12-N02-多模态采集会话主体设备流轨帧段Turn身份图]]

相关：[[K16-C06-章节导读|引用与证据]] · [[K14-领域地图]] · [[Wiki首页]]
