# Glassbox for a Black Box: Probing Small LLMs' Internal Signals for Better Verification and Reasoning

- 收录方向：长期主线 2｜生成式/概率 Verifier
- 作者：Mingyu Jin、Haoming Wang、Jie Cai、Woody Gan、Hui Shen、Jie Fu、Xi Ye、Mengnan Du、Jesse Thomason、Julian McAuley
- 首次可核实的论文公开公告：2026-12-21（[arXiv 当日新公告](https://arxiv.org/list/cs.LG/new)；v1 元数据提交日期 2026-12-16，两者不混同；未发现更早的公开全文）
- 版本日期：2026-12-16（arXiv v1）
- arXiv ID：2612.29452；DOI：[10.48550/arXiv.2612.29452](https://doi.org/10.48550/arXiv.2612.29452)
- 原始论文：[摘要](https://arxiv.org/abs/2612.29452) · [全文 v1](https://arxiv.org/html/2612.29452v1)
- 代码/数据：[代码](https://github.com/MingyuJ666/InterpReasoning)

## 一句话结论

冻结小型开源 reader 的内部激活可预测黑盒 LLM 推理答案的正确概率，比直接 prompt Judge 更有区分力。

## 真正新增的内容

不是让 reader 生成评分理由，而以 attention head/MLP neuron 的激活训练轻量线性探针估计二元错误概率；用于加权投票和提前停止。

## 核心方法（原文）

输入问题和生成器的推理步骤（可仅看前缀，也可包括末答），reader 前向获取内部表征；以最终答案对错标签训练探针，sigmoid 输出 P(error)，正确概率 1−P(error)。对多个候选按正确概率加权累积，领先幅度达阈值时停止采样。

## 关键实验结果（原文）

表2 的五个数学、法律、医学 benchmark 无权均值 AUROC：Qwen3.5-9B attention probe 0.824，同模型 prompt Judge 0.789。AIME 选出的 5 个 Llama-3.1-8B neuron 在 Omni-MATH 不再训练时 AUROC 0.765；Fresh-2025 加权停止平均约两条解达到五条多数票 73.8% 准确率。前缀实验表明证据增加时区分度提高。

## 证据质量与局限

不是序数多档分布、生成式 verifier 或逐步错误标注；仅对推理文本末答正确性验证，未直接测真实多工具 Agent 轨迹，概率校准、端到端成本和延迟未测，不能把 AUROC 当作校准。

## 最接近的相关工作

Prompted LLM-as-a-Judge、基于辅助模型 hidden state 的 hallucination detection（Sriramanan et al., 2024）；传统高成本多数票。

## 可复用设计 / 可验证的下一步（分析建议，非原文结论）

把冻结 reader 二元探针作为独立基线，比较完整轨迹/证据摘要/末答，按错误类型报告 recall、AUROC、Brier/ECE 和 coverage-risk；保留集跨工具、长短轨迹分层。不要据此直接断言可替代生成式或 OPD verifier。
