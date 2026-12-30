# Cadence: bounded two-tempo recursive self-improvement in language-model agents

- 作者：Wang, Feifan
- arXiv ID：2612.46053
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.46053>
- DOI：<https://doi.org/10.48550/arXiv.2612.46053>
- 代码 / 数据 / 项目：<https://github.com/woodywff/cadence>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 1 — Agent Evaluation / RSI

## 一句话结论

把单局技能验收与跨局持久 playbook 晋级分成不同速度的闭环。

## 真正新增的内容与核心方法（原文）

在 Minecraft 单局内动作代码通过程序谓词才进入临时技能库；跨局 coach 读 trace 编辑版本化 playbook（目标、策略、菜单、规划器），与未改变 incumbent 在相同 promotion world 对照，严格胜出才晋级。考试、seed、晋级规则不在可编辑范围。

## 实验结果（原文报告）

6 个技术树里程碑、8 局计划评测，选中 playbook 平均 4.88，高于初始 4.00 和 Voyager 式 3.50；不可分析运行记零。

## 证据质量与局限（分析）

小样本单一游戏，无法确证跨领域；需要留出世界和更多种子复验。

## 最接近的相关工作或比较基线

Voyager、持续技能库与 harness evolution。

## 可复用设计 / 可验证下一步（分析建议）

以版本化评分器、候选和 incumbent 同 seed 比较；episode-local skill 与持久策略分别验收。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
