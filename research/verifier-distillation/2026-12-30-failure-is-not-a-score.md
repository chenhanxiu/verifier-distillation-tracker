# Failure Is Not a Score: When LLM-Agent Benchmarks Count Broken Runs

- 作者：Hossain, Md Sharif; Mahmud, Sheikh Faez; Rahman, Khondokar Radwanur; Nahiduzzaman, Md
- arXiv ID：2612.42603
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-26（UTC）
- 版本：v1，2026-12-26（UTC）
- 原文：<https://arxiv.org/abs/2612.42603>
- DOI：<https://doi.org/10.48550/arXiv.2612.42603>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

评分前必须确认执行有效；基础设施失败不应被混入模型能力/安全分母。

## 真正新增的内容与核心方法（原文）

检查 AgentDojo ToolFilter 和日志、定位 serving tool definitions 丢失和过滤询问残留，两缺陷受控修复；对 6 harness 注入 provider 故障，分别报告暴露/有效运行。

## 实验结果（原文报告）

12 endpoint 原设 benign utility 下降 44–100pp；两模型修复后从 6→66、5→58/97 任务；140 未解决故障条件中 85 仍产生误导分数。

## 证据质量与局限（分析）

安全 benchmark 的具体故障不保证其他任务同样发生；故障注入分布是实验设置。

## 最接近的相关工作或比较基线

AgentDojo、AgentDyn、harness fault injection。

## 可复用设计 / 可验证下一步（分析建议）

在 scorer 前引入独立 valid/invalid/unknown run gate，记录缺失工具回执与重试，分母区分执行失败与评测失败。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
