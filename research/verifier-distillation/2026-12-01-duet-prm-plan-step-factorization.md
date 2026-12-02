# Duet-PRM: Factorizing Plan Reliability and Step Correctness in Process Reward Models

- **作者**：Zhimin Lin、Morunliu Yang、Chen Zhong、Juntao Li、Min Zhang
- **首次公开日期**：2026-12-01
- **版本日期**：2026-12-01（v1）
- **原始论文**：https://arxiv.org/abs/2612.02167
- **DOI**：https://doi.org/10.48550/arXiv.2612.02167
- **代码**：截至本次检查未发现公开代码链接

## 一句话结论

Duet-PRM 将“计划本身是否可靠”和“当前步骤是否执行正确”拆成两个生成式奖励信号，Best-of-8 平均准确率达到 63.4%，并能分别驱动重规划与局部修复。

## 真正新增的内容

**论文原文结论**：单一 step reward 会把坏计划与坏执行混为一谈；作者用多次独立执行自动构造分解监督，不用人工标注或辅助 LLM。

**分析推断**：这为长轨迹 distributional verifier 提供了比单标量更有因果含义的最小分解，可避免把“沿错误计划正确执行”误判成优质步骤。

## 核心方法

1. 对同一计划进行多次独立执行，从结果稳定性构造 plan reliability。
2. 同时标注每一步的局部 correctness，训练生成式 PRM 输出两个互补分数。
3. 推理时联合两个分数做 chain discrimination 与 Best-of-N。
4. 计划分低时触发 replanning，步骤分低时触发 local repair。

## 关键实验结果

**论文原文**：在四个数学推理基准上，两个信号联合优于单独使用；Best-of-8 平均准确率为 63.4%，弥合 majority voting 到 oracle 剩余差距的 14.0%，而最强对照为 7.4%。在被接受的干预轨迹上，重规划与局部修复进一步提高最终答案准确率。

## 证据质量与局限

自动化监督、四基准与干预实验构成较完整证据链。局限是集中在数学推理，独立执行的成本与误差相关性未在摘要量化；被接受干预上的提升可能包含选择效应，尚不能直接外推到开放式 Agent 环境。

## 最接近的相关工作

最接近 process reward model、generative reward model、trajectory credit assignment 与 hierarchical verifier。其关键区别是明确分离 plan-level 与 step-level failure source，而非把所有错误压到同一逐步标量。

## 如何复用或推进 LLM-as-a-Verifier

将输出扩展为序数联合分布 P(plan quality, step correctness)，并为每一维附证据：计划维引用未完成义务、依赖和里程碑；步骤维引用工具结果、状态差分和约束。生成式解释只在硬证据验证后进入训练。

## 对 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：用 plan score 决定重采样/重规划，用 step score 决定局部 teacher 更新强度。
- **A/B/T 与序数分布**：分别建 plan-A/B/T 与 step-A/B/T，避免一维 tie 掩盖不同失败原因。
- **真值门控**：多次环境执行和状态检查生成监督；不一致时输出不确定而非伪精确分数。
- **critique states**：critique 先声明“计划错”或“执行错”，修复后用相应 oracle 复验。
- **高熵探索**：计划不确定时保留多路径；只有执行明确错误时才局部压制。
- **sealed eval**：独立报告计划诊断、步骤诊断、触发决策和终局成功，防止高相关分数掩盖错误干预。