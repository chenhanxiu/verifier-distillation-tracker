# What the Judge Sees Decides What It Measures: Checking Training Labels with LLM Judges on Verifiable Financial QA

- **作者**：Jekaterina Novikova, Lovedeep Gondara, Sagarika Suresh, Jack Ji, Jithin Pradeep
- **首次公开日期**：2026-12-02
- **当前版本日期**：2026-12-02（arXiv v1）
- **原始论文**：[arXiv:2612.04322](https://arxiv.org/abs/2612.04322)
- **Canonical URL**：https://arxiv.org/abs/2612.04322
- **DOI**：10.48550/arXiv.2612.04322
- **代码**：论文页未给出公开代码链接

## 一句话结论

同一个 Judge 问题在“看得到候选答案”时会偷偷测到答案正确性，在“看不到答案”时才更接近题目可判定性；因此 Judge 的信息集本身是测量协议的一部分，多 Judge 一致或重复性不能替代可执行真值。

## 真正新增的内容

**论文原文结论**：

- 构造 19,269 个可执行计算验证的金融 QA 项，并配套人工构造的错误答案。
- 五个 Judge 分别评“答案是否被支持”和“题目是否有唯一可确定答案”。
- 当答案可见时，原本意图测 determinacy 的问题也强烈区分正确/错误答案；隐藏答案后，该 pairwise discrimination 按构造消失，但 determinacy 分数仍有实质变化。
- 在模型与 reference 一致性无法解决的“全体模型一致反对 reference”样本上，Judge 看 verified reference 时比看模型答案更能区分真错，且不同 Judge 往往在同一批样本上共同偏向模型。

**分析推断**：在 verifier 数据清洗中，“让 Judge 看答案再判断题目/标签是否可用”会混入答案偏好。训练标签审计至少要分成 answer-blind task validity、answer-visible support 和 executable correctness 三层。

## 核心方法

1. 从 FinQA/TAT-QA 构造可执行 calculation reference，并生成错误答案对照。
2. 让 Judge 分别回答 support、determinacy 等问题，比较 answer-visible 与 answer-blind 协议。
3. 用错误答案 pair 评估 Judge 分数是否在测预定构念。
4. 针对 unanimous model–reference disagreement，执行计算判定哪一方正确。
5. 比较 Judge 给 verified gold 与模型答案打分的 AUROC，并检查不同 Judge 的共同偏向。

## 关键实验结果

**论文报告**：

- 较大 Judge 的 answer-visible determinacy 分数，其归一化错误答案区分力达到 support 问题的 94%–99%；改写指令只能小幅缓解。
- 隐藏答案后，错误答案对的 pairwise discrimination 降到 0.50（按构造相同输入），同时 determinacy 仍有变化。
- 在 1,730 个 unanimous disagreement 项上，四个 Judge 评价 verified gold 的 AUROC 为 0.64–0.75；FinQA 子集为 0.80–0.86。
- 同样的 Judge 评价模型答案时 AUROC 仅 0.49–0.62；paired gap 为 0.13–0.17，置信区间均高于零。
- 即使生成答案的模型自评，也出现同样模式；不同 Judge 大多在相同项目上偏向模型答案，表明 agreement 可能来自共享缺陷。

## 证据质量与局限

- **强项**：以可执行计算提供外部真值；预先定义测量协议；有 answer-visible/blind 对照、构造错误答案、paired AUROC 与一致分歧分析。
- **局限**：金融 QA 的算术可验证性强，文本语义和开放式 Agent 任务未必能得到同等级 oracle；TAT-QA 的文本答案自动判定更困难，部分相关性明显低于 FinQA；结论针对五个 Judge 和特定提示。
- **外推边界**：隐藏答案消除答案泄漏，但不自动保证 determinacy 提问本身有效；仍需独立构念验证。

## 最接近的相关工作

- LLM-as-a-Judge measurement validity
- reference-free evaluation 与 agreement-based label checking
- executable financial QA
- Judge self-bias / family bias / shared error dependence
- answer leakage 与 construct contamination

其增量在于把“Judge 看了什么”作为实验变量，用可执行真值证明同一句评分问题会测到不同构念。

## 如何复用或推进 LLM-as-a-Verifier

**分析建议**：

- 将数据/任务审计拆为三个独立 verifier：answer-blind determinacy、answer-visible support、程序执行 correctness。
- 不把多 Judge 一致当作标签正确的证据；先用 hard oracle 估计共同错误依赖。
- 训练 ordinal reward model 时保留三类分布，不把“题目不充分”压成“答案错误”。
- generative verifier 的 critique 需声明其可见信息集，便于复现和比较。

## 对现有 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：teacher score 元数据必须包含 information-set mask；student 只在相同可见信息下拟合 teacher。
- **pairwise A/B/T 与序数分布**：先做 answer-blind 可判定性；不足则 T。只有可判定后，才比较 A/B 或输出序数质量。
- **程序化/环境真值门控**：执行结果优先决定 correctness；Judge 只评价支持度和解释，不能推翻硬真值。
- **student-generated critique states**：评 critique 时分别做 blind task-validity 与 visible evidence-support，防止“因为结论像对的所以证据充分”。
- **高熵分叉保留探索**：当可判定性低或不同信息集下分数大幅漂移时保留分支，不用一致性假装确定性。
- **sealed eval**：冻结 Judge 可见字段与 prompt；隐藏一部分 executable oracle，只在最终验收揭示，检测 evaluator 共适应与 label leakage。

## 结论边界

论文直接证明金融可验证 QA 中的信息集改变 Judge 所测构念，且一致性无法识别某些共同错误；把三层协议用于一般 Agent verifier 属于分析建议，但其逻辑可由各环境的可执行 oracle 直接检验。
