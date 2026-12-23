# Order-Blind, or Just Blind to the Test? Three Patterns of Position Bias in Decision-Model Judges

- 作者：Yusuke Takahashi, Kyle Wild
- 首次公开日期（arXiv 公告日）：2026-12-22；未另行证实更早的独立公开版本。
- arXiv 投稿/版本日期：21 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.34397](https://arxiv.org/abs/2612.34397) · [全文](https://arxiv.org/html/2612.34397v1) · [DOI](https://doi.org/10.48550/arXiv.2612.34397)
- 代码/数据：https://github.com/aix-sc/order-blind-decisions/tree/pairwise-slots
- 收录方向：主线 2 — 生成式/概率型 Verifier 与轨迹评分

## 一句话结论

概率型决策 Judge 的平均分看似稳定，并不排除单案例在选项排列变化时翻判。

## 真正新增的内容与核心方法（原文）

使用 RewardBench2 的成对偏好任务将候选位置置换至四种位置安排，记录七个决策模型的胜者概率并分别估计首位、早位及第二位置偏差；对两次不同排列的概率做均值融合。

## 关键实验结果与验证口径（原文）

约五分之一的样本会在位置变化时改变判决，但平均性能可保持接近。仅提示忽略顺序没有稳定消除偏差，平均两种排列的预测概率改善所有受测模型；传统首尾位置对比漏掉第二位置偏好。

## 证据质量与局限

只覆盖偏好评估、有限模型/排序结构；非 Agent 长轨迹且无校准到人工绝对等级的验证，融合增加推理成本。

## 最接近的相关工作

RewardBench2、LLM-as-a-Judge position bias 与 permutation self-consistency；增量在位置模式细分和单样本概率变化。

## 可复用设计 / 验证下一步（分析建议）

对同案例候选互换、证据顺序扰动，按目标错误类型报告翻判率、概率差值、校准和融合后的召回/精度；保存原始分布而非仅保存二值标签。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
