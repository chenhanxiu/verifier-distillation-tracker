# How Much of Agent-Benchmark Progress Is Certifiable?

- 作者：Ayan Chatterjee
- 首次公开日期（arXiv 公告日）：2026-12-23；未另行证实此前独立公开版本。
- arXiv 投稿/版本日期：22 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.36344](https://arxiv.org/abs/2612.36344) · [全文](https://arxiv.org/html/2612.36344v1) · [DOI](https://doi.org/10.48550/arXiv.2612.36344)
- 代码/数据：https://github.com/ChatterjeeAyan/certifiable-agent-progress
- 收录方向：主线 1 — Agent Evaluation 的 RSI（评测驱动闭环）

## 一句话结论

用选择预算和独立环境数约束可声称的 Agent 改进，防止反复拿同一 benchmark 选系统造成虚高。

## 真正新增的内容与核心方法（原文）

作者把适应性选型表示为 b bits 的选择代价，以 product e-value 对任务内和跨环境的提升作可认证推断；证明在特定损失上界、置信度下需要的最小增益与 b/n（n 为环境数）有关。

## 关键实验结果与验证口径（原文）

SWE-bench Verified 的历史最优提升74.8pp；任务内在15 bits 选择预算下仍可证61.9pp，100 bits 下35.3pp；12个仓库不足以支持许多跨仓库结论。Multilingual 41仓库，25pp 以上的11/91模型对可证；预注册 ALFWorld 72场景大收益22–32pp 的六次试验均认证且在封存场景保持，近10pp未认证，未达到7/9预注册目标。

## 证据质量与局限

统计认证依赖环境独立性、损失界与选择预算定义；无法观测完整开发选型历史时需保守估计。作者明确报告预注册未达目标；认证不足不是证明没有改进。

## 最接近的相关工作

SWE-bench、ALFWorld、适应数据分析与 e-values；新增区分同环境新任务和新环境的选择校正。

## 可复用设计 / 验证下一步（分析建议）

版本迭代记录候选数与评测复用次数，固定独立业务环境簇；小幅提升若经选择校正后不可认证，不以总平均直接上线。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
