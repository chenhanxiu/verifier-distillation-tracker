# Spatial-RSI: Recursive Harness Evolution for Agentic Spatial Reasoning

- 作者：Ge, Yi; Lin, Junru; Luo, Yinyi; Li, Xirui; Su, Zhaolong; Huang, Jia-Bin; Huang, Heng
- arXiv ID：2612.42406
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-25（UTC）
- 版本：v1，2026-12-25（UTC）
- 原文：<https://arxiv.org/abs/2612.42406>
- DOI：<https://doi.org/10.48550/arXiv.2612.42406>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 1 — Agent Evaluation / RSI

## 一句话结论

利用可计算几何真值把空间推理工具进化变成可验证假设。

## 真正新增的内容与核心方法（原文）

固定模型，抽象空间问题、生成工作流修改假设，再由 SimSpace 构造可执行场景计算答案；通过测试的结构累积进入 harness，继续后续迭代。

## 实验结果（原文报告）

Gemma-4-31B 在 9 个空间推理 benchmark、4 类领域平均提高 16.4 点，较最强空间 agent 高 5.1 点；报告跨 backbone 验证。

## 证据质量与局限（分析）

模拟几何和真实视觉推断的分布差异仍在；未核实完整代码发布，不能据此推断开放任务同样受益。

## 最接近的相关工作或比较基线

固定感知工具编排、RSIBench。

## 可复用设计 / 可验证下一步（分析建议）

在有确定性真值的任务族建立最小可执行验证器，开发场景与真实评测环境彻底隔离。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
