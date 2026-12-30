# AgentEDA-Bench: Evaluating the Professional Knowledge and Reasoning of AI Agents in Chip Design

- 作者：Geng, Hejia; Gu, Yimin; Cai, Congxing; Luo, Roger
- arXiv ID：2612.44003
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.44003>
- DOI：<https://doi.org/10.48550/arXiv.2612.44003>
- 代码 / 数据 / 项目：<https://huggingface.co/datasets/hhhhhhejia/AgentEDA-Bench>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

数字设计专业评测把正确逻辑、时序、面积和隐藏参数配置分开。

## 真正新增的内容与核心方法（原文）

140 硬件/EDA 任务、8 系统，电路可执行检查、多配置隐藏测试以及时序/面积门槛；对运行日志的知识判断与客观失败分开。

## 实验结果（原文报告）

各系统 19–117 道通过；4 系统在 14 生成器 181 隐藏配置逻辑全正确，加入时序面积限制后分别仅 11、11、11、4 个合格。总体接近的模型在 40 题判决不同。

## 证据质量与局限（分析）

100 题按前期难度结果选取，可能有选择偏差，作者单列；日志归因不是因果。

## 最接近的相关工作或比较基线

EDA agent benchmark、功能与非功能测试。

## 可复用设计 / 可验证下一步（分析建议）

将领域知识、交付物可执行性、不同隐藏配置、非功能硬约束分层验收。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
