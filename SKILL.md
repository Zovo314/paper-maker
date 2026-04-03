---
name: paper-maker
description: Use when writing Chinese undergraduate or master's thesis (毕业论文). Covers full workflow from topic selection (选题) and proposal (开题报告) through literature review, experiment design, chapter-by-chapter writing, plagiarism check, and defense preparation (答辩). Triggers on thesis, graduation paper, 毕业论文, 开题报告, 学位论文, 论文写作.
license: Apache-2.0
compatibility: Requires WebSearch and WebFetch tools for hallucination-free literature search. Designed for Claude Code, Gemini CLI, Copilot CLI, or similar AI coding assistants.
metadata:
  author: zovo
  version: "1.0"
  language: zh-CN
---

# Paper Maker — 中国本硕毕业论文全流程

辅助完成从选题开题到答辩准备的毕业论文全流程。

**三条铁律：**
1. **文献零幻觉** — 所有引用必须来自 WebSearch/WebFetch 真实检索结果
2. **分层撰写** — 总纲 → 章纲 → 逐节展开，解决上下文窗口限制
3. **实验驱动** — 论文必须包含可复现的实验与数据支撑

## 全流程

```
Phase 0  选题与开题 ─→ 开题报告.md
    │
Phase 1  文献调研 ──→ references/文献库.md
    │                  （详见 references/literature-search.md）
    │
Phase 2  实验设计与执行 → 实验方案.md + experiments/
    │                    （详见 references/experiment-design.md）
    │
Phase 3  论文撰写 ──→ 论文总纲.md → 大纲/ → chapters/
    │                 （详见 references/writing-strategy.md）
    │
Phase 4  查重与修改 ─→ 格式定稿
    │
Phase 5  答辩准备 ──→ 答辩PPT
```

Phase 1 和 Phase 2 可能交叉迭代（实验中发现需要补充调研）。

---

## Phase 0: 选题与开题

### 信息收集

启动时必须向用户确认：

| 必填 | 说明 |
|------|------|
| 学位层次 | 本科 / 硕士 |
| 专业方向 | 具体专业 |
| 研究主题 | 大致方向或具体题目 |
| 学校格式要求 | 模板、字数、引用格式（GB/T 7714等） |
| 截止日期 | 各阶段DDL |
| 实验条件 | 可用设备、数据集、计算资源 |

### 开题报告

产出 `开题报告.md`：

1. 选题背景与意义（800-1000字）
2. 国内外研究现状（Phase 1完成后回填）
3. 研究内容与方法
4. 技术路线图
5. 预期成果
6. 进度安排
7. 参考文献（≥15篇，必须来自真实检索）

---

## Phase 1: 文献调研（零幻觉）

**详细指南见 [references/literature-search.md](references/literature-search.md)**

### 铁律

```
╔════════════════════════════════════════════════════════╗
║  禁止从AI记忆中生成任何论文标题、作者、期刊、年份      ║
║  禁止编造DOI、URL                                     ║
║  所有文献信息必须来自WebSearch/WebFetch返回结果         ║
║  违反 → 删除该引用，重新检索                           ║
╚════════════════════════════════════════════════════════╝
```

### 检索流程（简要）

1. 提取中英文关键词（各3-5组）
2. 多源并行检索（Google Scholar、CNKI、万方、arXiv、Semantic Scholar）
3. WebFetch 获取论文页面详情
4. 结构化记录到 `references/文献库.md`（必须包含`检索方式`字段）
5. 滚雪球追踪高引文献的参考文献
6. 积累 ≥30 篇相关文献后，撰写文献综述框架

### 文献记录格式

```markdown
## [编号] 论文标题
- **作者**: xxx
- **来源**: 期刊名/会议名, 年份
- **DOI/URL**: （从搜索结果复制的真实链接）
- **检索方式**: WebSearch "具体搜索词" → 第N条结果
- **摘要**: （从论文页面获取）
- **与本文关系**: （如何支撑研究）
```

`检索方式`字段是可追溯性保证，**必填**。

---

## Phase 2: 实验设计与执行

**详细指南见 [references/experiment-design.md](references/experiment-design.md)**

产出 `实验方案.md`，包含：
- 研究假设（H1, H2...）
- 实验变量（自变量、因变量、控制变量）
- 数据集/实验环境
- 基线方法 vs 提出方法 vs 对比方法
- 评估指标（定义 + 计算公式）
- 实验步骤（预处理 → 实现 → 测试 → 消融实验）

**实验代码规范：**
- 放在 `experiments/` 目录，含 README.md
- 配置与代码分离，随机种子固定
- 结果以表格+图表整理到 `实验结果.md`

---

## Phase 3: 论文撰写（三层递进）

**详细指南见 [references/writing-strategy.md](references/writing-strategy.md)**

### 为什么必须分层？

AI上下文窗口有限，一次性写完全文会导致前后术语不一致、后半质量下降、结构松散。

### 三层结构

**第一层：论文总纲** (`论文总纲.md`)
- 全文章节结构 + 每章预估字数
- 每章核心任务与关键论点
- **全文一致性约定**：术语表、符号表、人称时态、引用格式

**第二层：章节大纲** (`大纲/第X章.md`)
- 每节要点（2-3句）、引用文献、预估字数
- 关键图表规划
- 与前后章的衔接说明

**第三层：逐节撰写** (`chapters/第X章.md`)
- 每次写作加载：总纲 + 当前章大纲 + 术语表 + 前一节尾段 + 相关文献
- 写完一节检查术语/符号一致性后再写下一节

### 建议撰写顺序

第3章（方法）→ 第4章（实验）→ 第2章（综述）→ 第1章（绪论）→ 第5章（总结）

---

## Phase 4: 查重与修改

### 自查清单

- [ ] 全文术语统一
- [ ] 图表编号连续、正文中有引用
- [ ] 参考文献格式符合 GB/T 7714
- [ ] 所有文献在正文中被引用
- [ ] 中英文摘要内容对应
- [ ] 页码、目录正确

### 降重原则

- 用自己的话重述（保持学术准确性）
- 调整句式结构
- **禁止**简单同义词替换或语序打乱

---

## Phase 5: 答辩准备

- 答辩PPT（15-20页）
- 3分钟/5分钟精简陈述稿
- 预判常见提问 + 准备回答
- 核心图表提取到PPT

---

## 项目文件结构

完整模板见 [assets/project-structure.md](assets/project-structure.md)

```
Paper/
├── 开题报告.md
├── 论文总纲.md
├── 大纲/第1章.md ... 第5章.md
├── chapters/第1章.md ... 第5章.md
├── references/文献库.md, 文献综述框架.md
├── experiments/code/, results/, README.md
├── 实验方案.md, 实验结果.md
├── figures/
└── 论文终稿.md
```

---

## Red Flags — 立即停止

| 信号 | 行动 |
|------|------|
| 正在从记忆"回忆"某篇论文信息 | **停！用WebSearch检索** |
| 写了3000字没参考大纲 | **停！回读大纲** |
| 实验结果不理想想修改数据 | **停！学术不端，调整方法** |
| 跨章节复制大段文字 | **停！用自己的话重述** |
| 生成的引用没有`检索方式`字段 | **停！补充检索来源** |
