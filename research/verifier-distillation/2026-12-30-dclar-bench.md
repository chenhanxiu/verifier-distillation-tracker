# When Requirements Leave Choices Open: How Coding Agents Ask, Assume, and Implement

- 作者：Kunyi Li, Long Wang, Sai Wu, Fangwen Mu, Xiu Tang, Jun Zhou
- arXiv ID：2612.46079
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.46079>
- DOI：<https://doi.org/10.48550/arXiv.2612.46079>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

未指定的 stakeholder 决策应按需求可见性、现有证据和错误后果评测，而不是只判代码碰巧正确。

## 真正新增的内容与核心方法（原文）

DClar-Bench 11 repo、50 feature tasks、95 决策，控制需求是否展示未决行为、repo 能否唯一解、错误严重度，追踪澄清、静默默认、最终实现。

## 实验结果（原文报告）

三模型同 OpenHands；仅 GLM-5.3-Flash 在已命名但未赋值条件恢复率 61.7%，其余模型×可见性 <40%；DeepSeek/GLM 澄清后 >94% 正确实现。

## 证据质量与局限（分析）

特定 feature 样本与模拟 stakeholder，不能推广到任意需求；隐含需求需区别于合理默认。

## 最接近的相关工作或比较基线

SWE-bench、用户澄清 benchmark。

## 可复用设计 / 可验证下一步（分析建议）

构建等价合法默认、必须澄清与明确需求三类题，对最终有效 scope 验收，不把没有唯一偏好的合法方案判错。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
