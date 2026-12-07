# Distillation Without Completion: Decoupling On-Policy Distillation from Full Vocabularies and Full Rollouts

- 收录方向：长期主线
- 作者：Yuyang Zhang、Yuxin Li
- 首次可核实公开：2026-12-07（arXiv 首次公告，北京时间）
- 版本：arXiv v1；版本提交日期：2026-12-04 UTC
- 原始论文 / Canonical URL：[arXiv:2612.07748](https://arxiv.org/abs/2612.07748)
- DOI：10.48550/arXiv.2612.07748
- 代码：[作者代码](https://github.com/dwe-lab/DWC)

## 一句话结论

全词表打分与每条 rollout 跑到完结都不是 OPD 的必要条件；学生采样候选上的局部前向 KL 与随机提前停步可降低训练成本。

## 真正新增的内容（原文）

同时压缩 teacher 打分轴和 rollout 时间轴，仍保留由 student 所诱导的训练状态；节省并非依靠固定离线轨迹。

## 核心方法（原文）

在 student 候选集内重归一化 teacher 与 student 概率，计算前向 KL；以短窗口打分、随机窗口边界停步及前缀复用配合，停步在同步边界执行。

## 关键实验结果（原文）

原文在单张 H100、Qwen3-4B-Instruct→Qwen3-1.7B、12,800 DAPO-Math prompt：墙钟 5.36→3.32 小时；作者所用吞吐口径（计入复用前缀）提高 29.1%；六个数学评测均值 53.41→55.02。

## 证据质量与局限

单个主要模型配对与数学任务；小候选集合内的前向 KL 不等于全支持目标，随机停步也不生成终局标签。不能从该实验推断长 Agent 轨迹的有效覆盖。

## 最接近的相关工作

[GKD](https://arxiv.org/abs/2306.13649) 使用 student 生成轨迹；Forge 的长时程/MoE OPD 是另一套训练工程方向。DWC 的局部归一与停步使预算更可控，但改变监督支持。

## 如何复用或推进 LLM-as-a-Verifier（分析建议）

依同一分支轮流比较全动作支持和 top-K/随机候选、全程和窗口监督。A/B/T 及不可判的头可保留全支持；策略动作集必须保留已验证动作和稀有探索动作。

## 对 Agent verifier × OPD 实验路线的具体影响（分析建议）

先在已经有最终执行真值的缓存上测 score-level 误差，再测试实时 on-policy 节省。未完结轨迹只能用已结算的局部真值或者记作未决；按高熵度、后段新信息密度和 student critique 状态分层留样。独立 sealed eval 使用完整 rollout，报告吞吐、归一偏差、V-tail 校准和长时程成功。
