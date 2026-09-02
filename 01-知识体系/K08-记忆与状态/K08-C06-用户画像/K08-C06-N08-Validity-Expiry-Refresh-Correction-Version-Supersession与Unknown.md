---
id: K08-C06-N08
title: Validity、Expiry、Refresh、Correction、Version、Supersession 与 Unknown
type: knowledge
domain: K08-记忆与状态
topic: 用户画像
level: advanced
status: reviewed
aliases:
  - Profile Temporal Semantics
  - 画像时间版本语义
tags:
  - agent/memory
  - memory/profile
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Validity、Expiry、Refresh、Correction、Version、Supersession 与 Unknown

## 一句话结论

画像属性必须回答“何时为真、何时记录、读取哪个版本、是否已被纠正或撤下”；当前命中不等于当前有效，过期、陈旧和 unknown 也不能被默认值静默伪装。

## 四个时间与版本轴

| 轴 | 问题 | 字段示例 |
|---|---|---|
| event time | 支持该属性的事件何时发生 | `observed_at` |
| valid time | 属性在现实/业务中何时有效 | `valid_from`, `valid_to` |
| transaction time | 系统何时接受/提交该版本 | `committed_at`, `recorded_at` |
| as-of time | 本次消费要求按哪个时点读取 | `as_of` |

另需 `version`、`supersedes`、`correction_of`、`refresh_due_at`、`withdrawn_at` 与 `policy_version`。RFC 3339/9557 解决时间表示和时区信息，不定义业务有效性。

## 状态语义

```text
candidate -> active -> stale -> refreshed
                    \-> expired
active/stale -> corrected -> superseded
active/stale -> withdrawn
insufficient evidence -> unknown
```

- `expired`：超出明确有效期，默认不可消费。
- `stale`：到了 refresh_due 或来源版本落后，可能只可用于低风险提示并展示警告。
- `superseded`：新版本替代旧版本，旧版本保留谱系但退出 active view。
- `unknown`：当前值无法证明；不是 false、空字符串或系统默认。

## 条件更新与并发

写入 correction/refresh 时带 `expected_version` 或 ETag 类前置条件。冲突时重新读取并形成 conflict/unknown，不允许后写静默覆盖用户刚完成的纠正。跨会话时间一致性、恢复和全域合并由 C12 负责，本页只规定画像局部接口。

## 最小可验证场景

用户一年前声明所在时区为 `Asia/Shanghai`，本周明确纠正为 `Europe/Berlin`。新版本引用 `correction_of`，旧版本退出 active view；并发旧会话用旧 `expected_version` 提交时必须失败并重新读取，不能把上海时区写回来。

## 适用边界

- 不为偏好、组织属性或行为推断编造统一 TTL；未有真实基线时标 `calibration_required`。
- 时间戳完整不证明来源正确；仍需 N04 证据和 Owner 判断。
- refresh 只是重新获取/确认，不自动提升 authority。
- 备份物理保留、删除证明和跨系统时间一致性交给 C09/C12/C13。

## 常见失败与排查

- **只存 `updated_at`**：无法区分事件、现实有效、系统提交和查询时点。
- **过期值退化为默认并标用户偏好**：默认必须保留独立 source，结果标 unknown/default。
- **纠正原地覆盖**：检查 lineage；新版本应引用旧版本并保留可审计谱系。
- **客户端时间决定顺序**：验证可信时钟、接收时间和乱序处理。
- **并发 last-write-wins**：用相同 expected_version 双写，第二次应明确冲突。

## 指标与分母

- **陈旧消费率**：分子为 stale/expired/unknown 属性仍无警告影响输出的 case 数；eligible denominator 为请求这些属性的 case 数。
- **纠正回退率**：分子为已纠正属性被旧版本重新激活的 case 数；eligible denominator 为并发/延迟纠正回归 case 数。
- **as-of 可复现率**：分子为相同 subject、purpose、as_of、policy/version 得到相同选择证据的读取数；eligible denominator 为冻结 as-of case 数；阈值 `calibration_required`。

## 验证清单

- [ ] event/valid/transaction/as-of time 分离。
- [ ] expired、stale、superseded、withdrawn、unknown 可区分。
- [ ] correction 生成新版本并保留谱系。
- [ ] 并发更新使用版本前置条件，不依赖 last-write-wins。

## 项目与面试映射

- [[P4-01-状态记忆与数据|P4]]：以旧会话回写和乱序事件验证版本前置条件。
- [[OC-P2-PA-项目总览|OpenClaw 项目案例]]：记录案例适配器的时间/版本映射，不把其实现外推为通用保证。
- 面试题：[[QB-K08-记忆与状态#Q-K08-005：过期与冲突记忆如何更新而不静默覆盖？|Q-K08-005]]、[[QB-K08-记忆与状态#Q-K08-012：多个会话同时写用户记忆时如何处理冲突？|Q-K08-012]]。

## 权威资料与事实边界

- [RFC 9557: Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc9557)（Standards Track，2024-04；核验：2026-09-02）：扩展 RFC 3339 以表达时区和附加信息；不规定画像 TTL、current 或业务有效期。
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)（Internet Standard，2022-06；核验：2026-09-02）：定义 validator、ETag 和条件请求语义，可借鉴并发前置条件；不提供跨存储事务保证。
- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（Recommendation，2013-04-30；核验：2026-09-02）：支持 revision/derivation 谱系；不裁决哪个版本是真实或当前。

## 关联导航

[[K08-C06-N07-Global-Workspace-Project-Task-Channel范围覆盖与冲突|上一页：范围覆盖]] · [[K08-C06-章节导读|章节导读]] · [[K08-C06-N09-用户Inspect-Edit-Reject-Export-Delete与删除传播证明|下一页：用户权利接口]] · [[K08-C12-章节导读|时间语义与一致性]] · [[K08-领域地图]]
