# PCBA-Bench: Can Language-Model Agents Design Circuit Boards That Work?

- 作者：Geng, Hejia; Chen, Jim; Cai, Congxing; Luo, Roger
- arXiv ID：2612.43456
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.43456>
- DOI：<https://doi.org/10.48550/arXiv.2612.43456>
- 代码 / 数据 / 项目：<https://huggingface.co/datasets/hhhhhhejia/PCBA-Bench>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

电路板设计不仅要自测，还要独立检验同一错误假设是否同时污染设计和测试。

## 真正新增的内容与核心方法（原文）

100 个根据观察表现选择的挑战板卡任务，四 agent 各一 run，交付文件需满足全部 executable grader；对失败做决策原则和自测同假设归因。

## 实验结果（原文报告）

四 agent 通过 74、70、56、25 题；50 个涉及电路原则的错误决策中 46 个同 run 其他位置已陈述/使用原则；带标签且自测通过的 148 失败检查中 118 个自测共享错误假设。

## 证据质量与局限（分析）

样本按难度筛选、每题单次，不宜估一般成功率/随机稳定性；归因标签不是反事实真值。

## 最接近的相关工作或比较基线

AgentEDA-Bench、硬件设计验证。

## 可复用设计 / 可验证下一步（分析建议）

让独立领域专家/仿真器检查边界条件；同一 agent 写的测试不可作为唯一验收标准。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
