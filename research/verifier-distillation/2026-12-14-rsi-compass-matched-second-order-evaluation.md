# RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement

- 收录方向：长期主线｜RSI
- 作者：Lucian Gu、Hugo Liu、Phoenix Yang、Qianjun Pan 等（完整名单见原文）
- 首次可核实公开：2026-12-14（此 arXiv 版本的公开公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-11 16:19:19 UTC
- 原文：[arXiv:2612.18769](https://arxiv.org/abs/2612.18769)
- DOI：10.48550/arXiv.2612.18769
- 代码或数据：[代码与任务](https://github.com/hypervolve-ai/rsi-compass) · [项目页](https://hypervolve-ai.github.io/rsi-compass/)

## 一句话结论

要验证改进者本身变强，应在同预算下比较有无首轮经验的两个分支，看第二轮在封存任务上的边际增益。

## 新增内容与核心方法

拆分研究 Agent 和被改造的对象，将迁移距离与递归阶数正交。Tier 0 用冻结 Agent 测任务能力。Tier 1 冻结演化快照，用重新初始化的目标测同类迁移。Tier 2 让经历首轮演化的分支和初始系统分别从同一个第二轮实验条件出发，对照计算两个增益之差。演化两批任务与最终评测集合隔离，控制预算并按任务报告失败。

## 结果、证据与局限

首版公开 10 项任务的六系统 Tier 0 基线。在 Tier 1，10 个已完成的同任务单元均有正增益，15 个近迁移单元有 13 个改善，同时出现负迁移。Tier 2 方案已定义，首版尚未报告完整的封存实证。少量任务和特定预算限制外推（§2–4，表 4、5）。

## 最接近的工作与下一步

RSI-Exam 用可执行和隐藏 verifier 检验改进产物。RSI-Compass 增加了改进者自身的匹配对照。可在相同任务、版本与预算上比较「保留上一轮经验」和「清空上一轮经验」，并预注册第二轮增益差。
