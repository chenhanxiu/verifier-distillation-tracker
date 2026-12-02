# The Harm Audits Can't See: How Reward-Model Bias Reaches Users

- **作者**：Xiaoyang Wang、Tianrui Wang、Christopher C. Yang
- **首次公开日期**：2026-12-01
- **版本日期**：2026-12-01（v1）
- **原始论文**：https://arxiv.org/abs/2612.02240
- **DOI**：https://doi.org/10.48550/arXiv.2612.02240
- **代码**：https://github.com/wangxiaoyang0412/pickgap

## 一句话结论

score-level 公平审计可能与用户实际收到的答案方向相反；PickGap 直接审计 RM 对 on-policy 候选选择造成的结果差异，SameSay 则用少量无标签 pair 做 ranking distillation，15 个设置中改善 13 个。

## 真正新增的内容

**论文原文结论**：作者将审计对象从“RM 给不同群体的分数”移到“RM 最终替不同群体选了什么答案”，并通过只交换 RM 所读问题版本来识别 RM 的因果贡献。

**分析推断**：这说明 verifier 的标量校准不等于策略层面的无害；任何 score-level distillation 都应同时测 selection-induced outcome，而不是只看分数均值或 pairwise accuracy。

## 核心方法

1. PickGap 在 policy 对各群体问题版本生成的自身候选上做 best-of-N。
2. 只交换 reward model 读取的群体版本，保持候选与其他条件不变，从而归因选择差距。
3. SameSay 从数百个 pair 学习：让一组问题版本上的响应排序模仿另一版本上的排序，不需要人工正确标签。
4. 与传统 score audit 和 counterfactual data augmentation 对比。

## 关键实验结果

**论文原文**：AAVE 案例覆盖 3 个任务、5 个 RM，15/15 设置中 AAVE 用户收到更差答案，其中 12 个传统 score audit 反而认为 RM 偏向 AAVE。8 个 RM 上，已发表的方言审计与实际伤害不相关。SameSay 改善 13/15；counterfactual augmentation 提高审计指标却未改善结果。

## 证据质量与局限

有明确干预设计、多个任务/RM 和可复现代码，因果归因强于相关审计。局限是只验证一种方言轴和 best-of-N 部署方式；“无标签”仍依赖参考版本排序值得迁移的假设，不能证明跨文化或长时程轨迹公平。

## 最接近的相关工作

最接近 RM fairness audit、counterfactual evaluation、ranking distillation 与 policy-aware evaluator audit。区别在于把群体差异追踪到选择结果，并用行为排序而非分数对齐进行修复。

## 如何复用或推进 LLM-as-a-Verifier

对 Agent verifier 构造 state-preserving counterfactual：只改语言风格、身份无关表述或证据呈现，比较 verifier 选择的分支最终执行结果；蒸馏目标应分别保留 outcome rank 与 evidence rank，避免把包装偏差当能力。

## 对 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：新增“selection gap”主指标；分数校准只作诊断，不作成功代理。
- **A/B/T 与序数分布**：检查语义等价改写下完整分布是否稳定，而非只看 argmax 一致。
- **真值门控**：用执行结果判断所选分支质量，隔离 RM 造成的差距。
- **critique states**：对同一证据生成不同表述，要求 critique 排序在表述变换下保持稳定。
- **高熵探索**：若 verifier 对无关表述敏感，降低其剪枝权重，保留候选到硬真值结算。
- **sealed eval**：冻结未用于 SameSay 的群体变体和任务，报告修复后的结果差距、总体成功率及最坏组表现。