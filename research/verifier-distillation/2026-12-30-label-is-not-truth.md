# The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents

- 作者：Tomar, Ankur
- arXiv ID：2612.45506
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.45506>
- DOI：<https://doi.org/10.48550/arXiv.2612.45506>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

benchmark label 不能默认当作 Judge 真值，特别是终态正确与 SOP 合规不一致时。

## 真正新增的内容与核心方法（原文）

四公开 procedure benchmark 对全测试 runs 建人工标注；比较仅 SOP+轻指引、通用七规则 rubric、例子和组合；植入缺陷验证 Judge 严格度。

## 实验结果（原文报告）

采样 runs 中 benchmark 与人工不一致 23%；按 benchmark 调 Judge 得到 81% 对 benchmark、一致人工仅 76%。政策 SOP 中轻指引 τ² 90%；决策流程需例子（84%），同一例的人工校验标签相较原标签 87→89%。

## 证据质量与局限（分析）

人工 SOP 标签也并非普遍真值，流程规则与等价合法结果要分开；研究样本和业务 domain 限定。

## 最接近的相关工作或比较基线

Agent-as-a-Judge、SOP-Bench、τ²-bench。

## 可复用设计 / 可验证下一步（分析建议）

对疑似误拒以任务实际验收和 SOP 合规两套独立盲标，再看不同 Judge/rubric 的混淆矩阵。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
