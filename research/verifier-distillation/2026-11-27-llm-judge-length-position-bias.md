# Disentangling and Mitigating Biases in LLM-as-a-Judge Evaluation of Summaries

- **作者**：Alireza Zarei；Jonathn Chang；Radoslav Koynov；Rosan Sharma；Andreas Henrich；Philipp Wieder
- **首次公开日期**：2026-11-27
- **版本日期**：2026-11-27（v1）
- **原始论文**：https://arxiv.org/abs/2611.37292
- **代码链接**：论文元数据未提供公开代码链接
- **发表信息**：EACL 2027 主会

## 一句话结论

**论文原文结论**：控制长度后，LLM Judge 的主要偏置转为候选位置；双顺序比较加 Equal 选项和反思可将顺序不一致降低 44%–65%，但这只证明自洽，不证明符合人类偏好。

## 真正新增的内容

论文按顺序拆开候选侧长度偏置和 Judge 侧位置偏置，而不是用一个总相关系数混合两者；还明确指出 label-free invariance audit 测到的是自一致性，不是评价有效性。

## 核心方法

对 200 篇 Guardian Science 文章，用 4 个开放模型生成摘要、4 个 LLM 作 Judge。先用 Divide-Verify-Refine 固定候选长度，再对 A/B 顺序交换；比较 forced choice、Equal 选项和 reflection，并覆盖 8 种 Judge/文章位置布局。

## 关键实验结果

- 未控长度时，较长摘要占已决定 pair 胜者的 **74%**；固定长度后降至 **57%**。
- forced choice 的顺序交换在最多 **53%** pair 上翻转，受偏好的槽位是紧邻原文的位置，具体表现为 recency 或 primacy。
- Equal + reflection 在全部 8 种布局中把总顺序不一致降低 **44%–65%**。
- 翻转 pair 只比稳定 pair 略微更相似，支持“难分时位置成为 fallback”的解释，但不是因果证明。

## 证据质量与局限

4×4 模型与受控布局让偏置定位较清楚；作者主动限制结论为 label-free 自一致性。局限是单一摘要域、200 篇文章、无人工偏好金标准，Equal 也可能只是增加保守性，不能直接证明 ordinal 分布已校准。

## 最接近的相关工作

LLM-as-a-Judge 的位置/长度偏置、order-swap evaluation、A/B/T 偏好建模、Judge panel 相关误差、MAWILE 式不变性审计。

## 如何复用或推进 LLM-as-a-Verifier

把候选长度控制和 Judge 顺序审计写入 verifier 数据生成协议；对双顺序结果构造 A/B/T：两次同向才形成强偏好，一致 Equal 或方向冲突进入 T，并保留两次原始概率以拟合序数分布。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—pairwise A/B/T**：对每个分支对执行 AB 与 BA 两次判定；只有顺序不变才用于强监督，冲突不得随机择一。
- **分析推断—序数评分分布**：把 Equal 作为真实中间类别，报告位置条件化混淆矩阵，而非压成单一胜率。
- **分析推断—score-level OPD**：先对轨迹长度、工具调用数和证据量做匹配或残差化，再蒸馏 Judge 分数。
- **分析推断—sealed eval**：顺序不变性是必要但非充分条件；最终仍需人工小样本或环境真值检验构念有效性。
