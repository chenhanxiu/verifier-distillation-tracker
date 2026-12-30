# RealCodeBench: Bridging the Gap Between Coding Agent Benchmarks and Real-World Experience

- 作者：Ren, Mengjie; Mo, Guozhao; Li, Xingyu; Lou, Jie
- arXiv ID：2612.46964
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.46964>
- DOI：<https://doi.org/10.48550/arXiv.2612.46964>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

从真实贡献者-agent 会话重建多轮工程任务，用逐轮有效 scope 判分而非只验最终状态。

## 真正新增的内容与核心方法（原文）

100 个交互场景重建工程任务、演化需求、外部依赖与动态事件；每 turn 检查已披露且仍有效的需求，Lifecycle Score 计入中间失败，区分需求变更与真实回归。

## 实验结果（原文报告）

9 个 coding agent 中最佳 GPT-6.2 Sol 最终分均值 88.81/100，却仅 22% 场景满足全部要求。

## 证据质量与局限（分析）

作者标明 work in progress；场景复现质量、环境分布及评判可靠性仍需独立核验；最终分与生命周期分不是同一指标。

## 最接近的相关工作或比较基线

SWE-bench、scope-aware 多轮软件工程。

## 可复用设计 / 可验证下一步（分析建议）

建立逐轮 active requirements/状态快照，记录首次根因、传播、恢复和需求改动，不把旧需求重复扣分。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
