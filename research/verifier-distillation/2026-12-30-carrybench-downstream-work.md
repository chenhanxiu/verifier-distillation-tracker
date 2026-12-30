# Rethinking Maintainability Evaluation for Agent-Generated Code: A Multi-Role, Multi-Maintainer Framework

- 作者：Chi, Mo; Chen, Aochuan; Zi, Chenyi; Wang, Peisong; Wang, Zhitao; Cao, Luyang; Zhou, Jun; Wang, Long; Li, Jia
- arXiv ID：2612.45894
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.45894>
- DOI：<https://doi.org/10.48550/arXiv.2612.45894>
- 代码 / 数据 / 项目：<https://github.com/IcohM/CarryBench>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

用固定下游维护者和不同维护工种测量上游产物对下一任务的实际成本。

## 真正新增的内容与核心方法（原文）

CarryBench 9 生产者、13 repo case、Python/Go/Rust/C++；冻结生成物，三维护角色分别做行为分析、复用新功能和黑盒测试，三固定维护者 profile；与静态 modularity 对照。

## 实验结果（原文报告）

不同下游需求导致生产者排序不同；复用排序在维护者之间最一致，分析和测试一致性较弱；高状态内聚不必然对应更轻松的后续任务。

## 证据质量与局限（分析）

13 case 较小；下游任务耗时/得分依赖维护者配置，非普适 maintainability 单一真值。

## 最接近的相关工作或比较基线

SWE-bench、静态 maintainability 度量。

## 可复用设计 / 可验证下一步（分析建议）

交叉 producer×固定 downstream worker；同一后续任务在正确与问题产物上回放，分离继承影响与下游自身失败。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
