# Beyond Initial Skills: Contrast-Guided Skill Evolution for Robust Learning in LLM Agents

- 作者：Yizhong Zhang, Haotian Zhang, Ao Yu, Zhenya Huang, Qi Liu, Shijin Wang
- 首次公开日期（arXiv 公告日）：2026-12-23；未另行证实此前独立公开版本。
- arXiv 投稿/版本日期：22 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.36903](https://arxiv.org/abs/2612.36903) · [全文](https://arxiv.org/html/2612.36903v1) · [DOI](https://doi.org/10.48550/arXiv.2612.36903)
- 代码/数据：https://anonymous.4open.science/r/Skill-CoE-2737
- 收录方向：主线 1 — Agent Evaluation 的 RSI（评测驱动闭环）

## 一句话结论

初始技能会造成演化路径依赖；并行试验修订与重构两种候选，并以同任务对照选取互补经验。

## 真正新增的内容与核心方法（原文）

Skill-CoE 从一批交互经验同时生成基于原技能的修订版和从经验重构的新技能，以当前技能为固定参考，使用同任务执行结果构建偏好比较，重组有效步骤，防止原技能有用经验被覆盖。

## 关键实验结果与验证口径（原文）

在 ALFWorld、AppWorld、ScienceWorld、SpreadsheetBench 上以不同初始技能和三次重复试验比较；表1报告在无预置技能条件下的成功率、目标完成度、行动数；原文报告 Skill-CoE 在各初始条件下更稳定，最终测试优于比较方法。静态基线的 ALFWorld SR 为 67.16%、SpreadsheetBench SR 为 53.93%。

## 证据质量与局限

性能比较依赖环境反馈和有限重复；候选在训练任务上评估，最终测试才用于外推，不能推断整套技能跨领域可复用；匿名仓库可用性未额外验证。

## 最接近的相关工作

Agent Workflow Memory、ReasoningBank、Reflexion；与单方向技能修订不同，本方法把重构和保留作为并行候选。

## 可复用设计 / 验证下一步（分析建议）

固定一批失败和成功样本，设置原技能、修订、重构、合并四组，同预算对比后在保留集记录正向翻转及负向翻转。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
