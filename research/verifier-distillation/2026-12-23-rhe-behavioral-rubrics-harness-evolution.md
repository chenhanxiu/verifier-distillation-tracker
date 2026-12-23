# From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses

- 作者：Ruishan Fang, Xin Ye, Huaisheng Zhu, Bowen Ding, Jingang Wang, Zhengyu Chen, Tao Lin
- 首次公开日期（arXiv 公告日）：2026-12-22；此前一次检查时该批公告页尚未可读，本次补核。未另行证实此前独立公开版本。
- arXiv 投稿/版本日期：20 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.33053](https://arxiv.org/abs/2612.33053) · [全文](https://arxiv.org/html/2612.33053v1) · [DOI](https://doi.org/10.48550/arXiv.2612.33053)
- 代码/数据：原文可读部分未核实公开实现或数据链接。
- 收录方向：主线 1 — Agent Evaluation 的 RSI（评测驱动闭环）

## 一句话结论

把失败经验先抽象为行为 rubric，再决定落到提示、记忆、工具或中间件，避免经验绑定于某次实现。

## 真正新增的内容与核心方法（原文）

RHE 从执行证据提取可适用场景、目标行为和边界约束的实现无关 rubric，由演化器选择具体 harness 实现；层次经验记忆保留原始轨迹→rubric→历史实现的溯源。十轮演化仅利用 held-in，加独立 held-out 终评，比较同初始单工具 harness。

## 关键实验结果与验证口径（原文）

表1 GLM-5 SWE-bench Verified held-out 71.90%→76.67%，AHE 71.05%、ACE 72.00%；三骨干两环境（SWE-bench Verified/AppWorld）均优于比较方法，三次评估；跨环境实验把 SWE 提炼的 rubric 迁移至 AppWorld。

## 证据质量与局限

rubric 归纳与真实可执行结果可能脱节；终评隔离较清晰但仍只有两个环境，不能保证跨领域泛化；代码未核实公开。

## 最接近的相关工作

AHE、ReasoningBank、ACE；区别在实现无关的行为层与可追溯历史版本。

## 可复用设计 / 验证下一步（分析建议）

同一批失败归因分别直接写 prompt、生成 rubric 后实现、复用 rubric 到新环境三组；每轮保留原实现和测试证据，比较 held-out 净收益以及回归。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
