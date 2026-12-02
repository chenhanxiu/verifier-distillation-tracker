# Taught Alike, Graded Alike: Why Better Models Make the Same Mistakes

- **作者**：Liang Yue、Eric A. Vance
- **首次公开日期**：2026-12-01
- **版本日期**：2026-12-01（v1）
- **原始论文**：https://arxiv.org/abs/2612.02380
- **DOI**：https://doi.org/10.48550/arXiv.2612.02380
- **代码与数据**：https://github.com/liyu2195/taught-alike-graded-alike

## 一句话结论

LLM Judge 会把自身特有错误系统性传给 reward-model student；142 个公开 RM 的错误相关性高到有效独立数量仅 2.6，而让相关 Judge 回避评分可将与人类排序的相关系数从 0.19 提到 0.69。

## 真正新增的内容

**论文原文结论**：作者用同一机制解释 answer key、teacher 与 grader 造成的共享偏差，并通过随机分配 12 个 Judge teacher 训练 144 个 RM，直接测到 teacher error transfer，而不只观察现成模型相关性。

**分析推断**：这给 verifier distillation 的 evaluator co-adaptation 提供了强实证：student 与 teacher 的 agreement 可能只是共享错误；多 Judge 数量也不能当独立证据量。

## 核心方法

1. 审计 12 个 frontier model 与 MMLU key 的共同分歧，并用专家/公开来源纠错。
2. 对 15,000 个 Chatbot Arena pair 使用 12 个 LLM Judge、匹配其准确率与长度偏好的 placebo、以及人类投票。
3. 指派 teacher 训练 144 个 reward model，比较 student 错误与 teacher、placebo、最相似真实 Judge 的继承程度。
4. 让 13 个 grader 排序 13 组 RM；Recusal 根据 Judge 间 agreement 无标签识别关联，只用无关 Judge 评分。

## 关键实验结果

**论文原文**：12 个 frontier model 共同反对 key、且可由专家或来源裁定的 63 题全部是 key 错。142 个公开 RM 等效独立数量为 2.6。每个 LLM Judge 都把错误传给 student，强于匹配准确率/长度偏好的 placebo；30 个可比情形中 28 个还强于最相似真实 Judge。Recusal 将与人类排序的相关从 0.19 提到 0.69。

## 证据质量与局限

随机 teacher 指派、placebo、公开代码/数据和可重算分析使因果证据较强。局限是训练数据与 RM 架构仍受实验范围限制；Recusal 依赖可识别的关联结构，若所有 Judge 同源或共享同一数据偏差，可能没有真正独立的 grader。

## 最接近的相关工作

最接近 Judge family bias、effective panel size、reward-model distillation、teacher-error inheritance 与 evaluator recusal。区别是把 teacher 错误传递做成受控训练实验，并将 grader 自家偏好与 key error 放入同一框架。

## 如何复用或推进 LLM-as-a-Verifier

建立 teacher–student–grader 血缘图；训练标签、模型选择和 sealed eval 尽量使用不同模型族及独立 hard oracle。聚合时按残差相关性估计有效 Judge 数，并在评价某 student 时回避其 teacher 及高度相关 grader。

## 对 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：除性能外报告 teacher-error transfer rate；对高相关 teacher 降权或 recuse。
- **A/B/T 与序数分布**：保留 Judge 间分歧和相关矩阵，不把多数票数量当独立样本量。
- **真值门控**：程序化/环境真值用于识别共享错误，优先级高于 Judge 共识。
- **critique states**：student critique 若复现 teacher 特有错误模板，应单独标记并从自训练池剔除。
- **高熵探索**：Judge 共识但无硬证据时仍保留少数分支，防止共同偏差清空探索。
- **sealed eval**：grader 与训练 teacher 跨家族、跨数据、不可见；正式结果同时给原 grader、recusal grader 与 hard-oracle 子集。