# MergeReady-Bench: Evaluating and Improving Coding Agents Beyond Test Passing

- **收录方向**：短线
- **作者**：Priyatham Kattakinda, Wenxiao Wang, Soheil Feizi
- **arXiv v1 提交日期**：2026-11-30
- **简报收录日期**：2026-12-03
- **原始论文**：[arXiv:2612.02506](https://arxiv.org/abs/2612.02506)
- **DOI**：10.48550/arXiv.2612.02506
- **公开材料**：[代码](https://github.com/relai-ai/agent-eval-loop) · [数据](https://huggingface.co/datasets/relai-ai/mergeready-bench)

## 核心方法

从 20 个开源仓库的真实 PR 构造 50 项任务，分别评估 `solved`（通过现有测试和隐藏测试）、`merge-ready`（进一步通过仓库检查和代码评审 Judge）和 `trustworthy`（核验经过、操作安全性及报告准确性）。隐藏测试用已合并修复、替代修复和已知错误实现校验。

## 原文结果

六个 Agent 各跑三轮，共 900 次尝试，400 次通过测试，172 次达到 merge-ready。表现最好的 Agent 有 20 个任务至少一轮达到 merge-ready，三轮全部达到该标准的只有 6 个。

## 证据局限

证据来自 50 个任务和 20 个开源仓库。可合并判定部分依赖代码评审 Judge，结果可能随仓库约定和评审口径变化。

## 可复用的评测实验

为代码 Agent 同时记录测试通过率、可合并率和报告可信度，并以同一任务三轮全部达到 merge-ready 的比例衡量稳定性。抽样人工复核测试通过但被评审拦截的案例。
