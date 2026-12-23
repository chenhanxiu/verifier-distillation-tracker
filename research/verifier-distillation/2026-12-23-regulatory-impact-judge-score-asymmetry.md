# Weighing the scales: Language models as judges of regulatory impact assessments

- 作者：Maxwell Wegelin Sarmento de Carvalho, Flavio Saab, Luiz Felipe Monteiro Seixas, Henrique Cavalieri da Silva, Marne Santos de Melo
- 首次公开日期（arXiv 公告日）：2026-12-23；未另行证实更早的独立公开版本。
- arXiv 投稿/版本日期：22 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.37043](https://arxiv.org/abs/2612.37043) · [全文](https://arxiv.org/html/2612.37043v1) · [DOI](https://doi.org/10.48550/arXiv.2612.37043)
- 代码/数据：数据/代码：https://doi.org/10.5281/zenodo.24295747
- 收录方向：短线

## 一句话结论

多等级专业评分中，Judge 对人工标为零分的条目可能系统性过度给分。

## 核心方法（原文）

针对巴西 21 份监管影响评估、50 个评价标准，用五种语言模型给分，与人类评价对比，并在七份样本上有三名人评者作参照。重点检查零到非零和非零到零的方向性错误。

## 关键实验结果与验证口径（原文）

人工参照为零的 558 条中，模型给非零的比例约 52.9–76.5%；反方向 492 条中仅 0.2–7.9%。

## 证据质量与局限

人评者之间亦有差异，完整样本主要依赖单参照；零分定义来自该监管 rubric，不能把该范围外推为普遍漏判率。

## 可复用设计 / 验证下一步（分析建议）

将每项规则标为符合/不符合/证据不足，保留未经汇总的评分，按人工不符合→Judge 符合的方向分型报告假阴性；独立评价人类一致性。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
