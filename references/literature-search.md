# 文献调研详细指南

## 核心原则：零幻觉检索

AI大模型会"幻觉"出不存在的论文——看起来格式正确、作者合理、标题像真的，但实际上是编造的。这是毕业论文的致命伤：答辩老师一查就能发现虚假引用。

**因此本skill采用"搜索引擎代理"模式：AI只负责构造搜索词和整理结果，所有论文信息必须来自搜索引擎返回的真实网页。**

## 检索数据源

| 数据源 | 搜索词格式 | 适用范围 |
|--------|-----------|----------|
| Google Scholar | `site:scholar.google.com {关键词}` | 英文文献、综合检索 |
| CNKI | `site:cnki.net {关键词}` | 中文核心期刊、学位论文 |
| 万方 | `site:wanfangdata.com.cn {关键词}` | 中文文献补充 |
| Semantic Scholar | `site:semanticscholar.org {关键词}` | 引用关系、影响力 |
| arXiv | `site:arxiv.org {关键词}` | 预印本、最新研究 |
| IEEE Xplore | `site:ieeexplore.ieee.org {关键词}` | 工程技术类 |
| ACM DL | `site:dl.acm.org {关键词}` | 计算机类 |
| PubMed | `site:pubmed.ncbi.nlm.nih.gov {关键词}` | 医学生物类 |

## 检索流程

### Step 1: 关键词提取

从研究主题中提取：
- **中文关键词** 3-5组（含同义词变体）
- **英文关键词** 3-5组（含缩写、全称）
- **组合策略**：核心词 + 方法词、核心词 + 应用词

示例（以"基于深度学习的文本情感分析"为例）：
```
中文: "深度学习 情感分析", "文本情感分类 神经网络", "情感识别 BERT"
英文: "deep learning sentiment analysis", "text sentiment classification transformer", "BERT opinion mining"
```

### Step 2: 多源并行检索

使用Agent工具并行发起多个WebSearch：

```
Agent 1: WebSearch "site:scholar.google.com deep learning sentiment analysis survey"
Agent 2: WebSearch "site:cnki.net 深度学习 情感分析 综述"
Agent 3: WebSearch "site:arxiv.org sentiment analysis transformer 2023 2024"
```

每个数据源取前10-15条结果。

### Step 3: 获取论文详情

对有价值的搜索结果，用WebFetch获取论文页面：

```
WebFetch(url="论文页面URL", prompt="提取: 标题、作者、期刊/会议、年份、摘要、关键词、DOI")
```

### Step 4: 结构化记录

将每篇论文记录到 `references/文献库.md`：

```markdown
## [1] Attention Is All You Need
- **作者**: Vaswani, A., Shazeer, N., Parmar, N., et al.
- **来源**: NeurIPS, 2017
- **DOI/URL**: https://arxiv.org/abs/1706.03762
- **检索方式**: WebSearch "site:scholar.google.com attention mechanism transformer" → 第1条结果
- **摘要**: 提出了Transformer架构，完全基于注意力机制...
- **与本文关系**: 本文方法的基础架构
- **关键发现**: 自注意力机制可以替代RNN/CNN用于序列建模
```

**`检索方式`字段说明：**
- 记录使用的搜索词和在结果中的位置
- 这是论文真实性的可追溯证据
- 缺失此字段的引用视为无效

### Step 5: 滚雪球法

从已找到的高引论文出发：
1. WebFetch 获取其参考文献列表
2. 对频繁被引用的论文进行追踪检索
3. WebSearch 验证并获取完整信息

### Step 6: 文献分类与综述框架

积累足够文献后（建议 ≥30 篇），按研究维度分类：

```markdown
# 文献综述框架

## 维度一：XX方向
- 代表工作: [1][5][12]
- 发展脉络: ...
- 当前局限: ...

## 维度二：XX方向
- 代表工作: [3][8][15]
- ...

## 研究空白（Research Gap）
- 现有工作未解决的问题: ...
- 本文的切入点: ...
```

## 常见问题

### Q: 搜索结果中的论文信息不完整怎么办？
A: 用WebFetch访问论文详情页获取完整信息。如果详情页也不全，记录已有信息并标注"[信息不完整]"。

### Q: 找不到足够的相关文献？
A: 1) 扩大关键词范围（加入上位概念）；2) 换数据源；3) 从已有文献的参考文献列表中追踪。

### Q: 中文文献检索效果不好？
A: CNKI和万方的网页版可能有访问限制。可尝试：1) 用Google Scholar搜索中文关键词；2) 搜索"知网 {关键词}"获取间接信息。

### Q: 如何判断文献质量？
A: 优先选择：1) 高引用量（同领域内）；2) 顶级期刊/会议；3) 近5年发表；4) 综述论文（用于梳理脉络）。
