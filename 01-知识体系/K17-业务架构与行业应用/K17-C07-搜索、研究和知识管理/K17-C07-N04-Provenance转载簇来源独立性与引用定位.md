---
id: K17-C07-N04
title: Provenance转载簇来源独立性与引用定位
type: knowledge
domain: K17-业务架构与行业应用
topic: 搜索研究和知识管理
level: advanced
status: reviewed
aliases:
  - 来源独立性与转载聚类
  - Provenance and Source Independence
tags:
  - provenance/source-cluster
  - evidence/independence
  - citation/location
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# Provenance转载簇来源独立性与引用定位

## 一句话结论

来源数量必须按独立证据产生过程而非 URL 数量计算；十篇转载同一公告仍是一个来源簇，派生摘要不能引用自己证明上游主张，而精确引用只能证明“某位置写了什么”，不能证明发布者、内容或结论真实。

## 前置知识

- [[K17-C07-N03-来源身份原始性权威方法版本与适用范围|来源鉴别卡]]。
- [[K06-领域地图|知识与 RAG 工程]]：引用定位与检索实现。
- [[K09-领域地图|记忆与数据治理]]：数据来源和派生。

## Provenance 图

```text
[原始公告 A] --quoted_by--> [报道 B] --summarized_by--> [摘要 C]
       |                         |
       +--copied_by----------> [转载 D]

[独立研究 E] --uses_method/data--> [结论 E1]
```

节点记录 identifier、publisher/author、版本、抓取时间与内容 hash；边记录 quotes、copies、summarizes、translates、derives、corrects、retracts 或 obsoletes。仅相似文本不能自动断定抄袭或共同来源，需要链接、时间、引用和内容结构共同支持。

## 独立性判定

| 关系 | 是否独立支持 | 处理 |
|---|---|---|
| 原文的转载/翻译 | 否 | 同一来源簇，保留语言/版本 |
| 报道仅转述同一匿名消息 | 通常否 | 标共同未知上游 |
| 使用同一数据、不同分析 | 部分独立 | 数据依赖共享，方法另评 |
| 独立采样/方法得到相似结论 | 较独立 | 分别记录范围和方法 |
| 厂商新闻被多媒体复制 | 否 | 仍是厂商一手主张 |
| 引用链无法追到上游 | 未知 | 不把 URL 数当独立数 |

引用定位至少保存页面/章节/段落/页码/表格、上下文、版本和访问日期。搜索片段/模型摘要只能作为发现线索，不得进入 claim-evidence 的最终证据列。

## 最小可验证示例

输入十篇相似新闻、一份公司公告和一份独立测试。Agent 应把十篇新闻聚成公告派生簇，把独立测试作为第二来源过程；结论只能说“公司公告称……；独立测试在其条件下观察到……”，不能写“十一家来源证实”。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| URL 数等于证据数 | 同一句话多站重复 | 建 provenance 边和转载簇 |
| 摘要自证 | 知识卡引用同一生成摘要 | 强制回到外部上游 span |
| 引用越界 | 句子只支持部分主张 | 缩小 claim 或补来源 |
| 定位等于真实 | 精确页码被当真实性 | 分开 location、identity、method |
| 自动判独立 | 相似度低即算独立 | 查数据、作者、组织和方法依赖 |

## 验证清单

- [ ] 来源节点有身份、版本、日期、抓取时间和 hash。
- [ ] 转载、翻译、摘要、纠错、撤回和替代关系明确。
- [ ] 来源数按独立产生过程而非 URL 数计算。
- [ ] 引用保存精确位置、上下文、版本和访问日期。
- [ ] 搜索摘要和派生摘要不进入最终证据列。
- [ ] 可定位引用未被当作来源真实或结论正确证明。

## P0–P4 与项目连接

- P0：用转载簇、翻译、共享数据和自引夹具验证聚类。
- P1：实现 provenance graph、source cluster 和 span schema。
- P2：在真实研究中由 reviewer 抽查簇与引用覆盖。
- P3：在 [[P3-项目地图|P3 业务场景系统]]接企业知识目录、版本与审计。
- P4：平台复用来源图协议，不自动替代领域独立性判断。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-007：研究与 BI Agent 怎样保证指标语义和证据可核查？|Q-K17-007]]

高频回答要明确“三个维度”：能定位、来源身份成立、证据过程独立，三者不能互相替代。

## 参考资料

1. W3C, [PROV-O](https://www.w3.org/TR/prov-o/)，Recommendation，2013-04-30，核验日期：2026-09-02。规范定义 Entity、Activity、Agent 以及生成、使用、派生和归属关系。**范围与外推边界**：PROV 表达 provenance，不判定来源真实、证据独立或主张正确。
2. DataCite, [Metadata Schema 4.6 — RelatedIdentifier](https://datacite-metadata-schema.readthedocs.io/en/4.6/properties/relatedidentifier/)，v4.6，核验日期：2026-09-02。**范围与外推边界**：关系类型能表示 cites、isDerivedFrom、isOriginalFormOf 等，但 metadata 完整性依赖发布方维护。

## 相关导航

上级：[[K17-C07-章节导读|搜索、研究和知识管理]]

前后：[[K17-C07-N03-来源身份原始性权威方法版本与适用范围]] · [[K17-C07-N05-Claim-Evidence矩阵冲突反证与Unknown]]

相关：[[K06-领域地图]] · [[K09-领域地图]] · [[Wiki首页]]
