# CSForge: Towards Autonomous Construction of Verifiable Environments for Computer Science Research Agents

- 作者：Shumin Wang, Yuexiang Xie, Xiaomeng Chu, Zhiqiang Wei, Ruohan Li, Yaliang Li, Yanyong Zhang
- 首次公开日期（arXiv 公告日）：2026-12-23；未另行证实更早的独立公开版本。
- arXiv 投稿/版本日期：21 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.35575](https://arxiv.org/abs/2612.35575) · [全文](https://arxiv.org/html/2612.35575v1) · [DOI](https://doi.org/10.48550/arXiv.2612.35575)
- 代码/数据：作者计划发布代码/数据，未确认当前可用。
- 收录方向：主线 4 — 职业/专业工作场景 benchmark

## 一句话结论

将真实科研论文转成可执行职业任务，需要对输入、评价器和基线做独立的自动/专家复核。

## 真正新增的内容与核心方法（原文）

从 16,962 篇计算机科学论文筛选可构造任务者。合成构建题目与环境，用迭代攻击/修复评估器避免伪通过，复现论文基线、检验评分重跑一致性和环境文件。按七个子领域采样评估。

## 关键实验结果与验证口径（原文）

6,667 篇（39.3%）通过筛选，抽样 280 篇中 243（86.8%）形成可执行环境、224（80%）通过专家质量审核；49 个分层任务对六个模型测试。初始文件缺失/违规被检查；与论文最强基线的差距仍大。

## 证据质量与局限

来源仅计算机科学，筛选会偏向有代码/指标的研究；专家复审样本有限；论文所设指标可能无法代表真正科研创新与复现质量。

## 最接近的相关工作

RE-Bench、ScienceAgentBench、MLAgentBench；增量是从论文规模化合成环境并验证 evaluator。

## 可复用设计 / 验证下一步（分析建议）

先定义科研任务覆盖矩阵（复现、改进、分析、审查），对每任务运行 oracle/对抗假解、复现原基线并重跑评分；统计构造漏斗和专家通过率。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
