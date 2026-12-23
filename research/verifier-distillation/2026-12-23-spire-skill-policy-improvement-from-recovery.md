# Self-Improving Skills from Failure: Learning to Recover, Remember, and Evolve

- 作者：Wenhao Dong, Huashuo Lei, Yudi Zhang, Xiao-Ping Zhang
- 首次公开日期（arXiv 公告日）：2026-12-23；未另行证实此前独立公开版本。
- arXiv 投稿/版本日期：22 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.37318](https://arxiv.org/abs/2612.37318) · [全文](https://arxiv.org/html/2612.37318v1) · [DOI](https://doi.org/10.48550/arXiv.2612.37318)
- 代码/数据：https://github.com/win521424/SPIRE
- 收录方向：主线 1 — Agent Evaluation 的 RSI（评测驱动闭环）

## 一句话结论

把失败后的成功重试拆成选技能和执行技能两类反馈，同时修改技能库与模型策略。

## 真正新增的内容与核心方法（原文）

SPIRE 不只记最终成败；先保存成功恢复的案例，区分选错技能与同技能误用，再针对性修改技能描述或操作说明。利用技能标签与 verifier 反馈分别对选择、反思和各次执行分配信用，按恢复经验训练策略。

## 关键实验结果与验证口径（原文）

四类 ID 任务按 8:1:1 分训练、验证、测试，验证选择 checkpoint；Qwen3-4B 的 Skill Hit 95.1%、Task Success 92.2%、Joint Success 88.0%，两个 OOD benchmark 平均任务成功率 35.4%；冻结技能及案例库后，七个不同模型的 Skill Hit 均提高（原文 §5）。

## 证据质量与局限

技能标签和可核验任务具有较强监督，ID 主要为推理/计算任务，真实复杂交互和错误类型的分布未必一致；OOD 成功率远低于 ID。论文为进行中的工作，不宜视为线上闭环证明。

## 最接近的相关工作

Reflexion、ExpeL、Agent Workflow Memory（经验抽取与复用）；SPIRE 的增量是区分选择/执行及联合策略训练。

## 可复用设计 / 验证下一步（分析建议）

构造同一失败轨迹的选错技能与执行错误匹配对，检验归因准确率；分别修技能路由和执行说明，冻结后在保留任务分开报告命中、执行成功与联合成功。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
