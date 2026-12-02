# Student Decisions Also Matter in On-Policy Distillation

- **作者**：Ziwei Liu、Zhiyu Pan、Xiliang Zhang、Ai Han
- **首次公开日期**：2026-12-01
- **版本日期**：2026-12-01（v1）
- **原始论文**：https://arxiv.org/abs/2612.01081
- **DOI**：https://doi.org/10.48550/arXiv.2612.01081
- **代码**：截至本次检查未发现公开代码链接

## 一句话结论

OPD 不只会补齐 student 不会的能力，也可能覆盖 student 已经会的决策；Selective Self-Anchoring（SSA）只在“student 已答对且 teacher 反对”的 token 上施加自我锚定阻力，从而减少能力倒退。

## 真正新增的内容

**论文原文结论**：作者把“teacher 在 student 已能正确解决的样本上诱导错误”单独识别为 OPD 的 failure mode，并提出按 teacher–student 分歧强度自适应抵抗 teacher 压力的 SSA。

**分析推断**：这比统一 KL 系数更适合 verifier 蒸馏，因为它提供了一个可操作的保留条件：不是凡有分歧都保护 student，而是先用可验证正确性确认 student 轨迹确有保留价值。

## 核心方法

1. 从 student 自己生成的 on-policy 轨迹中识别答案正确的样本。
2. 定位 teacher 给出的概率低于 student 的 token，视为 teacher 与 student 已有正确决策冲突。
3. 按两者分布差异生成抵抗项，降低这些位置的 teacher 学习压力；其他位置仍接受 teacher 知识。

## 关键实验结果

**论文原文**：在多组不同规模 teacher–student 的数学推理实验中，SSA 相比基线减少了 student 已有能力的损失，同时获得更多新知识，并在多个测试基准上取得更好结果。摘要未披露逐项数值，因而这里不补造幅度。

## 证据质量与局限

证据覆盖多种模型规模配对和多个数学基准，且 failure mode 与干预位置有清晰定义。局限是公开摘要没有给出置信区间、计算成本或非数学长轨迹结果；正确轨迹的识别仍依赖可靠 outcome verifier，不能直接证明在开放 Agent 环境同样成立。

## 最接近的相关工作

最接近于 entropy-aware / gated OPD、保留式蒸馏和 teacher retirement：共同目标是避免 teacher 对所有 on-policy 状态一视同仁。SSA 的区别是以“student 已经正确且 teacher 反向施压”为局部保护依据。

## 如何复用或推进 LLM-as-a-Verifier

可把 SSA 的二元“答对”扩展为 verifier 的校准分布：仅当程序真值或环境结算确认 student 分支正确，且 student 的 A/B/T 或序数分布相对 teacher 更支持该分支时，才启用自锚定；否则维持 teacher 更新。

## 对 Agent verifier × OPD 实验路线的具体影响

- **score-level on-policy verifier distillation**：增加“正确 student 分支保留项”，并与普通 teacher KL 分开报告。
- **pairwise A/B/T 与序数评分分布**：在 A/B/T 中将“已有正确但 teacher 反对”显式标为保护态；序数头可用分布差异决定阻力强度。
- **程序化/环境真值门控**：自锚定必须由执行结果、测试或环境结算批准，不能仅凭 student 自信。
- **student-generated critique states**：只有 critique 经环境复验后确实修复错误，才作为可保护状态。
- **高熵分叉下保留探索**：保护正确的少数分支而非整体降低熵，避免 teacher 把新颖但有效的路径压平。
- **独立 sealed eval**：冻结一组 teacher 未见、锚定规则未调参的任务，分别测 retained capability、new capability 和净迁移，防止只优化训练内 verifier。