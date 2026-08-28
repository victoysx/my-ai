---
id: K01-C01-N01
title: Unicode 字节、字符与规范化
type: knowledge
domain: K01-大模型原理
topic: Tokenization
level: advanced
status: reviewed
aliases:
  - Unicode 与 Tokenizer 边界
  - 字节码点字素簇
tags:
  - llm/tokenization/unicode
  - engineering/text/normalization
  - agent/reliability/evidence
created: 2026-08-28
updated: 2026-08-28
---

# Unicode 字节、字符与规范化

> [!abstract] 一句话结论
> 字节、Unicode code point、grapheme cluster 与 token 是四种不同坐标；任何会改写文本的规范化都必须携带版本和原文坐标映射，否则 Agent 的引用、脱敏与审计证据可能悄然错位。

## 前置知识

- 能区分字符串的逻辑内容与 UTF-8 序列化结果。
- 了解 tokenizer 由 normalizer、pre-tokenizer、model、post-processor 组成。
- 知道数组 offset 可能采用字节、code point 或 UTF-16 code unit 下标。

## 本页解决什么问题

同一个屏幕上看似“一字符”的内容，为什么可能占多个 code point、多个 UTF-8 byte，却被编码为一个或多个 token？NFC、NFD、NFKC、NFKD 又会怎样改变比较、检索和原文证据？

## 准确定义

| 术语 | 精确定义 | 常见误解 |
|---|---|---|
| byte | 8 bit 的存储单元；UTF-8 用 1—4 byte 编码一个 Unicode scalar value。 | byte 不是“英文字符”。 |
| code point | Unicode 代码空间中的编号，写作 `U+XXXX`；抽象字符与 code point 的关系也不总是一对一。 | code point 不等于用户看到的一个字。 |
| code unit | 某编码形式的基本单元；UTF-8 是 8 bit，UTF-16 是 16 bit。 | JavaScript 的 `length` 不是 UTF-8 byte 数。 |
| extended grapheme cluster | UAX #29 默认规则给出的用户感知字符近似边界，可含多个 code point。 | emoji ZWJ 序列不能安全地按单个 code point 截断。 |
| canonical equivalence | 两个 code point 序列按 Unicode 具有相同抽象文本，例如预组 `é` 与 `e + ◌́`。 | 二进制不同不表示语义一定不同。 |
| compatibility equivalence | 允许折叠排版或兼容差异的等价，例如部分全角/圈字符；可能丢失有意义区分。 | NFKC 不是无损清洗。 |
| token | tokenizer 版本定义的词表单元或 byte 片段；它不是 Unicode 标准概念。 | 一个 token 不保证对应一个 code point 或字素簇。 |

## 核心原理

### 四层坐标

对字符串 `é` 有两种常见表示：

```text
NFC: U+00E9              -> UTF-8 C3 A9        -> 1 code point, 2 bytes
NFD: U+0065 U+0301       -> UTF-8 65 CC 81     -> 2 code points, 3 bytes
显示: 两者通常各是 1 个 extended grapheme cluster
token: 数量由 tokenizer 的规范化、词表和版本决定
```

因此“第 2 个字符”没有自明含义。接口必须写成 `byte_offset`、`codepoint_offset`、`utf16_offset` 或 `grapheme_index`，不能只写 `offset`。

### 四种规范化形式

| 形式 | 分解 | 再组合 | 是否保留兼容差异 |
|---|---|---|---|
| NFD | canonical | 否 | 是 |
| NFC | canonical | 是 | 是 |
| NFKD | canonical + compatibility | 否 | 否 |
| NFKC | canonical + compatibility | 是 | 否 |

NFC 常用于把规范等价序列收敛到稳定表示。NFKC 会进一步折叠兼容字符，不应在证件号、代码、签名原文或需要版面语义的证据上盲用。

### 必要算法、复杂度与数据结构

规范化可概括为：递归分解 code point、按 canonical combining class 稳定重排，再按目标形式做 canonical composition。生产实现应使用 Unicode 数据表，不自行维护少量替换规则。

```text
normalize(form, codepoints):
  decomposed = recursive_decompose(codepoints, compatibility=form has K)
  ordered = stable_reorder_by_combining_class(decomposed)
  if form is NFC or NFKC:
      return canonical_compose(ordered)
  return ordered
```

- 时间：对输入 code point 数 $n$ 通常为 $O(n)$；组合标记重排的局部实现细节由库保证，不应据伪代码推导具体常数。
- 空间：输出及原文映射通常为 $O(n)$。
- 数据结构：Unicode 属性表、分解映射表、组合映射表、`normalized_span -> raw_span` 映射。
- UTF-8 解码必须拒绝非法序列、过长编码和 surrogate 范围；不要以“尽量解码”替代协议约定。

## 可复现输入输出例

仅使用 Python 标准库：

```python
import unicodedata

raw = "e\u0301👩‍💻"
nfc = unicodedata.normalize("NFC", raw)
print([f"U+{ord(c):04X}" for c in raw])
print([f"U+{ord(c):04X}" for c in nfc])
print(len(raw.encode("utf-8")), len(nfc.encode("utf-8")))
print(raw == nfc, unicodedata.normalize("NFC", raw) == nfc)
```

预期输出：

```text
['U+0065', 'U+0301', 'U+1F469', 'U+200D', 'U+1F4BB']
['U+00E9', 'U+1F469', 'U+200D', 'U+1F4BB']
14 13
False True
```

这里的 emoji 序列含三个 code point，但按扩展字素簇规则通常作为一个用户感知字符；Python `len` 也不是字素簇计数器。

## 真实 Agent 场景

RAG Agent 从 PDF 抽取原文，检索层为提高召回做 NFC，答案层却把规范化字符串的 code point offset 直接应用到 UTF-8 原始字节。结果是引用高亮偏移，脱敏器可能漏掉组合字符后的敏感片段。

正确链路：

1. 保存 `raw_bytes` 和严格解码结果，不把规范化文本当原始证据。
2. 规范化时生成 raw↔normalized span map，并记录 Unicode/normalizer 版本。
3. 检索、生成、引用分别声明坐标系。
4. 展示前将引用 span 映回原文字节并做边界复核。
5. 对 emoji、组合标记、RTL、全角字符和非法 UTF-8 建金样本。

## 工程接口与版本契约

```json
{
  "raw_sha256": "…",
  "encoding": "UTF-8-strict",
  "unicode_version": "17.0.0",
  "normalization": "NFC",
  "normalized_text": "é👩‍💻",
  "offset_unit": "utf8_byte",
  "span_map_version": "norm-map/v2",
  "tokenizer_sha256": "…"
}
```

不变量：

- 原文证据由 `raw_sha256 + byte span` 唯一定位。
- 规范化函数在同版本下幂等：`NFC(NFC(x)) = NFC(x)`。
- offset 转换失败时返回显式错误，不夹取“最近字符”。
- 规范化版本、解码错误策略或 Unicode 数据版本变化都触发回归。

## 边界与权衡

- NFC 解决 canonical equivalence，不解决大小写、同形异义字符或语言学分词。
- NFKC 可减少兼容变体，却可能改变代码、数学符号或账号标识；是否使用是领域策略。
- grapheme cluster 是默认用户感知边界近似，特定语言可能需要 tailored profile。
- byte-level tokenizer 降低未知字符问题，但序列长度、模型架构和训练成本仍需实测。
- 本页说明编码事实；“提高召回”“降低成本”属于待实验工程假设。

## 失败诊断

| 症状 | 专属证据 | 定位步骤 | 修复门槛 |
|---|---|---|---|
| 同形文本缓存 miss | raw/NFC/NFD 的 code point dump | 比较规范化前后哈希和 form | canonical 等价金样本命中同一规范键 |
| 引用高亮错位 | raw byte span、normalized span、映射版本 | 逐段回映并核对 UTF-8 边界 | 组合字符/emoji 集合 span 精确率 100% |
| 用户名被错误合并 | NFKC 前后 diff | 找出 compatibility decomposition | 标识符策略明确允许后才能折叠 |
| emoji 被截成残片 | code point 与 grapheme 边界日志 | 用 UAX #29 实现重放截断 | 不在扩展字素簇内部切割 |
| 非法字节被静默替换 | 解码错误计数、replacement char 位置 | 用 strict 与 replace 双路对照 | 协议输入非法时显式拒绝或隔离 |

## 指标与计算口径

- **规范等价收敛率（比例）**：分子为 gold 标注 canonical-equivalent 的字符串对经指定 form 后字节完全一致的对数；eligible denominator 为 Unicode 版本可判、两端严格解码成功的 canonical-equivalent 对数；排除损坏字节并单列，分母为 0 记 `not_applicable`。
- **原文 offset 回映准确率（比例）**：分子为 normalized span 回映后与人工 gold UTF-8 byte span 完全一致的 span 数；eligible denominator 为含组合字符、ZWJ 或兼容字符且 gold 完整的 span 数；不排除空 span，映射异常计失败，零分母记 `not_applicable`。
- **规范化字节膨胀倍数（非比例）**：eligible sample 为严格 UTF-8 可解码的非空文本；逐样本计算 `normalized_bytes/raw_bytes`，按语言与内容类型聚合 P50/P95，单位倍；固定 Unicode 数据、form、窗口和语料版本，原始字节为 0 的输入单列。

## 验证清单

- [ ] NFC/NFD canonical-equivalent 对通过一致性测试。
- [ ] NFKC 会改变的标识符已进入拒绝或人工复核集。
- [ ] UTF-8 byte、code point、UTF-16 和 grapheme 坐标均有具名字段。
- [ ] raw↔normalized↔token 三段映射可逆到契约允许的精度。
- [ ] Unicode 数据版本和解码错误策略写入产物指纹。

## P0—P4 项目映射

| 阶段 | 本页交付 |
|---|---|
| P0 概念验证 | 用上述 Python 例证明 byte/code point/grapheme 不等价。 |
| P1 离线基线 | 建组合字符、emoji、RTL、全角和非法字节金样本。 |
| P2 Agent 接入 | 贯通检索、引用、脱敏的 raw↔normalized span map。 |
| P3 安全上线 | 标识符禁用盲目 NFKC，offset 失败阻断引用与写操作。 |
| P4 持续治理 | 按 Unicode/normalizer 版本监控回映率和异常字节。 |

## 面试追问

### 1. code point 与用户看到的字符为什么不同？

- 回答主线：组合标记、ZWJ emoji、UAX #29 extended grapheme cluster；再说明 offset 坐标必须命名。
- 失分点：把 UTF-8 byte、UTF-16 code unit、code point 和 grapheme 混成“字符”。

### 2. NFC 与 NFKC 应该如何选？

- 回答主线：NFC 保留 compatibility distinction；NFKC 会折叠兼容字符，需按标识符/证据语义决策。
- 失分点：声称 NFKC 总是更干净或无损。

### 3. Tokenizer 已经是 byte-level，是否还需要 Unicode 治理？

- 回答主线：仍需处理输入解码、显示、引用、比较、模板和业务标识符；byte fallback 只覆盖模型编码的一段。
- 失分点：把“不会 OOV”推导成引用、安全和多语质量都正确。

## 权威资料与证据边界

- [Unicode UAX #15：Normalization Forms](https://unicode.org/reports/tr15/)（Unicode Consortium，核验于 2026-08-28）：规范 NFC/NFD/NFKC/NFKD 与一致性要求；不证明某 form 适合所有业务字段。
- [Unicode UAX #29：Text Segmentation](https://unicode.org/reports/tr29/)（Unicode Consortium，核验于 2026-08-28）：定义默认扩展字素簇边界；特定语言 profile 仍可能调整规则。
- [RFC 3629：UTF-8](https://www.rfc-editor.org/rfc/rfc3629)（IETF/RFC Editor，核验于 2026-08-28）：规定 UTF-8 编码范围与合法性；不定义 tokenizer 的 token 边界。
- [Hugging Face Tokenizers Pipeline](https://huggingface.co/docs/tokenizers/main/api/tokenizer)（官方文档，核验于 2026-08-28）：验证 normalizer 到 model/post-processor 的工程流水线；具体模型实现仍须绑定版本。

## 关联导航

- 上级：[[K01-C01-章节导读|Tokenization 章节导读]]
- 前置：[[K00-C08-章节导读|表示学习]]
- 下一页：[[K01-C01-N02-BPE-WordPiece与Unigram|BPE、WordPiece 与 Unigram]]
- 跨域：[[K13-领域地图|数据评测与实验]] · [[K14-领域地图|安全权限与治理]]
