# ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution

- 作者：Mingyu Li, Zhi Zheng, Hongzuo Shi, Xiaoguang Wu, Hui Xiong
- 首次公开日期（arXiv 公告日）：2026-12-23；未另行证实此前独立公开版本。
- arXiv 投稿/版本日期：22 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.36225](https://arxiv.org/abs/2612.36225) · [全文](https://arxiv.org/html/2612.36225v1) · [DOI](https://doi.org/10.48550/arXiv.2612.36225)
- 代码/数据：https://github.com/LI-MAX72/ProcEvo
- 收录方向：主线 1 — Agent Evaluation 的 RSI（评测驱动闭环）

## 一句话结论

Agent 转移前后的状态变化需要通过证据核验，才能成为可用于编排器训练的过程信用。

## 真正新增的内容与核心方法（原文）

ProcEvo 对每次子 Agent 调用比较前后任务状态，再用外部 LLM 抽取任务特定 checklist 证据，依据相关性、一致性、支持性和进展性评估状态变化；把转移信用与终局监督结合优化编排策略。

## 关键实验结果与验证口径（原文）

论文表1五次独立试验：MMLU-Pro 80.29%、GSM-Hard 77.20%、GPQA Main 60.80%，平均72.76%；AOrchestra 67.47%、Puppeteer 66.36%。过程消融表2区分状态比较和 checklist 核查。

## 证据质量与局限

结果主要为推理 benchmark 子集，未证明复杂工具执行状态的因果归因；外部 LLM 证据评分可能继承同源偏差，过程信用是代理量。重复运行并非新场景盲测。

## 最接近的相关工作

Puppeteer、AOrchestra、EvoAgent；相对于只看任务结果，新增状态转移加 checklist 的局部归因。

## 可复用设计 / 验证下一步（分析建议）

从相同终态但不同中间轨迹抽取有效/冗余/损害调用，标注状态转移和证据；比较终局奖励与过程信用的编排器，在未参与更新的任务上复测。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
