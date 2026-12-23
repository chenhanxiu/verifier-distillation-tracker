# DeepSWE-Pro: Can Coding Agents Complete Long-Horizon Tasks with Interdependent Requirements?

- 作者：Yuanyi Wang, Xuhuan Li, Pengkai Wang, Yifan Yang, Botao Yang, Xijun Xiang, Congkai Xie, Fangwei Zuo, Guanghao Zhu, Jingwei Shi, Jingyi Li, Pengxiang Li, Qi Zhou, Songmiao Wang, Su Lu, Yanggan Gu, Yuhang Liu, Yuyang Cheng, Zeyu Liu, Zhen Hu, Zhen Li, Zheng Liu, Zhenquan Yao, Zhitian Hou, Jianmin Wu, Hongxia Yang
- 首次公开日期（arXiv 公告日）：2026-12-23；未另行证实更早的独立公开版本。
- arXiv 投稿/版本日期：22 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.37611](https://arxiv.org/abs/2612.37611) · [全文](https://arxiv.org/html/2612.37611v1) · [DOI](https://doi.org/10.48550/arXiv.2612.37611)
- 代码/数据：https://github.com/InfiXAI/deep-swe-pro
- 收录方向：主线 4 — 职业/专业工作场景 benchmark

## 一句话结论

专业软件开发任务的难点不仅在要求数量，更在要求之间共享的约束和依赖。

## 真正新增的内容与核心方法（原文）

227 个原创任务，来自 94 repo、22 种编程语言；任务生成、人审、执行验证后，拆成可执行功能单元与依赖图，并定义共享约束和多级难度/六项结构复杂度。统一 agent scaffold 比较模型。

## 关键实验结果与验证口径（原文）

任务平均单元 8.95 对基线 6.98、深度 5.17 对 2.98；控制 7–10 个单元时，最长链≥4 占 73.07% 对 17.01%；九个 agent 模型最高 pass@1 49.78%。存在各单元通过而共享约束失败的情况。

## 证据质量与局限

开源 repo 代表性并不等同企业全部研发；自动测试仍可能漏规范或存在非唯一实现；模型排序依赖统一 scaffold。

## 最接近的相关工作

SWE-bench、DeepSWE；与单 issue 修复不同，其重点是相互依赖的要求验证，而非只增加 LOC。

## 可复用设计 / 验证下一步（分析建议）

按依赖图设计专业工作任务，将单元通过率、跨单元一致性、关键依赖链通过率和全量通过率分开；保留不同依赖模式作泛化评测。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
