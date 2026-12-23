# RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents

- 作者：Xingwu Zhang, Jingyi Zhang, Yuxi Wei, Fan Feng, Duanyang Du, Changxu Wei, Zhiyu Zheng, Dongzhou Cheng, Xiaojuan Qi, Jiangning Zhang, Jiaxing Huang
- 首次公开日期（arXiv 公告日）：2026-12-23；未另行证实此前独立公开版本。
- arXiv 投稿/版本日期：22 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.37516](https://arxiv.org/abs/2612.37516) · [全文](https://arxiv.org/html/2612.37516v1) · [DOI](https://doi.org/10.48550/arXiv.2612.37516)
- 代码/数据：https://xwzhang221.github.io/RUA-Arena/；https://github.com/xwzhang221/RUA-Arena
- 收录方向：主线 1 — Agent Evaluation 的 RSI（评测驱动闭环）

## 一句话结论

将练习、冻结、迁移明确分开，独立判断机器人 Agent 的 harness 是否真正学习了可推广经验。

## 真正新增的内容与核心方法（原文）

RUA-Arena 覆盖7个 harness、3个基础模型、4种机器人、8个室内场景、539个核验实例。六种变化（场景、物体、规则、指令、形态及组合）检验 RGB-only 系统；独立 verifier，阶段间冻结代码/技能/记忆，比较零练习 scaffold 与零样本对照。

## 关键实验结果与验证口径（原文）

总4,410 episodes；每 harness 210 episodes（180 条 OOD），最强适应 harness OOD 成功率68.9%；弱骨干自改停滞，最优 harness 随骨干和时限变化。报告 OOD Macro、Dev-OOD gap、相对零样本净收益、子目标完成及时间效率（§4.3）。

## 证据质量与局限

模拟机器人任务并非真实消费 Agent，实体迁移仍需验证；不同骨干的初始能力差异很大。作者公布项目及排行榜，不等于现实机器人复现。

## 最接近的相关工作

LIBERO、机器人 manipulation benchmark、既有固定 harness 的机器人评测；增量是跨多个 harness 的 Practice→Freeze→Transfer。

## 可复用设计 / 验证下一步（分析建议）

将任务训练与盲测按环境/对象/规则/指令分层隔离，复用零练习和同 scaffold 对照，分别报告 ID 提升、OOD 净增益与耗时。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
