# ProSPECT: Progress-State Consistency for Task Progress Tracking and Error Propagation Control in LLM Agents

- 收录方向：长期主线｜Verifier
- 作者：Tengda Guo、Qingyue Zhang、Shuocheng Hei、Juntian Huang、Shao-Lun Huang
- 首次可核实公开：2026-12-09（arXiv 当日新提交公告，北京时间）
- 版本：arXiv v1；版本日期：2026-12-08 UTC（v1 日期）
- 原文 / Canonical URL：[arXiv:2612.12854](https://arxiv.org/abs/2612.12854)
- DOI：10.48550/arXiv.2612.12854
- 代码或数据：未核实作者代码。

## 一句话结论

过程 verifier 能显式判断动作是否建立了新事实、是否保留既有进展，而不等到最终失败才发现偏航。

## 真正新增的内容与核心方法（原文）

Actor 外置进度状态；动作前做前瞻一致性检查，动作后用真实工具/环境观测做回顾核验。规则筛选风险，结构化 LLM 判定不一致并返回局部改正反馈；ProSPECT-Diag 独立测动作进展和首错定位，并非估计分数概率。

## 关键结果（原文）

作者在 WebShop、τ²-bench 和 AppWorld 报告任务可靠性提升及有限额外开销。官方公告未给具体数值，本笔记不量化增益。

## 证据质量与局限

独立账本可以审计判断如何引用状态，但抽象事实可能遗漏非直接进展（探索、澄清）或依赖延迟状态。只核实到公开摘要，未确认人工标注协议、方差或跨工具域鲁棒性。

## 最接近的相关工作

[Agent-as-a-Judge](https://arxiv.org/abs/2410.10934) 对 Agent 过程作评估；ProSPECT 把动作前后的一致性检查接入在线执行。

## 可复用设计与下一步（分析建议）

将线上输出拆为进度新增、违反约束、无变化/探索和证据不足，不将后两项合成失败。用独立执行真值抽查首错和错误拦截；统计在新工具、状态延迟和多条合法路径下的正确早停、误杀和预算。
