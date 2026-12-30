# SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models

- 作者：Zidan Zhu
- arXiv ID：2612.46406
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.46406>
- DOI：<https://doi.org/10.48550/arXiv.2612.46406>
- 代码 / 数据 / 项目：<https://github.com/UAIRI/SPOF-Bench>；<https://spof-bench.uairi.org>；<https://doi.org/10.5281/zenodo.25221039>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

为跨期企业风险分析引入可确定性重放的隐藏依赖图，并按相同信息预算比较 agent。

## 真正新增的内容与核心方法（原文）

隐藏 2–3 跳供应商图，依赖降级与中期重连；keyed state fork、14 个反捷径检查与离线估值；十工具 LLM、十一 single-pass model 与 Bayesian filter 匹配 probe 预算。

## 实验结果（原文报告）

64 配对世界，三 frontier 模型 trap selectivity 56.7–57.9pp 相近但净财富差 218.8k 模拟 USD；Bayesian filter 胜 rule heuristic 及 9/11 System-1。

## 证据质量与局限（分析）

合成承保环境/估值模型不是实际财务风险结果；模拟币值不代表真实收益。

## 最接近的相关工作或比较基线

企业风险 benchmark、匹配预算评估。

## 可复用设计 / 可验证下一步（分析建议）

给跨期岗位任务建立冻结状态分支、独立风险控制与业务结果两类指标，并区分 belief 校准与行动控制错误。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
