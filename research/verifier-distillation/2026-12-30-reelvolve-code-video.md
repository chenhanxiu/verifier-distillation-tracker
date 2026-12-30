# Reelvolve: Recursively Self-Evolving Code-Video Agents

- 作者：Lei, Merrick; Zhang, Yujia; Ji, Longbin; Wang, Kaifei; Li, Xiaodi; Wang, Le; Liu, Quande; Chen, Xi
- arXiv ID：2612.45391
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.45391>
- DOI：<https://doi.org/10.48550/arXiv.2612.45391>
- 代码 / 数据 / 项目：<https://reelvolve.github.io/>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 1 — Agent Evaluation / RSI

## 一句话结论

通过生成实验反馈演化工具、指令和工作流，而非仅调整单次提示。

## 真正新增的内容与核心方法（原文）

层级 program evolution space 根据代码–视频控制偏差选择指令、工具或工作流修改粒度，保留验证过的程序和知识，并提出 CVRSI-Bench。

## 实验结果（原文报告）

MiniMax H3 / Seedance 2.5 初始 agent 相对总体分数分别提升 7.1%/6.0%，时空控制与视频质量均有改善。

## 证据质量与局限（分析）

视频评分依赖特定生成模型与基准，仍需留出场景和评判标准审计；不应外推为一般 agent 改进。

## 最接近的相关工作或比较基线

固定 code-video pipeline、harness self-evolution。

## 可复用设计 / 可验证下一步（分析建议）

对不同修改粒度分别测候选收益和成本，冻结已通过验证的程序及其依赖版本。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
