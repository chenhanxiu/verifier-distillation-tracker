# Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection

- **作者**：Lovedeep Gondara、Jekaterina Novikova、Sagarika Suresh、Jack Ji、Jithin Pradeep
- **首次公开日期**：2026-12-01
- **版本日期**：2026-12-01（v1）
- **原始论文**：https://arxiv.org/abs/2612.01182
- **DOI**：https://doi.org/10.48550/arXiv.2612.01182
- **代码**：截至本次检查未发现公开代码链接

## 一句话结论

Jev-style 单次前向概率并不会自动带来更可靠的选择校准：所有 scorer 都高估 top-quarter 数据质量，但仅 100 个标定样本的 Platt scaling 可把平均 selection calibration error 降到 0.05 以下。

## 真正新增的内容

**论文原文结论**：作者第一次直接检验 scorer 给“自己所选数据”的概率，是否匹配保留标注者分歧的人类好评比例，而不只比较 accuracy/agreement。

**分析推断**：distributional verifier 的价值必须在 downstream selection 上验证；决策头结构本身不是可信度来源，小规模独立校准可能比专门 decision fine-tuning 更关键。

## 核心方法

1. 在两个数据集上比较 hosted Jev、4 个开源 Jev-style 模型、各自 backbone 的 option readout / generative judge，以及大型 LLM Judge。
2. 保留人类标注分歧，将 scorer 选择的样本质量概率与实际“被人类判好”的比例比较。
3. 以 100 个项目做 Platt scaling，再在完整 calibration split 上检验差异。
4. 同时比较 API 成本、延迟和选择质量。

## 关键实验结果

**论文原文**：所有 scorer 都高估 top-quarter selection quality；开源 Jev-style 不稳定地优于 backbone，也未复现 hosted Jev 的校准；大型 LLM Judge 更忠实。100 个标定样本后，所有 scorer 的平均选择校准误差均低于 0.05，完整标定集上 54 个差异仅 3 个仍显著。Hosted Jev 与开源 4B–12B option readout 都能以较低成本达到接近大型 Judge 的选择质量。

## 证据质量与局限

对照覆盖 decision model、backbone 和 generative judge，并用保留分歧的人类标签评价概率，设计扎实。局限是仅两个 data-selection 数据集；Platt scaling 是一维校准，不能保证长轨迹、分布外状态或因果错误类型上的可靠性。

## 最接近的相关工作

与 typed-decision model、LLM-as-a-Judge calibration、verbalized/logprob confidence 和 selective classification 接近。其区别是评价 scorer 对自身所选集合的概率忠实度，并将效率收益归因到 single-pass scoring，而非必然归因于 decision fine-tuning。

## 如何复用或推进 LLM-as-a-Verifier

对每种 Agent 状态分别校准 P(A)、P(B)、P(T) 或序数桶，评估“被 verifier 放行的分支”真实成功率；用小规模 sealed calibration set 定期拟合后处理，但冻结后处理参数用于正式评测。

## 对 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：蒸馏 raw score 后必须另做 selection calibration，训练损失与放行可靠性分开报告。
- **A/B/T 与序数分布**：保留人类/环境分歧分布，测 top-bin reliability、ECE 与 coverage-risk。
- **真值门控**：校准标签来自执行/环境结算，不用同一 Judge 自举。
- **critique states**：只有经校准后达到阈值且带可核验证据的 critique 才进入训练。
- **高熵探索**：未校准或高不确定分支进入 T 并保留，而不是被过度自信 scorer 过早剪枝。
- **sealed eval**：校准集、开发集和最终选择评测严格隔离，避免把后处理调到公开测试分布。