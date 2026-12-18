# Beyond Fixed Rubrics: An LLM-Written Per-Problem Verifier for Math Diagrams

- 收录方向：短线
- 作者：Shahrzad Esmat, Sriram Chakaravarthy, Sanyukta Tuti, Aryan Mistry, Kiran Byadarhaly, Ali Jannesari, Harish Kashyap
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 14:35:06 UTC（arXiv submission history）
- arXiv ID：2612.28801；DOI：10.48550/arXiv.2612.28801
- 原始论文：https://arxiv.org/abs/2612.28801（v1：https://arxiv.org/abs/2612.28801v1）
- 代码/数据：未核实独立代码链接。
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
生成检查描述不等于写对执行检查；按错误类型做变异测试可揭示 verifier 漏检。

## 核心方法
每题生成正确性质清单、逐项写代码，代码发现违规再让模型复核，只有双方判违规才拒绝；用 vacuity detection 找总通过检查，对正确图逐项注入一处错误，专家确认 58 个坏图。采用从 PDF 绘制命令抽取的结构记录。

## 原文实验结果
225 道题；462 条生成性质仅 5 条被专家认定错误，但只有 27% 的代码真正检查其描述性质，约 1/8 检查恒通过；对坏图召回 57% 对 DiagramIR 28%，好图误拒 20% 对 40%。

## 证据质量与局限
单来源学校几何题、结构解析有信息损失、错误变异覆盖有限；不是完整对话或自然数值核验的效果，AND 规则可能牺牲召回。

## 可验证的下一步（分析建议，不是原文结论）
对每条金额或事实约束编写最小成对反例及通过例，分别测规则覆盖、执行准确性和 judge 复核前后 recall/FPR；对恒通过/证据不可读单独标记。
