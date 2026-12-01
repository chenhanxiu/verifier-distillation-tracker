# Can We Tell What GRPO Post-Training Added? A Cross-Scorer Study Across Math and Code

- **作者**：Masoud Fetanat
- **首次公开日期**：2026-11-30
- **版本日期**：2026-11-30（v1）
- **原始论文**：https://arxiv.org/abs/2611.41522
- **项目页**：https://curiousorbitnotes.github.io/pta-cross-scorer-study/
- **代码链接**：论文元数据未提供独立代码仓库
- **发表信息**：NeurIPS 2026 PTA Workshop

## 一句话结论

**论文原文结论**：当 Judge 对基座代码答案已超过 95% 时，GRPO 的小幅增益会强烈依赖 scorer 与随机种子；必须报告各 scorer 的基座分数、区间和独立执行检查。

## 真正新增的内容

论文固定保存的模型答案，交叉使用不同 scorer 重算改进幅度，从而把“策略真的变好”和“评分器测到多少”分开；还追踪 MBPP prompt 缺失函数名造成的 Judge—执行差异。

## 核心方法

Qwen-2.5-7B-Instruct 分别用 5 种奖励设计在数学和代码上做 GRPO。对同一批 checkpoint 答案用不同 scorer 计算 pass@32，并比较弱 Judge、强 Judge和可执行测试；另对两个预训练模型进行 prompt 信息消融。

## 关键实验结果

- 数学上，5 个 scorer 均测得 **28–33 个百分点**增益；同一 checkpoint 的 scorer 间差距最多 **1.1 点**。
- 代码上，两个 Judge 对基座均评分 **>95%**；3 个 Judge 训练运行的估计增益仅 **0.24–1.43 点**。
- 两个只差训练种子的运行，弱 Judge 给出 **0.48 与 1.43** 点增益，强 Judge 对两者都给出 **0.71** 点。
- MBPP 中缺少函数名解释了 Judge 与执行测试差距的大部分；HumanEval 有函数名时，强 Judge 仍比执行高 **约 5–9 点**。

## 证据质量与局限

固定答案交叉评分很好地隔离 scorer 影响，数学与代码的饱和度对比有解释力。局限是单一 7B 模型、工作坊论文、代码 Judge 仅两个，pass@32 会放大单次误接纳；结论针对所测任务与 scorer，不能推断所有 GRPO 收益不可靠。

## 最接近的相关工作

reward-model overoptimization、residualized reward audit、RLVR/GRPO evaluation、execution-based code verifier、Judge saturation 与 cross-evaluator validation。

## 如何复用或推进 LLM-as-a-Verifier

所有 verifier 训练实验都保存原始轨迹，并用训练 verifier、独立 verifier、程序真值三路离线重算；先报告各路基座分数和动态范围，再报告 delta。对高基座区间使用置信区间和成对检验。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—score-level OPD**：同一轨迹的 teacher 分数需跨 scorer 审计；基座接近饱和时不应继续放大微小 score delta。
- **分析推断—程序真值门控**：代码/工具任务优先执行环境测试，Judge 只处理测试未覆盖维度。
- **分析推断—A/B/T**：scorer 方向冲突或增益落入噪声区间时标 T，不得选有利 scorer 报告。
- **分析推断—sealed eval**：冻结轨迹、prompt 完整性、执行器和独立 scorer；报告 scorer-base、scorer-delta 与 oracle-delta 三列。
