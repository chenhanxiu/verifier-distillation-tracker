# Evaluating Process Rules for AI Coding Agents: A Three-Layer Framework for Compliance, Transfer, and Judge Reliability

- 收录方向：短线
- 作者：Jianhe Li
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 05:27:49 UTC（arXiv submission history）
- arXiv ID：2612.27948；DOI：10.48550/arXiv.2612.27948
- 原始论文：https://arxiv.org/abs/2612.27948（v1：https://arxiv.org/abs/2612.27948v1）
- 代码/数据：https://osf.io/5grnt；https://osf.io/bc5fd；https://github.com/energix-ai/agent-rule-eval（仅描述页，代码尚待公开）
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
原始事件修复后的合规性不代表迁移，且 judge 合规结论本身需要执行证据审计。

## 核心方法
四条由原始错误构造的规则，每条配原始、近邻、远邻保留事件（规则编写前封存）；两个预注册研究重新运行，同一规则比较合规、迁移、judge 可靠性三层，增加 kernel trace 审计。

## 原文实验结果
原始事件违规 6/6→0/6、5/6→0/6，但远邻任务仍 6/6；人–judge 对小量审计 OpenAI runs κ=1.0，Claude 的 89 个 judge 合规记录中发现 6 个未解决的 judge/kernel 不一致。

## 证据质量与局限
只有一个 vendor 和任务对进入主要分析，注册主假设因任务可解性混杂未成立；6 个差异未解决，不是漏判率，代码和任务未开放。

## 可验证的下一步（分析建议，不是原文结论）
固定已确认错误、同类型未见错误及困难负例分层，分别统计规则/证据增强后的召回、误报、不可评与真实任务通过；对 judge 不命中从原始记录抽盲样复审。
