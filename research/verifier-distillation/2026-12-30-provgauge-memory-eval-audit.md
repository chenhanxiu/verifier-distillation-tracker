# Auditing RAG and Agent-Memory Evaluations with Measured Error Rates

- 作者：McInerney, Jason
- arXiv ID：2612.43880
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.43880>
- DOI：<https://doi.org/10.48550/arXiv.2612.43880>
- 代码 / 数据 / 项目：<https://github.com/ProvSight/ProvGauge>
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

把 RAG/记忆评测自身的 answer-key、Judge 与预算设计当量具来校准。

## 真正新增的内容与核心方法（原文）

ProvGauge 三模块：Regime 无文档可答性；Grader Audit 多 judge 和 key 检查；Lift 在相同 token 预算对比平铺检索。用 planted 效应/错误基准校准诊断。

## 实验结果（原文报告）

200 题对 10pp 植入收益检出 97–100%，错误等价 0.5%；30 植入错 key 全检出但真实 flags 至少一半假阳性。Mem0 LoCoMo 400 题等 evidence token +14–16pp，算入建记忆 token 则 flat 高 6–7pp。

## 证据质量与局限（分析）

受限于已知 planted 差异与 judge，真实 key flag 需人工；不同预算口径回答不同问题。

## 最接近的相关工作或比较基线

LoCoMo、ARES、RAG 量具审计。

## 可复用设计 / 可验证下一步（分析建议）

同样本独立复核 key，按固定 evidence 与端到端成本两种预算比较；记录原 judge 与人工翻转的证据。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
