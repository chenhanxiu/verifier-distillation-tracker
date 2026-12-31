# Recalibrated Routing for LLM Judges: Optimizing Classification Metrics On A Budget

- 作者：Vu, Viet；Lei, Lihua；Zhao, Zhenyu；Luo, Xiaoman；Huang, Sui
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.49041 （arXiv:2612.49041v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

以目标 precision/recall/F 指标而非离线代理分数直接优化 judge 路由，并复用返回结果做校准。

## 新增内容与核心方法（原文）

交叉拟合 conditional probability，混合整数线性规划在调用预算下选路由和阈值；返回预测后再校准，不增加模型调用次数；理论给出估计误差与遗憾界。

## 可核实实验结果（原文报告）

企业视觉安全筛查40次拆分、预算B=5.5、20种call plan，Table1中6标签 render-only F1 83.83 对 raw65.14，CLIP render-only85.60 对66.80；多场景亦有提升。

## 证据质量与局限

单企业视觉任务、特定特征/预算，不证明开放 Agent judge 泛化；校准需标注且受分布漂移影响。

## 最接近的公开相关方向

RouteLLM、RouterBench、Avengers-Pro、成本敏感分类。

## 可复用设计或下一步实验（分析建议，并非论文结论）

把独立人工复核标注分拆训练/保留集，优先优化误拒/漏判适用的 Fβ；比较固定阈值、路由、返回后校准的 cost–recall/FPR 曲线。
