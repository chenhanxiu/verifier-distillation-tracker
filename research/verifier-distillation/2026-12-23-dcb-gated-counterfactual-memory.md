# A Lesson Is a Hypothesis: Gated Counterfactual Memory for Co-Evolving LLM Game Agents

- 作者：Guokai Chen, Haoran Li, Annan Li, Dou Shen, Xiaomin Yuan, Jinhui Ren
- 首次公开日期（arXiv 公告日）：2026-12-23；未另行证实此前独立公开版本。
- arXiv 投稿/版本日期：22 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.36782](https://arxiv.org/abs/2612.36782) · [全文](https://arxiv.org/html/2612.36782v1) · [DOI](https://doi.org/10.48550/arXiv.2612.36782)
- 代码/数据：原文可读部分未核实公开实现或数据链接。
- 收录方向：主线 1 — Agent Evaluation 的 RSI（评测驱动闭环）

## 一句话结论

把经验反思视为可证伪假设，而不是见到失败就保存文字教训。

## 真正新增的内容与核心方法（原文）

DCB 通过不依赖 LLM 的反事实重模拟定位高代价决策，把每条教训编译为实际代码补丁；再以删除该教训、使用相同提示和随机种子的重写作为匹配对照，估计教训额外贡献。使用多重检验校正（同族 BH、单条 Bonferroni），保留证实、争议、反面教训等状态。

## 关键实验结果与验证口径（原文）

Goofspiel-4、Liars’ Dice、掼蛋三类博弈；论文报告 Liars’ Dice 最佳程序得分有显著提升，掼蛋主线策略打败十个竞赛机器人，Botzone 排名第七（§4）；表1明确逐教训匹配消融与多重检验。

## 证据质量与局限

游戏环境可确定性重演，适用性优先于开放世界任务；排名非独立通用 held-out benchmark，代码未核实公开。共演化对手和策略也会变化，需要关注对照公平性。

## 最接近的相关工作

Causal Agent Replay、GEPA、ShinkaEvolve、MERIT、Reflexion；其区别是单条教训级别的匹配消融和可编译实现。

## 可复用设计 / 验证下一步（分析建议）

对失败归因提出具体修复假设，给定同一轨迹/环境状态复跑含教训与不含教训的补丁；未显著提高的经验保持待验证而非写入必用规则。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
