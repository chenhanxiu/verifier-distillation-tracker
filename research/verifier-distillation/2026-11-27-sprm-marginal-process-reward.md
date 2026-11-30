# SPRM: From Cooperative Games to Marginal-Contribution Process Reward Modeling

- **作者**：Yu Bao；Pak Lon Ip；Qiyu Ruan；Xitong Gao；Chengzhong Xu
- **首次公开日期**：2026-11-27
- **版本日期**：2026-11-27（v1）
- **原始论文**：https://arxiv.org/abs/2611.37191
- **代码链接**：https://github.com/by0214/sprm-open
- **发表信息**：NeurIPS 2026

## 一句话结论

**论文原文结论**：SPRM 仅用终局正确性训练轨迹价值函数，再以 Aumann–Shapley 式积分把相对回报分配到步骤，优于多类现有开放 PRM 的首错定位和 Best-of-N 选择。

## 真正新增的内容

SPRM 不把终局奖励广播给所有步骤，也不依赖人工逐步标注、昂贵 rollout 或 LLM Judge；它把有序推理轨迹视为合作博弈，同时分离“该步骤在本轨迹中的边际贡献”与“语义相似轨迹间的内在步骤价值”。

## 核心方法

从 outcome-only 数据学习可微 trajectory value function，用 Aumann–Shapley 风格的 Step Value Integration 将相对 baseline 的 payoff 差分配给步骤；再加入 model-counterfactual consistency，并在语义相似步骤间估计 cross-trajectory inherent score。双头 PRM 分别预测轨迹特定边际信用和上下文相对独立的步骤价值。

## 关键实验结果

**论文原文**：在 ProcessBench、PRMBench 与 AceMath-RewardBench 的 Best-of-N reranking 上，SPRM 相比由人工、rollout、精选数据或 outcome-broadcast 监督训练的开放 PRM，提升首错定位、边际贡献敏感评价和测试时推理选择。公开摘要未给出统一数值，故不作额外量化。

## 证据质量与局限

跨 3 类评测且对照多种 PRM 监督来源，方法与 outcome-only 场景高度匹配；但主要证据来自数学/推理基准，价值函数和语义近邻都可能带入模型偏差。Aumann–Shapley 归因依赖所学价值函数，并不等同于真实因果贡献；对长时程工具 Agent 的环境状态、不可逆动作和部分可观测性仍需验证。

## 最接近的相关工作

Process Reward Model、ProcessBench/PRMBench、outcome-broadcast supervision、Monte Carlo rollout credit、Shapley/Aumann–Shapley 归因、RECAP 与分层轨迹信用。

## 如何复用或推进 LLM-as-a-Verifier

把硬环境终局奖励作为 payoff，训练双头 Agent PRM：一头学习当前轨迹中的边际分数，另一头学习跨轨迹可迁移的步骤先验；生成式 verifier 再为高边际负贡献步骤产出可核验 critique。两头分歧可直接用作 abstain/T 信号。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—score-level OPD**：用步骤边际贡献调节蒸馏权重，但保持每条轨迹总信用与环境终局回报守恒。
- **分析推断—A/B/T 与序数分布**：对同一状态的分支，输出边际信用分布而非单点；两头一致时形成 A/B，冲突或高方差时标记 T。
- **分析推断—程序真值门控**：环境真值决定 payoff 符号，PRM 只做时序分配，避免软 teacher 翻转硬失败。
- **分析推断—高熵探索**：内在步骤价值不应直接剪枝；应与轨迹特定贡献联合，保留“先验低但在当前状态有正边际贡献”的分支。
- **分析推断—sealed eval**：冻结独立 outcome oracle，并在未用于学习价值函数的任务上检查归因校准与首错定位。
