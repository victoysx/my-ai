---
id: K08-C06-N09
title: 用户 Inspect、Edit、Reject、Export、Delete 与删除传播证明
type: knowledge
domain: K08-记忆与状态
topic: 用户画像
level: advanced
status: reviewed
aliases:
  - Profile User Controls
  - 画像删除传播证明
tags:
  - agent/memory
  - memory/profile
  - agent/privacy
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 用户 Inspect、Edit、Reject、Export、Delete 与删除传播证明

## 一句话结论

“用户可控”必须落成可验证的 inspect/edit/reject/export/delete 接口和派生谱系：界面不再显示只是逻辑不可见，不能冒充缓存、索引、派生特征、训练候选与备份均已物理清除。

## 用户可见的最小画像视图

每个属性至少展示：

- predicate/value 与自然语言解释；
- support type、可理解的来源和是否为模型推断；
- global/workspace/project/task/channel scope；
- purpose、当前使用方和最近消费时间；
- valid/expiry/stale/unknown 状态；
- active version、supersession/correction 状态；
- inspect、edit、reject inference、export、withdraw purpose、delete 入口。

内部安全策略、其他主体数据和秘密不得因 export 泄露；export receipt 应说明覆盖范围、生成时间、遗漏/受限类别和格式版本。

## 操作语义必须分开

| action | 直接效果 | 后续流程 |
|---|---|---|
| inspect | 读取当前可见画像与来源 | 记录访问但不改变事实 |
| edit/correct | 创建新候选/版本 | Owner 校验、旧版本 supersede |
| reject inference | 撤下特定推断并记录否认 | 阻止同 lineage 自动重建 |
| export | 生成范围明确的可携带副本 | 返回 receipt/partial/unknown |
| withdraw | 阻止绑定 purpose 的未来处理 | 不自动等于删除 |
| delete | 阻断消费并启动全谱系删除 | 跟踪在线、派生、备份状态 |

## 删除传播状态机

```text
requested
 -> identity_and_scope_verified
 -> logical_deny_active
 -> primary_store_deleted
 -> cache_and_index_invalidated
 -> derived_features_and_training_candidates_removed_or_blocked
 -> backups: expired | restore_suppression_registered | exception_recorded
 -> complete | partial | unknown
```

删除请求应携带 `subject_ref`、属性/范围、purpose、root object ids、lineage snapshot、request/decision time、policy version。所有消费者都返回 machine-readable receipt；超时或缺少下游确认时必须是 partial/unknown，不能自动报 complete。

## 删除后防复活

- tombstone/deny marker 只保存最小不可逆标识或安全哈希，避免本身重建已删内容。
- 索引、特征和训练候选消费 root/derived lineage，拒绝已撤回版本。
- 备份恢复流程先重放删除日志，再开放业务读取。
- 同源事件再次出现时，不得把用户已 reject 的模型推断自动提升；需要新证据与新授权。

## 最小可验证场景

用户拒绝“偏好高风险投资”的模型推断并要求删除。primary store 已删除但 feature store 超时：界面应立即停止个性化，任务状态报告 `partial`，列出未确认的 feature store 和 backup restore-suppression；不能显示“已彻底删除”。

## 适用边界

- 本页定义 C06 的用户控制和传播 receipt；C09 实现记忆全域冲突/遗忘，C13 落实隐私安全与合规控制。
- 物理清除可受介质、备份、法定义务和组织政策约束，具体结论由责任人给出。
- 逻辑 deny 能阻止继续使用，但不能证明历史副本不存在。
- 用户 correction 不自动改写 HR/CRM 等组织 SoR；应路由到对应 Owner 的正式纠错流程。

## 常见失败与排查

- **删一张 profile 表即完成**：从 root object 遍历 index/cache/feature/training/backup lineage。
- **撤回和删除共用一个状态**：拆开 future-use deny 与 data-erasure workflow。
- **模型推断被删除后再次生成**：检查 reject lineage/tombstone 是否进入候选门。
- **export 包含其他成员数据**：验证 subject/tenant/代理 scope 与字段级权限。
- **UI 先报成功、后台失败**：终态必须由下游 receipt 聚合，失败保持 partial/unknown。

## 指标与分母

- **撤回残留消费率**：分子为撤回/删除逻辑生效后仍影响输出的 case 数；eligible denominator 为删除属性后续被请求的 case 数。
- **传播 receipt 完整率**：分子为所有已知副本/派生消费者均返回终态的请求数；eligible denominator 为删除请求总数。
- **删除后复活率**：分子为已 reject/delete 值未经新证据和授权重新 active 的 case 数；eligible denominator 为冻结恢复/重建测试数；阈值 `calibration_required`。

## 验证清单

- [ ] inspect 展示来源、推断、scope、purpose、有效性和版本。
- [ ] edit/reject/export/withdraw/delete 有不同状态与 receipt。
- [ ] 删除覆盖 cache、index、derived feature、training candidate、backup 恢复路径。
- [ ] logical invisible、physical erased、complete/partial/unknown 不混写。

## 项目与面试映射

- [[P4-01-状态记忆与数据|P4]]：建立删除传播清单、receipt 聚合和恢复前 tombstone 重放测试。
- [[OC-P2-PA-安全权限与合规|OpenClaw 项目案例]]：只用案例验证适配器的用户控制和日志脱敏，不声称平台已完成所有删除义务。
- 面试题：[[QB-K14-安全权限与治理#Q-K14-018：删除请求怎样传播并留下最小合规证据？|Q-K14-018]]、[[QB-K08-记忆与状态#Q-K08-006：用户画像怎样做到可同意、可纠正、可撤回？|Q-K08-006]]。

## 权威资料与事实边界

- [GDPR 官方文本](https://eur-lex.europa.eu/eli/reg/2016/679/oj)（Regulation (EU) 2016/679；核验：2026-09-02）：Articles 12–20 为欧盟透明、访问、纠正、删除和可携带背景；本页工程状态机不保证满足任一具体案件的法律义务。
- [W3C Data Privacy Vocabulary 2.3](https://w3id.org/dpv/)（Community Group Final Report，2026-02-25；核验：2026-09-02）：可表达 Rights、PersonalDataHandling 与处理状态；它不是 W3C Standard，也不提供物理删除证明协议。
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework/privacy-framework)（1.0 Final，2020-01；核验：2026-09-02）：提供隐私风险识别和控制结果；1.1 仍为 Initial Public Draft，具体保留期与证明阈值须组织校准。

## 关联导航

[[K08-C06-N08-Validity-Expiry-Refresh-Correction-Version-Supersession与Unknown|上一页：时间与版本]] · [[K08-C06-章节导读|章节导读]] · [[K08-C06-N10-个性化消费前复验呈现建议权限与SoR边界|下一页：消费前复验]] · [[K08-C09-章节导读|更新冲突与遗忘]] · [[K08-C13-章节导读|隐私安全与合规]] · [[K08-领域地图]]
