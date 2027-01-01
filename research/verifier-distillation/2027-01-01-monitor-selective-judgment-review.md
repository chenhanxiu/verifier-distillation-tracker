# Continuous Oversight, Selective Deliberation: Event-Triggered Metareasoning for Judgment Revision

- 作者：Zhang, Yuchen；Hong, Yixiang
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.49322 （arXiv:2612.49322v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

是否复判应估计净纠错收益，因为强 Judge 也可能将正确初判改错。

## 新增内容与核心方法（原文）

MONITOR 用配对初判/复判真值训练轻量增益 predictor，预测 review 纠错减破坏的期望，依据预判前可用特征在固定预算内选样；统一初判、复判、fallback、调用量比较随机和 router。

## 可核实结果（原文报告）

20%复判下 RAGTruth accuracy 87.50% vs 随机79.25%、router80.62%；HaluEval 98.00% vs 94.28%、94.40%。模型在训练 outcomes 拟合并冻结。

## 证据质量与局限

任务主要幻觉/文本判别，有配对标注前提；新业务轨迹或不同 reviewer 需重校，不能假设每例复判有益。

## 最接近的公开相关工作

FrugalGPT、RouteLLM、budgeted selective review。

## 可复用设计或下一步实验（分析建议，非论文结论）

记录初判正确→复判错、初判错→复判正确两类收益，分层盲标训练 routing，固定预算测试净纠错率。
