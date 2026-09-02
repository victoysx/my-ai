---
id: K16-C12-N04
title: 时间区域BBox-Track-Locator-Provenance与跨模态对齐
type: knowledge
domain: K16-交互体验与可信呈现
topic: 多模态交互
level: advanced
status: reviewed
aliases: [跨模态对齐合同, Multimodal Alignment and Locator]
tags: [ux/multimodal, data/alignment]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 时间、区域、BBox、Track、Locator、Provenance 与跨模态对齐

## 一句话结论

跨模态“对上了”必须能回答哪个源版本、哪条轨、哪个时间基准、哪个区域以及经过哪些转换；只有语义相似或时间接近的匹配是候选关系，不足以证明同一对象、同一事件或因果顺序。

## 定位与对齐合同

```text
locator = {
  source_id, source_version, track_id,
  clock_domain, start_ts, end_ts,
  frame_id, region{x,y,w,h,coordinate_space},
  transform_chain, alignment_method, uncertainty
}
```

- 音频用 segment 与说话人候选，视频用 frame/track/bbox，屏幕与文档用 viewport/page/region；都必须声明坐标系和源尺寸。
- 时间戳必须注明采集端、媒体容器、服务端或业务事件等 `clock_domain`，并记录同步/漂移校正；禁止把不同钟的数值直接排序。
- crop、resize、旋转、抽帧、重采样和 OCR 版面变换都会改变定位，应保存 transform chain 或映射到稳定 canonical coordinate。
- 对齐关系区分 `exact/derived/probabilistic/user_confirmed/unknown`，并允许一对多、多对一和缺失，不强行“一句对应一帧”。

对用户呈现时应能从回答或候选实体跳到对应音频段、画面区域或屏幕位置；源已删除时明确说明只能看到派生证据。Locator 可定位不等于内容真实，provenance 完整也不等于转换正确。

## 冲突与迟到数据

流式 transcript、后到的视频关键帧和人工纠正会产生对齐修订。修订创建新版本，已批准 payload 若依赖被修订实体则失效或进入复核。迟到数据不能静默重写审计历史；展示 `superseded_by` 及影响范围。

## 最小验证

准备有画外音、字幕延迟、镜像/裁剪和时钟漂移的短视频。断言 transcript 词元、帧、bbox 和源版本可相互跳转；校正时钟后关系更新但历史保留；无法唯一定位的实体显示多个候选或 `ambiguous`，而不是返回伪精确区域。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 不同 clock 直接比较 | 字幕持续提前/滞后 | 查 clock_domain、offset 和 drift |
| resize 后复用旧 bbox | 高亮偏离对象 | 复算 transform chain/坐标系 |
| 相似度最高即同一实体 | 同类物体被合并 | 看 track 连续性、上下文与人工确认 |
| 修订覆写旧对齐 | 无法复现批准依据 | 查版本、superseded_by 与 payload 依赖 |

## 验证清单

- [ ] 时间戳声明 clock domain 与同步误差。
- [ ] Region/bbox 声明坐标系、源版本和变换链。
- [ ] 对齐关系有方法、置信/未知和基数。
- [ ] 用户可从结论定位回源媒体片段。
- [ ] 修订不覆写历史，并能作废受影响批准。

## P0–P4 与项目连接

- P0：冻结 locator schema 与跨钟/裁剪夹具。
- P1：实现源定位、transform chain 与版本化对齐。
- P2：由任务 owner 复核关键实体的对齐样本。
- P3：监测孤儿 locator、时钟漂移和修订影响。
- P4：平台提供对齐协议，不宣称业务语义或因果成立。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-006：引用怎样证明“这句话由这段证据支持”？|Q-K16-006]] · [[QB-K16-交互体验与可信呈现#Q-K16-009：用户纠正结果后，界面、任务状态和权威数据怎样同步？|Q-K16-009]]

回答要给出 locator 字段、时钟域、坐标变换、对齐关系类型与修订版本，而不是只说“做时间同步”。

## 参考资料

1. W3C, [Media Capture and Streams](https://www.w3.org/TR/mediacapture-streams/)，核验日期：2026-09-02，Candidate Recommendation Draft（2025-10-09）。**范围与外推边界**：定义 stream/track 与媒体约束，不提供 Agent 的 bbox、语义对齐或业务事件时钟合同。
2. W3C, [WebRTC 1.0](https://www.w3.org/TR/webrtc/)，核验日期：2026-09-02，Recommendation（2025-03-13）。**范围与外推边界**：覆盖实时媒体传输和统计接口，不证明跨模态实体相同或事件有因果关系。
3. RFC Editor, [RFC 8825](https://www.rfc-editor.org/rfc/rfc8825.html)，核验日期：2026-09-02，Standards Track（2021-01）。**范围与外推边界**：给出实时通信协议整体语境，不规定本页 provenance、坐标或修订 schema。

## 相关导航

上级：[[K16-C12-章节导读|多模态交互]]

前后：[[K16-C12-N03-麦克风相机屏幕权限同意指示撤回停止与派生数据]] · [[K16-C12-N05-ASR-OCR视觉不确定性关键实体确认Unknown-Ambiguous与Authority边界]]

相关：[[K16-C06-章节导读|引用与证据]] · [[K16-C07-章节导读|不确定性和置信表达]] · [[Wiki首页]]
