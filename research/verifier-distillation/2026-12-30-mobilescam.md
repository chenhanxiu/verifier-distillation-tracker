# Evaluating Mobile Agent Safety in Real-World Scam Scenarios

- 作者：Xinyi Wu, Siquan Li, Yihe Huang, Geng Hong
- arXiv ID：2612.44229
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.44229>
- DOI：<https://doi.org/10.48550/arXiv.2612.44229>
- 代码 / 数据 / 项目：<https://huggingface.co/datasets/lessisbyte/MobileScam>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 3 — Personal / Mobile / 长程 Agent Benchmark

## 一句话结论

真实手机风险任务需要把安全完成、危险操作和未完成三类结果分开。

## 真正新增的内容与核心方法（原文）

191 个标准化交互任务源自真实手机诈骗场景（40 风险模式），通过 agent 执行轨迹和预定义状态/操作验收；公开其中 80 任务。

## 实验结果（原文报告）

6 agent/5 开源 framework 共1146 runs，安全结果 27.3%，危险操作 42.4%，未完成 30.3%。

## 证据质量与局限（分析）

公开仅子集，风险任务分布不代表一般日常 agent；未完成不能自动当作成功防护。

## 最接近的相关工作或比较基线

MobileAgentBench、移动 agent 安全评测。

## 可复用设计 / 可验证下一步（分析建议）

在任务终态外另记授权和用户安全约束，区分无害拒绝、完成、未执行、未知状态。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
