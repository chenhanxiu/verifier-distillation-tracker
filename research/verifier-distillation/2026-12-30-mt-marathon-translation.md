# MT-Marathon: Towards Benchmarking Long-Horizon Agentic Translation

- 作者：Wu, Minghao; Wang, Weixuan; Fan, Yuchun; Li, Jiangnan; Gao, Ruize; Tang, Jialong; Wei, Haoran; Birch, Alexandra; Yang, Baosong
- arXiv ID：2612.44844
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.44844>
- DOI：<https://doi.org/10.48550/arXiv.2612.44844>
- 代码 / 数据 / 项目：<https://github.com/Qwen-Multilingual/mt-marathon>；<https://qwen-multilingual.github.io/mt-marathon/>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

专业翻译应验收跨文档、跨修订整套客户交付，不能只看句级质量。

## 真正新增的内容与核心方法（原文）

60 客户 assignment、5 领域、中英双向，按真实源文档和客户 brief 制定 rubric，自动检查与双语专家共同校验；两 harness 17 模型评测。

## 实验结果（原文报告）

最佳模型平均 rubric 通过 92.7%，整套全部通过仅 10.8%；分析发现很多问题来自初稿，复审偏形式、漏译/误译未解决。

## 证据质量与局限（分析）

领域语言对受限；rubric 是否覆盖所有合法译法仍依赖专家，严格交付率不能与普通 BLEU 直接比较。

## 最接近的相关工作或比较基线

文档级 MT、专业翻译质量评价。

## 可复用设计 / 可验证下一步（分析建议）

把初稿错误、复核未发现与修订新引入错误分别记录，并按客户有效约束验收，而非重复惩罚同一错译。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
