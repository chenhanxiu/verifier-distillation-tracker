# What Must an Agent Remember to Revise Unfinished Work? Separating Information Access from Execution Defaults

- 作者：Wang, Zixing; Gao, Xiang; Cai, Bingxin; Zhang, Yibo; Shu, Rui; Xu, Tiancheng; Wang, Haodong; Wang, Haoyu; Gong, Chunye
- arXiv ID：2612.44239
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.44239>
- DOI：<https://doi.org/10.48550/arXiv.2612.44239>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

把同一模型响应分别套用到当前和计划文件，拆开记忆能力与执行器默认行为。

## 真正新增的内容与核心方法（原文）

InterruptOffice 从 48 个表格和演示文件构造 192 次未完成任务修改；固定保存响应，仅换起始文件，验收最终交付；另介入 preview 与计算图/说明以分离数据可见性。

## 实验结果（原文报告）

当前文件 Gemma-4-E4B 比 E2B 低 4.7pp，计划文件高 18.2pp；72 个需要规则的修改，Qwen4 preview 仅正确 12，加计算图/指令后 72/72。

## 证据质量与局限（分析）

特定文档类型和有限任务；实验中的 planned state 是人为控制，不代表现实用户总有完整计划。

## 最接近的相关工作或比较基线

Office suite agent benchmark、长程记忆评估。

## 可复用设计 / 可验证下一步（分析建议）

对相同响应保存执行前状态、计划状态和真实状态；区分模型遗漏、执行器补齐和被继承的错误。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
