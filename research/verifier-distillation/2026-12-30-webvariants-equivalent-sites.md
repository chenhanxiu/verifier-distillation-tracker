# Same Website, Different Implementations: Rethinking Robustness of Web Agents

- 作者：Kang, Dongjin; Kim, Gunhee
- arXiv ID：2612.43324
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.43324>
- DOI：<https://doi.org/10.48550/arXiv.2612.43324>
- 代码 / 数据 / 项目：<https://github.com/1eastar/WebVariants>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 3 — Personal / Mobile / 长程 Agent Benchmark

## 一句话结论

同一功能的不同网站实现可严重改变 agent 表现，应将实现变体作为受控因子。

## 真正新增的内容与核心方法（原文）

WebVariants 9 网站×5 实现、228 共用任务=1140 任务/环境实例；对比文本和截图 observation，功能相同而 DOM/视觉/文本不同。区分终态已完成但未正确结束。

## 实验结果（原文报告）

跨实现最多 50% 成对排名反转；同预算多实现训练增强未见网站鲁棒性，任务覆盖更重要。

## 证据质量与局限（分析）

控制等价功能但并非真实全网分布；某些变化可能同时影响任务成本，不可简单归因于感知。

## 最接近的相关工作或比较基线

WebArena、BrowserGym、跨网站泛化。

## 可复用设计 / 可验证下一步（分析建议）

在相同目标/真值下制作合法等价环境变体，报告跨变体方差和完成后停止错误。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
