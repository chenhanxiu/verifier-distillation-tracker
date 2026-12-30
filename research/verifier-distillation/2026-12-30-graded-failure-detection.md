# How Good Must a Detector Be? Graded Failure Detection for LLM Multi-Agent Systems

- 作者：Rashid, Sami; Iftee, Md Akil Raihan; Rahman, AKM Mahbubur; Mistry, Sajib
- arXiv ID：2612.42216
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-25（UTC）
- 版本：v1，2026-12-25（UTC）
- 原文：<https://arxiv.org/abs/2612.42216>
- DOI：<https://doi.org/10.48550/arXiv.2612.42216>
- 代码 / 数据 / 项目：<https://github.com/sami-rashid/graded-failure-detection>
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

错误检测的价值由漏检与误报、干预措施以及传播拓扑共同决定。

## 真正新增的内容与核心方法（原文）

分别控制 detector completeness/accuracy，推导单消息干预 help-harm 条件，考虑错误相关性、传播范围与拓扑、monitor 放置；在多个拓扑、任务及 agent 模型验证预测。

## 实验结果（原文报告）

原文报告预测可泛化到未见任务、真实 detector 和第二 agent model；高召回但错误告警多/相关仍可能使终态更差。

## 证据质量与局限（分析）

结构化多 agent 任务和植入故障不同于真实长程单 agent；预测依赖拓扑和干预基率。

## 最接近的相关工作或比较基线

Who&When、错误传播及多 Agent monitoring。

## 可复用设计 / 可验证下一步（分析建议）

先构造检测器精确率×召回率网格，再对相同源错误做不干预/修复/误拦对照，观察终态净收益。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
