# Continual Self-Improvement for Personal Agents

- 作者：Liu, Junming; Zhang, Zhicheng; Li, Gongsheng; Zhao, Yuze; Chen, Yingda
- arXiv ID：2612.46397
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.46397>
- DOI：<https://doi.org/10.48550/arXiv.2612.46397>
- 代码 / 数据 / 项目：<https://github.com/modelscope/twinkle/tree/main/cookbook/rsi>；<https://github.com/modelscope/twinkle>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 1 — Agent Evaluation / RSI

## 一句话结论

从用户上下文和可执行环境合成自提题、自解题的个人 Agent 进化闭环。

## 真正新增的内容与核心方法（原文）

单一共享 policy 轮流担任出题和求解者；知识树、局部嵌入采样、用户上下文扩展探索覆盖；Memory Pendant 是实验性的参数记忆模块，token 路由连接主模型。

## 实验结果（原文报告）

Qwen3 三规模在十个数学/知识/代码基准平均提高；4B 全十项提高、均值 +1.73pp；PersonalWAB 衍生四选一任务，100 用户个性历史微调配对平均 +3.33pp。

## 证据质量与局限（分析）

个性化实验是预测任务而非实际长程执行，参数记忆仍属探索；需要隔离用户和评测集，防止自生成题与验证泄漏。

## 最接近的相关工作或比较基线

PersonalWAB、RLVR、自博弈课程学习。

## 可复用设计 / 可验证下一步（分析建议）

将 proposer/solver 共享但 verifier 独立，测用户留出和通用能力保留两类门控。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
