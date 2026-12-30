# SEAMS: Harness Self-Evolution with Adaptive Modification Scope

- 作者：Weng, Xiaoyang; Ji, Baibei; Li, Juntao
- arXiv ID：2612.44407
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.44407>
- DOI：<https://doi.org/10.48550/arXiv.2612.44407>
- 代码 / 数据 / 项目：<https://github.com/7Spike35/SEAMS>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 1 — Agent Evaluation / RSI

## 一句话结论

修改范围本身也是 RSI 的可学习决策。

## 真正新增的内容与核心方法（原文）

SEAMS 先把 harness 分解为原子可编辑部件，独立探测初始修改范围，再按执行反馈、修复需求冻结或解冻部件；选中检查点在未参与优化的任务上测试。

## 实验结果（原文报告）

三 backbone 的 Terminal-Bench 2.1 Pass@1 比最强基线高 3.37–4.49pp；30 条留出任务上 Qwen3.5、DeepSeek 分别高 3.33、6.67pp；SWE-bench Verified 无适配迁移仍领先。

## 证据质量与局限（分析）

主表在全部 89 道 Terminal-Bench 任务上选 checkpoint，不能视作留出成绩；独立 split 和跨 benchmark 才是泛化证据。

## 最接近的相关工作或比较基线

Automatic Harness Evolution (AHE)、Codex、OpenCode。

## 可复用设计 / 可验证下一步（分析建议）

将可改组件列入白名单，记录每次解冻的失败证据，并用冻结的回归集验收修改。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
