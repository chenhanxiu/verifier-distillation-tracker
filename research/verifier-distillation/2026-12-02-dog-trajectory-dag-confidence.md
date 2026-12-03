# DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring

- **作者**：Hyunjun Jeon, Dongha Lim, Kunwoong Kim, Daewon Choi, Jinwoo Shin
- **首次公开日期**：2026-12-02
- **当前版本日期**：2026-12-02（arXiv v1）
- **发表信息**：NeurIPS 2026
- **原始论文**：[arXiv:2612.03206](https://arxiv.org/abs/2612.03206)
- **Canonical URL**：https://arxiv.org/abs/2612.03206
- **DOI**：10.48550/arXiv.2612.03206
- **代码/工具**：论文称发布交互式诊断工具；arXiv 摘要页未给出直接仓库链接

## 一句话结论

DoG 把线性 Agent 轨迹重构为“最终答案由哪些推理和工具观察支撑”的 DAG，再用局部语义与图结构特征校准最终置信度；它显示 answer-chain 最弱环节和孤立节点是长轨迹风险的重要信号。

## 真正新增的内容

**论文原文结论**：

- 线性序列会混合探索死路与真正支撑答案的步骤；DoG 用 DAG 显式分离 final-answer ancestor set（Answer Chain）和 orphan nodes。
- 从节点和图提取八个特征，再用只有 9 个标量参数的 logistic calibrator 输出正确概率。
- 在 GAIA、GPQA、HLE 上，DoG 的校准与区分指标整体优于通用置信度基线，并能在更换模型或工具设置时保持有效。
- 图拓扑主要改善 discrimination；节点语义信号本身承担较多 calibration 收益。

**分析推断**：DoG 可视为轻量 distributional trajectory verifier，但它不是训练期 reward model；其最适合角色是独立风险通道、分支选择器或 sealed eval 的后验审计器。

## 核心方法

1. 将 reasoning、tool call、observation、constraint 和 final answer 重构为有向无环 grounding graph。
2. 定义 final answer 的祖先集合为 Answer Chain，其他节点作为潜在 orphan/exploration。
3. 提取低/高可信推断、约束满足、hedging、answer consistency、orphan 数量/比例和 chain-restricted weakest link 等八项特征。
4. 在训练折上标准化特征并拟合 logistic regression；主实验按 `(benchmark, base LLM, tool regime)` 单元拟合并做 out-of-fold 评估。
5. 输出 `[0,1]` 置信度，用 ECE、Brier 和 AUROC 衡量。

## 关键实验结果

**论文报告**：

- DoG 在 GPQA/GAIA/HLE 的 ECE 分别为 0.045/0.041/0.056，Brier 为 0.195/0.194/0.156，AUROC 为 0.731/0.727/0.709。
- 九个 benchmark×metric 单元中排名第一或第二；但 GPQA AUROC 对 verbalized confidence 的领先仅 0.002，落在运行波动内。
- 去掉 chain-restricted weakest-link 后，GAIA AUROC 下降 0.0596，约为其他单特征影响的 3–4 倍。
- GAIA best-of-4 中，DoG argmax 为 0.491，低于 majority vote 0.504；DoG-weighted vote 达 0.533，说明其更适合作为聚合权重而非单独 argmax。
- 跨七个 backbone，ECE < 0.09、AUROC > 0.67；但这些结果在每个设置重新拟合 calibrator。
- 单次后验结构化约 0.0023 美元/任务；在 GAIA 上低于完整轨迹 verbalized-confidence 调用。
 
## 证据质量与局限

- **强项**：覆盖长工具轨迹、科学推理与高难 QA；固定原轨迹后比较校准器；报告多次 DAG 生成方差、特征消融、跨模型/工具兼容和成本。
- **局限**：主结果的 calibrator 是按评测单元拟合，跨域绝对概率通常仍需重校准；部分 HTC 数字来自不同 base accuracy，作者也警告不可直接横比；图由辅助 LLM 生成，可能遗漏或错连依赖；best-of-4 中单独 argmax 不如多数投票。
- **外推边界**：它能估计“最终答案正确概率”，但不直接提供动作级因果信用或可执行真值。

## 最接近的相关工作

- verbalized confidence、P(True)、hedging
- TRACER 与 HTC 等 Agent trajectory calibration
- weakest-link / tail-risk trajectory aggregation
- provenance DAG、causal dependency graph
- post-hoc reward/risk models

区别在于先把轨迹重构成答案支撑图，再区分 load-bearing chain 与探索性 orphan，而非沿时间轴直接汇总。

## 如何复用或推进 LLM-as-a-Verifier

**分析建议**：

- 将 DoG 作为独立于主 Judge 的 distributional risk head，输出最终置信度和关键支撑链。
- generative verifier 应先生成结构化依赖边，再给自然语言 critique；这样 critique 可定位到可审计节点。
- 使用执行真值标定 logistic head，但冻结 DAG schema 与特征定义，减少 evaluator 共适应。
- 保留 orphan：它可能是无用死路，也可能是未被最终答案采用的有价值探索；训练时只惩罚被验证错误的孤立链。

## 对现有 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：student 可蒸馏 DAG-derived confidence 与 weakest-link 分数，而不是只拟合整轨迹 scalar judge。
- **pairwise A/B/T 与序数分布**：比较两个分支的 answer-chain 支撑强度；图构建不一致或支撑缺失时标 T。
- **程序化/环境真值门控**：calibrator 的标签必须来自执行结果；图特征只决定概率幅度，不能覆盖硬失败。
- **student-generated critique states**：要求 critique 指向 DAG 节点/边，并检查其是否位于 Answer Chain。
- **高熵分叉保留探索**：把 orphan 与错误节点分开，不因未进入最终答案就负奖励；只对被采纳链上的薄弱依赖施加信用。
- **sealed eval**：在隐藏 benchmark、不同 DAG builder 和冻结校准器上报告 ECE/Brier/AUROC；必须单列“重新拟合”与“零样本转移”。

## 结论边界

论文直接支持 DAG 重构改善后验 Agent 置信度估计；把 DoG 分数用于 verifier OPD 或训练期信用分配属于分析建议，尚无论文内训练闭环证据。
