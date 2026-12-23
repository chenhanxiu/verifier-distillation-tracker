# From Below Random to Safe RL Rewards: Failure Modes and Calibration Thresholds of Small GRPO Judges

- 作者：Jiawei Xin, Minjie Chen
- 首次公开日期（arXiv 公告日）：2026-12-22；未另行证实更早的独立公开版本。
- arXiv 投稿/版本日期：20 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.33182](https://arxiv.org/abs/2612.33182) · [全文](https://arxiv.org/html/2612.33182v1) · [DOI](https://doi.org/10.48550/arXiv.2612.33182)
- 代码/数据：未核实独立代码链接。
- 收录方向：主线 2 — 生成式/概率型 Verifier 与轨迹评分

## 一句话结论

小型生成式 Yes/No Judge 需要足够监督与独立在线校准；排序超过随机并不意味着可安全当强化学习奖励。

## 真正新增的内容与核心方法（原文）

以代码任务全量测试通过作为 Yes 真值，其他为 No；采集 5,120 条 on-policy 响应，按 prompt 分组 4,096 训练/1,024 留出；再用 250 道不相交题目在线 GRPO。对比 0.8B/2B Judge 的监督量、训练轮数和 oracle 奖励。

## 关键实验结果与验证口径（原文）

两模型零样本排序准确约 .433/.437；128–1,024 标签可超过随机，但奖励 hacking 约 .12–.18；≥2,048 标签时约 .04–.06。0.8B 的 4,096 标签模型排序准确 .696±.027，在线训练的真实通过率在确定性 oracle 置信区间内；更大的 2B Judge 未必更安全，16 epoch 相对 5 epoch 长预算 RL 降 5.44pp。

## 证据质量与局限

只针对可执行代码任务、指定小模型与训练预算；二值标签不涵盖部分完成，不能推广为所有 Judge 的通用标签量阈值；oracle 测试亦有限。

## 最接近的相关工作

Generative reward models、GRPO reward hacking、过程奖励校准；增量是标签量、留出排序与在线利用的联合观测。

## 可复用设计 / 验证下一步（分析建议）

先冻结生成式 verifier 后分组保留 prompt 测各标签召回，再做独立 RL/搜索利用测试，观察 oracle 真值与奖励的偏离；比较不同蒸馏数据量而非只看 offline accuracy。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
