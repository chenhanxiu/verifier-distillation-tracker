# When Agreement Hides Disagreement: Are We Evaluating LLM Judges Fairly?

- **作者**：Junda He；Xiangyu Shan；Jieke Shi；Yunbo Lyu；Gou Tan；Xiuwei Shang；Zhou Yang；Christoph Treude；David Lo
- **首次公开日期**：2026-11-30
- **版本日期**：2026-11-30（v1）
- **原始论文**：https://arxiv.org/abs/2611.40719
- **代码链接**：论文元数据未提供公开代码链接
- **发表信息**：ICSE 2027

## 一句话结论

**论文原文结论**：以 pooled human label 评价 LLM Judge 会制造“Judge 在争议样本上优于人类”的错觉；按人类共识分层并对比 held-out human 后，最佳 Judge 整体低于匹配的人类基线。

## 真正新增的内容

论文提出 Consensus-Sensitive Judge Evaluation（CSJE），不把人类分歧压成单一 gold label，而是按共识强度分层，并为 Judge 配置同等条件的 held-out human baseline；还提出 Human-Ceiling Agreement（HCA）作为随机与人类参考之间的归一化单分数。

## 核心方法

在代码摘要、commit message 生成和代码可读性三个 benchmark 上，按人类评分一致程度分组；每组比较 Judge 与留出人类对剩余面板的匹配度。进一步测试 3 个 frontier 模型和 2 个 multi-agent Judge 方法。

## 关键实验结果

- 原研究报告的最佳 Judge 在匹配人类基线后，整体均低于 human baseline。
- 争议 commit message 上，匹配基线缩小了 GPT-4 在“是否解释变更”维度的表面优势。
- 争议代码摘要上，纯人类控制即可复现 GPT-4-turbo 在内容充分性上的表面优势。
- Claude Opus 4.8、Gemini 3.1 Pro、GPT-5.5，以及 CodeVisionary、SE-Jury 均未带来一致增益。

## 证据质量与局限

跨三个软件工程 benchmark，包含人类控制、frontier 模型和多 Agent 方法，直接检验了评价协议偏差；ICSE 接收增强可信度。局限是领域集中于软件工程，HCA 仍将多维分歧压成单数；held-out human 也并非客观真值。

## 最接近的相关工作

Judge panel 有效规模、Agreement Overstates Evidence、MAWILE、LLM Judge 人类一致性、soft-label/分布式标注与 ordinal probabilistic reward modeling。

## 如何复用或推进 LLM-as-a-Verifier

保留每位人工/Judge 的原始 ordinal 分布与争议强度，不先多数投票成 gold；按高共识、低共识分别校准 verifier，并把 held-out human 与程序真值作为不同参考层。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—pairwise A/B/T**：低人类共识样本天然应进入 T 或软分布，而不是强制 A/B。
- **分析推断—序数评分分布**：蒸馏 panel 分布及其熵，报告 verifier 相对 human ceiling 的分层表现。
- **分析推断—score-level OPD**：高分歧状态降低 teacher 权重，避免把争议偏好固化为确定梯度。
- **分析推断—sealed eval**：独立留出评审者与任务，并按共识层报告，禁止用 pooled label 制造虚假“超人”结论。
