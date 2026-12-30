# Certify What You Do Not Measure: Audited Drift Certificates for Prompt-Editing Agents

- 作者：Akhauri, Shivam
- arXiv ID：2612.46720
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.46720>
- DOI：<https://doi.org/10.48550/arXiv.2612.46720>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 1 — Agent Evaluation / RSI

## 一句话结论

通过隐蔽随机审计监控自改提示词在未常测分布上的漂移。

## 真正新增的内容与核心方法（原文）

随机选择 agent 看不到的编辑运行昂贵 target checks，仅把审计结果输入 Adaptive Conformal Inference；针对未审计编辑提供漏界频率上界。

## 实验结果（原文报告）

Qwen2.5-3B 十次注册实验中，仅由 clean article 漂移拟合的界漏掉注入文章变化 24.6%；审计证书未审计编辑漏界 7.0%。相同审计下固定 margin 多数运行界更紧。

## 证据质量与局限（分析）

理论界偏松，只有提示词和 scripted 架构编辑实证，非任意自主代码编辑；随机审计独立性是必要条件。

## 最接近的相关工作或比较基线

ACI、固定 margin 回归门控。

## 可复用设计 / 可验证下一步（分析建议）

对候选修复隐藏随机保留的困难子集，只用真正独立审计结果校准拒收边界。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
