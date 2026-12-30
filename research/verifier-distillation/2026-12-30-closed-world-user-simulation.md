# The Closed-World Fallacy in User Simulation: What Chat-Only Evaluation Misses

- 作者：Michael Iannelli, Alan Ai
- arXiv ID：2612.45938
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.45938>
- DOI：<https://doi.org/10.48550/arXiv.2612.45938>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 3 — Personal / Mobile / 长程 Agent Benchmark

## 一句话结论

验证 User Simulator 不能只看聊天内行为，还需要对齐聊天结束后的真实行为。

## 真正新增的内容与核心方法（原文）

经同意样本将对话与网页活动关联，以 held-out chat exits 后搜索等动作评估；跨 chat 内外联合 proper score，另比较个人历史、shuffle 外部行为与 realism detector。

## 实验结果（原文报告）

41% 留出 chat exits 一天内有同任务搜索；无消息小时关联搜索/零售访问高 placebo 12 点。两模型原 prompt 预测 >90% exit 后搜索，表现差于 base rate；修订后 chat 内打平但加 search 每 exit 差 0.28 nats。

## 证据质量与局限（分析）

观察 panel 与网页数据未覆盖线下活动、全用户分布，外部搜索不等于此前失败。

## 最接近的相关工作或比较基线

τ-bench user simulator、现实行为验证。

## 可复用设计 / 可验证下一步（分析建议）

在有授权的真实用户日志上独立校准终止、继续搜索、任务完成与回访概率；按 persona 历史分层，避免用 chat 内相似度替代真实结果。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
