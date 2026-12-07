# When Can You Trust a Jev Probability? Typed Decision Models as Measurements

- 收录方向：长期主线
- 作者：Rafet Sifa、Rajkumar Ramamurthy、Tobias Deußer、David Berghaus
- 首次可核实公开：2026-12-07（arXiv 首次公告，北京时间）
- 版本：arXiv v1；版本提交日期：2026-12-04 UTC
- 原始论文 / Canonical URL：[arXiv:2612.07552](https://arxiv.org/abs/2612.07552)
- DOI：10.48550/arXiv.2612.07552
- 代码：未核实到作者公开代码链接。

## 一句话结论

受约束输出的概率可以当测量值审计，但训练目标、证据缺失和分布迁移都可能让它失去可信度；校准不能只看一个总体 ECE。

## 真正新增的内容（原文）

论文用固定的类型化决策接口隔离模型、监督目标、概率指标和证据扰动；区分排序判别能力、概率校准及标注分歧。

## 核心方法（原文）

对声明的选择空间读出概率，比较交叉熵、仅正确性 RL、Brier 奖励补项和事后温度缩放；再通过证据移除、标注争议和数据迁移检验。

## 关键实验结果（原文）

原文：仅正确性 RL 的置信输出接近塌缩；温度缩放可改善聚合 ECE，却不恢复排序；Brier 补项在 MNLI 恢复了大部分 AUROC 差距，在 Nimble 的差异则落在种子波动量级。在 1,599 个各有 100 票的 ChaosNLI 样本上，模型平均置信度高于 0.8、准确率约 0.5；从高度争议到清晰样本的置信度增量不足 0.07，且无证据时仍可过度自信。

## 证据质量与局限

是少数有限选择任务上的测量实验，不是长轨迹终局、A/B/T 或序数 teacher 概率的实证。单一多数标签无法完整代表真实分歧。

## 最接近的相关工作

[Jev 基准](https://arxiv.org/abs/2609.37647)、[Jev-Style Selection Calibration](https://arxiv.org/abs/2612.01182)；区别是系统地破坏证据并对照训练目标和后处理。

## 如何复用或推进 LLM-as-a-Verifier（分析建议）

分别建模 A/B/T（T 表示有证据的等效）与不可判；序数头监督用可核实标签或多标注分布，不用 teacher 的口头确定性替代；报告 Brier、可靠性图、AUROC 和覆盖—风险曲线。

## 对 Agent verifier × OPD 实验路线的具体影响（分析建议）

先加同一 critic 的 proper score 置信头，但不把 Brier 直接混为策略逐步奖励，否则可能偏向已解决的低难状态。以当前 student 轨迹和 critique 扰动生成 on-policy 例，规则或执行真值覆盖时校准；不因高熵而丢弃探索分支。用证据可见性、位置互换与任务族分桶，在 sealed verifier 上另报告策略收益。
