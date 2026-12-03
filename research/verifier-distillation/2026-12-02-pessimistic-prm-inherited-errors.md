# Pessimistic Process Supervision for Medical Reasoning

- **作者**：Mohamed Imed Eddine Ghebriout, Gaël Guibon, Ivan Lerner, Christophe Cerisara
- **首次公开日期**：2026-12-02
- **当前版本日期**：2026-12-02（arXiv v1）
- **原始论文**：[arXiv:2612.04036](https://arxiv.org/abs/2612.04036)
- **Canonical URL**：https://arxiv.org/abs/2612.04036
- **DOI**：10.48550/arXiv.2612.04036
- **代码**：论文声明将公开代码、8B PRM 与标注轨迹；截至本次检查，arXiv 页未给出仓库链接

## 一句话结论

该工作把过程 verifier 的标签从二元正确/错误扩展为“正确、新引入错误、继承错误”，并为继承错误预测来源步骤，使后续证据能回溯此前漏检的根因，再从根因而非首个被发现的错误处重启。

## 真正新增的内容

**论文原文结论**：

- 继承上游错误的步骤即使局部推理形式正确，也不应标为正确；但错误之后与其无关的正确步骤仍可保持正确。
- 对每个 inherited step，PRM 额外预测源错误索引。
- 推理后段可以指回一个当时未被 PRM 低分标记的早期步骤，从而利用“未来上下文”纠正早期漏检。
- 从预测来源处 revision 明显优于固定从首个检测错误处重启。

**分析推断**：这提供了比单一 process score 更适合长 Agent 轨迹的分布式 verifier 标签空间；它显式区分“当前动作本身坏”与“当前动作只是继承坏状态”，可减少对后续所有步骤的连坐式负奖励。

## 核心方法

- teacher judge 将步骤标成 `correct / error / inherited`；继承类另标源索引。
- Qwen3-8B PRM 用一个线性头同时预测三类概率与历史源步骤分布。
- source logits 屏蔽未来索引，但不要求被指向的早期步骤先前已被判错。
- 轨迹分数取最小逐步正确概率；SC+RM 按最终答案聚合轨迹分数。
- revision 检查最后一个 flagged step：若为新错误，从该步重启；若为继承错误，从预测源索引重启，并重新评分新后缀。

## 关键实验结果

**论文报告**：

- MedQA 逐步错误检测 F1：0.852，对比 binary PRM 0.688、naive pessimistic PRM 0.754；三类 macro-F1 为 0.812。
- inherited label + source index 联合准确率为 79.8%；只看来源索引时为 84.1%，明显高于 first-error heuristic 的 54.6% 和 nearest-error 的 69.2%。
- 对“最初未检测的源错误”，source accuracy 为 31.4%，高于 nearest-error 14.1% 和 first-error 0%。
- SC+RM 的 MedQA 准确率为 77.85%，高于 binary 73.76% 和 naive 71.01%。
- 单轨迹 revision 中，预测来源重启达到 83.03%，而同一 PRM 从首个检测错误重启为 77.06%，提升 5.97 点（95% paired CI [3.8, 7.8]）；初始无 revision 为 65.83%。
- MedXpertQA-Text 上也报告相对 binary/naive 的收益，但绝对准确率仍低（Understanding 约 21–22%，Reasoning 约 20–22%）。

## 证据质量与局限

- **强项**：共享生成器、共享训练轨迹、共享推理预算的受控对比；报告步骤标签、来源预测和最终答案多层指标；有 OOD 医学基准与置信区间。
- **局限**：训练标签由 DeepSeek-V4-Flash 自动生成，虽有独立模型和作者抽查，仍可能共享系统偏差；generator 与 PRM 都是 Qwen3-8B，跨家族外推未验证；领域集中于医学选择题，开放工具 Agent 的状态依赖更复杂。
- **安全边界**：研究 benchmark 不等价于临床安全验证，论文亦明确要求临床环境独立监督。

## 最接近的相关工作

- Let's Verify Step by Step、ProcessBench、PRMBench
- Beyond the First Error
- Med-PRM、Med-REFL、MedS³
- binary PRM 与“首错后全部为错”的 naive pessimistic labeling
- source attribution / causal credit assignment

其增量在于把“继承错误”建成单独类别并预测源索引，而不是只寻找首个低分步骤。

## 如何复用或推进 LLM-as-a-Verifier

**分析建议**：

- 将 Agent verifier 的逐步输出改为四元结构：标签分布、源状态分布、证据指针、是否应重启。
- 对工具调用失败区分：调用本身错误、上游参数污染、环境返回异常、与上游错误无关的正确恢复。
- generative verifier 的 critique 应明确引用源步骤，后续由程序/环境 replay 检查归因是否成立。
- 将 source distribution 的熵作为是否输出 T/INCONCLUSIVE 的依据，避免错误归因被当成硬信用。

## 对现有 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：不要只蒸馏 scalar correctness；同时蒸馏 `P(new-error), P(inherited), P(correct)` 与 source distribution。
- **pairwise A/B/T 与序数分布**：A/B 比较可基于根因后的可恢复后缀；源归因高熵时输出 T，而非强迫选择。
- **程序化/环境真值门控**：用 replay/单元测试验证源索引：从预测源前重放并替换动作，检查后续错误是否消失。
- **student-generated critique states**：只有带可执行源引用、且 replay 支持的 critique 才进训练池。
- **高熵分叉保留探索**：对“继承错误”不必压制所有后续动作；只回退到被验证的源分叉，保留不依赖该错误的分支。
- **sealed eval**：隐藏真实 source labels 与恢复测试，独立衡量 root-cause accuracy、revision success 和过度回滚率，避免 evaluator 与生成器共同学习表面错误模式。

## 结论边界

论文直接证明三类 PRM + 来源预测在两个医学 QA benchmark 上优于二元/naive PRM；把源索引当作 Agent 轨迹因果归因仍是分析推断，必须用环境干预验证，而不能仅凭语言 judge 标注。
