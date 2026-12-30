# Learning to Verify: A Counterfactual-Guided Dual-Loop Agent Framework for Multimodal Hallucination Mitigation

- 作者：Tian, Yuanhe; Li, Xian; Song, Yan
- arXiv ID：2612.46054
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.46054>
- DOI：<https://doi.org/10.48550/arXiv.2612.46054>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 2 — 生成式、过程与分布式 Verifier

## 一句话结论

以反事实纠正判错为目标进化 verifier rubric，并用独立回放筛选。

## 真正新增的内容与核心方法（原文）

内环生成–视觉证据验证–修订，直到通过或返回不确定；外环用参考答案定位可能的误收/误拒，干预候选判决观察最终答案变化，改 criteria 后用不参与修订的 200 张留出图回放（800 refinement、1000 总图）。

## 实验结果（原文报告）

Qwen3.5 与 Ministral 共四 backbone，POPE 六设置（准确率/F1）与 CHAIR（caption/object 幻觉率）所有报告指标相较 base 改善，且 full L2V 优于初始规则内环；ablation 支持反事实归因和留出回放。

## 证据质量与局限（分析）

依据图像与参考答案，未针对工具轨迹；若参考有缺漏会误判有效纠正，不能以此证明通用校准。

## 最接近的相关工作或比较基线

生成式 visual verifier、verify–repair loop。

## 可复用设计 / 可验证下一步（分析建议）

固定 actor trace，仅反事实替换 verifier verdict，测最终任务效果与 false reject；保留独立 criteria acceptance 集。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
