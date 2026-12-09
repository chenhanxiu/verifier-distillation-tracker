# RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research

- 收录方向：长期主线｜RSI
- 作者：Xinyu Ye、Kaiwen Xiong、Haoqin Tu、Siwei Han、Haonian Ji、Junlin Chen、Meng Chen、Jianwen Chen 等（[完整作者名单](https://arxiv.org/abs/2612.12838)）
- 首次可核实公开：2026-12-09（arXiv 当日新提交公告，北京时间）
- 版本：arXiv v1；版本日期：2026-12-08 UTC
- 原文 / Canonical URL：[arXiv:2612.12838](https://arxiv.org/abs/2612.12838)
- DOI：10.48550/arXiv.2612.12838
- 代码或数据：[代码](https://github.com/aiming-lab/RSI-Exam) · [公开任务与排行榜](https://rsi-exam.ai)

## 一句话结论

用只在提交后运行的隐藏测试衡量对已有方法的改进，避免把可见代理指标的反复刷新等同于真实进步。

## 真正新增的内容与核心方法（原文）

与从规格完成任务不同，起点是可运行方法；80 个任务横跨 6 个领域，35 个公开、45 个私有，经四阶段审查。Agent 最多工作 12 小时，可反复用可见输入自检；独立 verifier 在隐藏输入上一次性执行提交。规范分将起始方法、实测参考、合理上限锚到 0/60/100。

## 关键结果（原文）

19 个模型与 harness 组合、1,520 次 rollout；GPT-6.2 Astra + Codex 平均 48.7/100 为最高。所有系统隐藏分低于可见分；强系统从更强起点出发仍可改进多种任务。

## 证据质量与局限

保留集的验证设计强于可见指标自评；私有任务无法完整公开复现，锚点质量因任务而异，衡量的是方法改进，不等于 Agent 已经改进自己的改进机制。

## 最接近的相关工作

MLE-bench、RE-Bench：同为可执行研究任务，但这里显式分开可见自检与隐藏终验，并强调已有方法的增益。

## 可复用设计与下一步（分析建议）

建立起点/候选配对 replay，保存同预算搜索的可见增益及最后一次隐藏增益；隐藏 oracle 不给反复反馈，按任务/初始性能分桶，另用全新任务验证多轮升级。
