# Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent

- 作者：Geyi Fan, Yuji Wang, Yi Su, Tong Zhang, Shilin Ma, Mu Lin, Peilang Zou, Yansong Tang
- 首次公开日期（arXiv 公告日）：2026-12-23；未另行证实更早的独立公开版本。
- arXiv 投稿/版本日期：22 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.37610](https://arxiv.org/abs/2612.37610) · [全文](https://arxiv.org/html/2612.37610v1) · [DOI](https://doi.org/10.48550/arXiv.2612.37610)
- 代码/数据：https://geyi-fan.github.io/Talk2Switch/
- 收录方向：主线 3 — Personal/Mobile/长程交互 Agent benchmark

## 一句话结论

评估目标变化时不能重置环境：要判断历史动作是否仍合法以及新意图是否完成。

## 真正新增的内容与核心方法（原文）

LIBERO-Goal-Switch 与 Audio-Switch 在同一机器人任务执行中引入新的语言/语音目标。SHINE 利用带时间戳的共享场景记忆，让指令解析、规划、检查、恢复协同，原策略不需要每次目标改变时重置。按新指令成功和整个交互成功分别评分。

## 关键实验结果与验证口径（原文）

相对于 ASR+Agent 基线，原文报告 SHINE 结合 π0.5 的指令成功率和交互成功率分别提高 63.83pp、41.19pp。原文验证包含动态切换和语音场景。

## 证据质量与局限

主要是模拟机器人操作，并非真实手机/电脑用户；大幅差异与特定基线、环境及目标分布有关。项目可查，公开代码状态以项目为准。

## 最接近的相关工作

LIBERO、机器人语言条件控制和动态用户交互评测；增量是在不重置状态下检验改意图。

## 可复用设计 / 验证下一步（分析建议）

将历史目标保留、撤销、替换分为独立测试集，判定新目标、保留约束、无多余副作用三个维度；检查错误出现在指令解释还是执行恢复。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
