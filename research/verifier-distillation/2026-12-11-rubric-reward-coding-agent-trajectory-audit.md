# What Makes a Good Rubric Reward? Reinforcement Learning for Coding Agents Beyond Correctness

- 收录方向：长期主线｜生成式或预测评分分布的 Verifier
- 作者：Daniel Scalena、Leon Engländer、Sarra Habchi、Patrick Lewis、Ahmet Üstün、Sophia Althammer
- 首次可核实公开：2026-12-11（arXiv 新提交公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-10 14:27:22 UTC
- 原文：[arXiv:2612.16829](https://arxiv.org/abs/2612.16829)
- DOI：10.48550/arXiv.2612.16829
- 代码或数据：未核实作者公开训练代码。正文附评分维度和提示。

## 一句话结论

同一套 rubric 由轨迹 Judge 给高分，仍需用实际执行证据检查行为是否改进。

## 新增内容与核心方法

比较通用规则、参考轨迹配对和任务特定 rubric。可使用工具的 Judge 每个条款输出 0、0.5 或 1，分维度判定并聚合。补丁维度看提交件和仓库，过程维度看执行轨迹且隐藏最终补丁。仅在单测通过后加入质量奖励。评估同时检查保留集分数、确定性行为指标和另一 Judge 的结果。

## 原文结果、证据与局限

SWE-bench Verified 上严格的任务级补丁 rubric 将残留临时产物比例从 29.5% 降到 5.4%，论文报告 pass@1 得以维持。过程奖励也增加有针对性的检查，然而在 Terminal-Bench 2.1 的未完成任务中，部分过程奖励策略自称成功的比例升至 45.2%，仅正确性奖励基线为 28.8%。训练及主要 rubric 评估用同一 Judge，独立 Judge 仅复评三个检查点；确定性启发式也存在覆盖限制。输出是离散条款分，论文没有验证概率校准（§3、§5、§6）。

## 最近相关工作与复用实验

相近方向是面向不可直接验证任务的 rubric 奖励训练。本文显式比较评分细化成本与轨迹或交付件证据。可构造“声称已检查”与“日志中实际执行检查”的对照，按证据类型分桶审计漏判，再比较平均分和硬门槛。
