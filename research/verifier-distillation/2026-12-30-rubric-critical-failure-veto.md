# When rubric scores hide critical failures in human-AI evaluation

- 作者：Duong, Thanh Tai; Le, Tran Duc
- arXiv ID：2612.43295
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.43295>
- DOI：<https://doi.org/10.48550/arXiv.2612.43295>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

聚合规则可能抵消关键错误；区分错判 criterion 与总分补偿。

## 真正新增的内容与核心方法（原文）

用 CollabSkill 及 HumanAgencyBench 的同一 criteria 分数重算连续 Soft-Veto/硬 cutoff；模拟 grading noise，比较平均人分与多数违例扣分。

## 实验结果（原文报告）

227 留出提交 14 个 correctness<60 仍过 70，软硬 veto 均拦下；540 任务中 457 平均分不同于多数违例扣分，一项边界违例四自动 judge 全漏而所有人工识别。

## 证据质量与局限（分析）

原 benchmark criterion 自身可能错，噪声模拟不代表真实 Judge 误差；硬门/软门需按业务损失设置。

## 最接近的相关工作或比较基线

加权 rubric、关键错误 veto、HumanAgencyBench。

## 可复用设计 / 可验证下一步（分析建议）

保存 atomic criteria 和 evidence，固定分值只变聚合规则，比较错放错拒；若面板共同漏判，转独立证据复查。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
