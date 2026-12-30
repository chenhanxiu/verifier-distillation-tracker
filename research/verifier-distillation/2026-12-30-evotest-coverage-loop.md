# EVOTEST: Self-Evolving Agent for Test Suite Generation with Repository Context

- 作者：Liu, Shuai; Sun, Chang; Zhang, Xiaoyu; Fei, Ruite; Tian, Chenwei; Li, Tianlin; Sun, Weisong; Shen, Chao
- arXiv ID：2612.42872
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-26（UTC）
- 版本：v1，2026-12-26（UTC）
- 原文：<https://arxiv.org/abs/2612.42872>
- DOI：<https://doi.org/10.48550/arXiv.2612.42872>
- 代码 / 数据 / 项目：<https://github.com/sunc71/EvoTest>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 1 — Agent Evaluation / RSI

## 一句话结论

把运行覆盖反馈转为结构化失败报告，让测试生成 agent 跨任务积累经验。

## 真正新增的内容与核心方法（原文）

抽象仓库实体、依赖和控制流；运行测试提取未覆盖路径，形成下轮结构化探索反馈；记忆沉淀仓库规范和调试知识。在两公开真实测试生成 benchmark 比较模块 ablation。

## 实验结果（原文报告）

相较可比最强基线，Any Pass@1 最多 +16.25pp、行覆盖最多 +12.37pp。

## 证据质量与局限（分析）

覆盖并非缺陷识别；未证明所有新增测试有高 fault sensitivity，记忆跨仓库的外推需独立抽样。

## 最接近的相关工作或比较基线

仓库上下文测试生成、coverage-guided testing。

## 可复用设计 / 可验证下一步（分析建议）

同时门控运行通过、变异测试捕捉率与独立错误程序集，而不是只接受覆盖升高。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
