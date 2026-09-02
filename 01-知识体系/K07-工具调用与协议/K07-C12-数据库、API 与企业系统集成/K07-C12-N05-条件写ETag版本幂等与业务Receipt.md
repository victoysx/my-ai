---
id: K07-C12-N05
title: 条件写、ETag、版本、幂等与业务 Receipt
type: knowledge
domain: K07-工具调用与协议
topic: 数据库、API 与企业系统集成
level: advanced
status: reviewed
aliases:
  - 企业系统条件写
  - ETag 与业务回执
tags:
  - agent/integration
  - api/conditional-write
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 条件写、ETag、版本、幂等与业务 Receipt

## 一句话结论

企业写入必须把用户确认的业务载荷与当前资源版本、提交意图和幂等键绑定；HTTP 2xx/202、数据库 affected rows 或 SDK success 只是技术层结果，只有权威业务 receipt/查询才能升级为业务成功。

## 写入信封

```yaml
intent_id: purchase-draft-42
principal: user-123
tenant: tenant-a
resource: purchase/42
payload_digest: sha256:...
expected_version: '"etag-v7"'
idempotency_key: ...
confirmation_id: ...
adapter_version: erp-v5
```

条件写防止“读 v7、别人改成 v8、仍按旧状态提交”。HTTP 可用 ETag/If-Match；数据库可用 `UPDATE ... WHERE id=? AND version=?` 并校验 affected rows。供应商若不支持条件写，应标 `blind_write` 并提高确认/串行化/人工要求，不能伪造版本保护。

## 状态链

```text
read current version
 → normalize payload
 → authorize + confirm binding
 → recheck version/preconditions
 → send one attempt
   ├─ precondition failed/conflict → refresh; no silent overwrite
   ├─ accepted/async → pending; query by business key
   ├─ receipt verified → success
   └─ timeout/disconnect → unknown; do not change key and retry blindly
```

RFC 9110 的幂等方法描述多次相同请求的预期效果，不提供应用幂等存储，也不承诺网络/数据库只执行一次。业务 `POST` 可通过应用幂等键安全收敛，但语义、去重范围和 receipt 仍由系统定义。

## Receipt 合同

业务 receipt 至少包含：`system/resource_id/business_status/resource_version/intent_or_idempotency_key/payload_digest/principal/tenant/occurred_at/query_locator`。若供应商只返回 task id，则结果为 `accepted/pending`，需继续查 task 与最终资源；202 不等于完成。

## 并发冲突

冲突不是普通可重试错误。适配器需重新读取新版本，计算字段/业务差异，向 Agent/用户展示冲突；只有原确认仍覆盖新载荷和策略允许时才生成新 intent/attempt。不得自动 last-write-wins 覆盖高风险字段。

## 最小可验证场景

Agent 读取 CRM 客户地址 v7，用户确认修改；提交前另一员工改为 v8。If-Match 拒绝旧写，适配器展示冲突字段并要求重新确认。若提交后 timeout，则按 intent/business key 查询 receipt，而不是更换幂等键再次写。

## 工程契约

- expected version、payload digest、主体/租户、确认和 intent 原子绑定。
- 幂等键同一逻辑意图复用，不同载荷碰撞必须拒绝。
- adapter 保留 HTTP/database/vendor receipt 和领域 receipt 的映射。
- timeout 不等于未执行；unknown 进入 [[K07-C06-N05-未知结果状态查询对账与责任边界|C06 对账]]。
- 跨系统补偿是新业务动作，不是数据库 rollback，链接 [[K07-C07-章节导读|C07]]。

## 指标与分母

- **条件写覆盖率**：分子为目标系统实际校验 ETag/version 的写入数；分母为支持条件写且读取过当前版本的写入数。
- **回执验证率**：分子为取得并验证业务 receipt/权威查询的已发送 intent 数；分母为越过可能提交点的 intent 数；unknown 保留，阈值 `calibration_required`。

## 验证清单

- [ ] 写入绑定资源版本和确认载荷。
- [ ] conflict 会重新读取和展示，不静默覆盖。
- [ ] 2xx/202/affected rows 不自动等于业务成功。
- [ ] timeout 后先查 receipt，不盲重试。
- [ ] 幂等未被描述成 exactly-once。

## 项目与面试映射

- [[P1-05-契约与接口|P1]]：定义 ConditionalWriteRequest 与 BusinessReceipt。
- [[P1-05-测试与评测|P1 测试]]：在读后/提交前、提交后/响应前注入冲突与断线。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-005：超时、重试与幂等怎样避免重复副作用？|Q-K07-005]]、[[QB-K07-工具调用与协议#Q-K07-019：并行工具调用修改同一业务对象时如何防止冲突？|Q-K07-019]]。

## 权威资料与事实边界

- [RFC 9110 §8.8 Validators 与 §13 Conditional Requests](https://www.rfc-editor.org/rfc/rfc9110.html)（英文，核验：2026-09-02）：定义 ETag、If-Match、条件请求和 412；不定义企业业务版本或 receipt。
- [RFC 9110 §9.2.2 Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2)（英文，核验：2026-09-02）：定义 HTTP 方法幂等语义；不承诺 exactly-once 或应用级去重。

## 关联导航

[[K07-C12-N04-数据库只读参数化快照权限与资源预算|上一页：数据库读取]] · [[K07-C12-章节导读|章节导读]] · [[K07-C12-N06-跨系统语义映射Schema演进与Provenance|下一页：语义映射]] · [[K07-C06-章节导读|重试与幂等]] · [[K07-C07-章节导读|事务与补偿]]
