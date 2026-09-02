---
id: P2-KA-REVIEW
title: 企业知识助手故障复盘与面试表达
type: project
maturity: P2
project_code: P2-KA
domains: [K03-产品与需求工程, K13-数据评测与实验, K15-工程化与生产运维]
status: reviewed
aliases: [知识助手复盘, P2-KA 面试表达]
tags: [project/p2, incident-review, interview]
created: 2026-08-26
updated: 2026-09-02
---

# 企业知识助手故障复盘与面试表达

## 角色、触发与交付物

事故指挥官负责止损，安全与数据所有者定界影响，工程负责人修复，产品/制度专家验证业务后果。越权、错误高风险答案、撤销滞后、引用错配、可用性或成本异常触发复盘。交付物是时间线、受影响集合、根因证据、修复/回归、残余风险和责任人，不是“模型幻觉”一句话。

## 复盘状态与关键数据

`DETECTED → CONTAINED → SCOPED → ROOT_CAUSED → REMEDIATED → VERIFIED → CLOSED`。`Incident` 保存 `incident_id、first_bad_version、affected_subject/object、trace_ids、knowledge/policy_snapshot、hypotheses、evidence、counterfactual、actions`。

```pseudo
if suspected_acl_leak:
  disable(snapshot); revoke_links(); preserve_redacted_traces()
  compute_affected_set(index_events, authz_decisions)
  reproduce_with_fixture(); patch(); run_security_regression(); staged_restore()
```

示例演练：父目录 ACL 已撤销，但继承变更未触发子文档刷新；索引仍允许召回。恢复先写全路径 deny tombstone，再修事件传播和刷新逻辑，最后加入“父级 ACL 改动×子级继承”回归。此处是设计演练，不代表真实线上事故。

## 验证目标与面试表达

建议目标：高危事件 5 分钟内止损、30 分钟内形成初步影响范围、修复后越权回归 0、行动项 100% 有所有者/期限/验证证据。面试按“背景与约束→个人责任→故障链→为何原门禁未发现→止损→根治→回归→残余风险”表达；禁止虚构 DAU、节省金额或准确率提升。

`KA-DEMO-01` 的推荐讲法是：“我把一个看似简单的问题拆成有证据问答、带不确定性的建议和需确认写入三类任务；用固定知识/ACL 夹具证明旧制度、越权附件和重复确认不会造成错误答案或重复副作用；本地证据只支持 E0–E2，因此线上收益仍待校准。”这句话同时交代边界、核心决策、验证和事实等级。

追问时沿一条轨迹回答：为何检索前授权、为何确认绑定草稿哈希、工具 timeout-unknown 如何恢复、哪条门禁防止回归。若只能描述 RAG 组件而不能指出事件、receipt 或断言，不算完成项目表达。

## 安全与成本权衡

为取证保留更多数据会增加隐私风险，采用哈希和受控解密；快速全库重建成本高，可先 deny 再逐步恢复。不可为了恢复可用性绕过权限门禁。复盘衡量系统改进而非归咎个人或只调 Prompt。

## 验收与证据

用同一 ACL fixture 复现演练故障，证明旧版本失败、新版本修复且相邻权限场景不回归；核对时间线可由 trace、索引和策略事件交叉还原，行动项包含所有者、期限和验收测试。面试表达由未参与实现者复述，若无法解释门禁缺口和残余风险则视为未通过。

复盘附一张“主张—证据—事实等级”表：设计意图可引用决策账本，本地通过可引用断言与 trace，线上效果只能引用 E3。对“提高准确率、降低成本、无人值守”等没有 E3 的主张明确标记未知。

本项目使用 [[RAG排障树]] 按数据、索引、召回、重排、上下文、生成和引用逐层定位故障；每个分支都要留下可证伪假设、最小测试、止损、修复和回归证据，不能以“再问一次变好了”作为恢复证明。

## 关联

[[P2-KA-项目总览|项目总览]] · [[P2-项目地图]] · [[K02-C09-N01-故障分类与因果归因]] · [[K03-C10-N03-上线复盘与因果边界]] · [[K04-C11-N04-韧性演练证据与运营交接]] · [[A-K06-012-召回高但答案差的端到端误差归因|深度答案：RAG 误差归因]]（本页只提供设计演练与故障证据，不证明生产指标） · [[P0-项目地图]] · [[P1-项目地图]] · [[QB-K15-工程化与生产运维#Q-K15-012：生产事故复盘如何从模型错误落到系统改进？|Q-K15-012]]
