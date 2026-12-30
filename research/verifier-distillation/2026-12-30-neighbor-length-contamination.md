# Longer Company, Lower Scores: Neighbor-Length Contamination in Batched LLM-as-Judge Scoring

- 作者：Jiang, Junzhe; Li, Mingzhe
- arXiv ID：2612.42635
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-26（UTC）
- 版本：v1，2026-12-26（UTC）
- 原文：<https://arxiv.org/abs/2612.42635>
- DOI：<https://doi.org/10.48550/arXiv.2612.42635>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

批量 pointwise Judge 的绝对得分会被别的候选长度污染。

## 真正新增的内容与核心方法（原文）

目标文本字节级不变、位置随机，单独拉长语义固定的邻居；11 judge×5 家族、4 数据集 7 arms；配对 bootstrap，检验长度、质量、padding 和 batch size。

## 实验结果（原文报告）

7 arms 目标 1–10 分下移 1.38–2.24；RewardBench Chat 约 1/7 原正确排序 pair 被重排；去长度偏提示在 DS-V3/V4 估计污染减少 65–95%。

## 证据质量与局限（分析）

主要开放文本与多候选同上下文 scoring，不能直接外推至单 case Judge；prompt 可能引入其他偏差。

## 最接近的相关工作或比较基线

LLM judge 位置、verbosity、self-preference 偏差。

## 可复用设计 / 可验证下一步（分析建议）

冻结同一轨迹只改相邻候选长度及组内组成，比较单轨迹、去偏提示和批量评分的 flip 与通过率。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
