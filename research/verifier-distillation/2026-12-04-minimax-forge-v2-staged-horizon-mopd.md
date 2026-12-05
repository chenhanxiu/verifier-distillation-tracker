# Forge V2.0: Cluster-Scale Agentic RL Systems and Algorithms Behind MiniMax M4

- 收录方向：长期主线
- 作者：MiniMax（官方团队署名）
- 首次可核实公开日期：2026-12-04；版本：2026-12-04 官方技术文章，未标独立版本号。
- 原文 / Canonical URL：[MiniMax Research](https://www.minimax.io/blog/forge-v2)；[作者在 Hugging Face 的同文](https://huggingface.co/blog/MiniMaxAI/forge-v2)。
- arXiv ID / DOI：未见。代码与数据：未见此文公开 Forge V2.0 的训练实现、内部实验数据或专家 checkpoints。[M4 公开项目页及模型报告](https://github.com/MiniMax-AI/MiniMax-M4) 是相关资料，不是本实验复现代码。

## 一句话结论

MiniMax 报告，在多领域 Agent 的多教师 on-policy 蒸馏中，先训练短前缀、再补长尾，可用较低算力追回大部分专项表现；但它蒸馏的是策略的 token 偏好，没有证明这些偏好等于可信 verifier 分数。

## 真正新增的内容（原文）

相对于 M4 模型发布的总体描述，这篇工程报告具体公开了采样 token 上的优势计算、分阶段延长轨迹及与从一开始使用完整轨迹的成本对照。作者将长轨迹后半段专家监督失真归因于学生早期动作差异累积后的上下文偏移；这是作者的解释，公开结果未单独量化逐段教师误差。

## 核心方法（原文）

- 从共享 SFT checkpoint 开始，先按领域并行训练专项模型，再以冻结专家指导统一学生；最终交付配置涉及 28 个专家。
- 学生在环境内产生轨迹。对应领域教师用一次批量 prefill 给已采样 token 打 log-prob；把教师与 rollout 学生的 log-prob 差截断，作为 CISPO 的 token 级优势。无需传输全词表 logits，也不要求 MOPD rollout 获得任务级 verifier 结果。轨迹运行无报错不等于任务成功。
- 先做例如 32K 的短前缀训练，按需扩到 64K 或 128K 以补收尾、自检等行为。AFlow 将轨迹 ID、采样预算与环境挂到网关上，并区分应训练的策略回合与摘要、上下文压缩等旁路调用。

## 关键实验结果（原文）

- DeepSWE v1.1、ProgramBench、AutomationBench 上，作者报告短前缀阶段用完整长度方案 10%–15% 的加速器时数，追回超过 80% 的专家差距；扩展轨迹后，以低于 40% 的算力达到或略超专家水平。直接从完整长度开始的方案在花费超过 2.5 倍算力后仍落后，倍数为作者的保守估算。
- 作者称 MOPD 阶段逾 97% 的生成 token 参与梯度更新。这是训练利用率，不是标签准确率。
- 专项 RL 阶段，作者观察到只惩罚思考长度会增加交互回合；联合约束长度与回合数后，DeepSWE v1.1 各努力档通过率改善，输出 token 约为原来的 80%。这一观察不是 MOPD 消融。

## 证据质量与局限

原文有实际工业规模、明确任务集和完整长度基线，比只有最终模型榜单更能指导实验设计。但为报告方自测，当前未见任务级日志、完整逐域方差、独立复现或 verifier 校准读数；算力收益严重依赖初始模型、专家、环境和系统实现。不能把策略持平推成 verifier 与真实终态一致，也不能把短前缀阶段的高效率扩展到所有任务。

## 最接近的相关工作

[On-Policy Distillation](https://thinkingmachines.ai/blog/on-policy-distillation/) 是学生采样状态上的教师稠密监督基线；[Guided-OPD](https://aclanthology.org/2026.emnlp-main.1424/) 混用教师与学生回合来缓解多轮状态偏移，Forge V2.0 则先控制可见轨迹长度；[Verifiable On-Policy Distillation](https://arxiv.org/abs/2611.30325) 用验证反馈约束稠密教师信号，区别于这里不要求 rollout 任务级验真的 MOPD。

## 如何复用或推进 LLM-as-a-Verifier（分析建议）

让学生先访问真实工具状态，在短、中、长三档轨迹上，以相同输入让冻结教师评估约束满足、证据充分性和终态可能性。首先比较固定短前缀、全长与分阶段延长；保留原始状态快照、可见证据和策略回合 ID。候选教师或训练阶段切换后，用独立真值检验评分对齐和后半程漂移，不以教师 token 一致率验收。

## 对 Agent verifier × OPD 实验路线的具体影响（分析建议）

- **score-level on-policy 蒸馏**：复用学生采样与专家按领域路由，对齐的是可校准的 verifier 分布，不直接把 token log-prob 差当奖励；优先逐轨迹长度比较同等预算下的增益。
- **pairwise A/B/T 与序数评分**：在相同检查点比较候选，不在前缀未结算时把未知误标为平局或失败；同时检查排序、序数校准，分开记录真实平局和弃权。
- **程序化/环境真值门控**：原报告在 MOPD 不要求任务级验真；拟复用方案恰需把可执行断言作为独立门控，软专家分数只在已明确的证据定义下进入训练。
- **student-generated critique states**：从末段另采自检与纠错样本，要求引用可重放证据；区分策略回合与旁路总结，防止把后者当作动作监督。
- **高熵分叉保留探索**：短前缀阶段给多条可行分支保留采样配额；低置信或跨专家不一致时不做硬裁剪，避免提前承诺遮蔽可行策略。
- **独立 sealed eval**：把环境种子、隐藏终态断言和收尾任务留在训练外。单列长尾版本错、复核覆盖率和最终副作用，并做模型×harness 的交叉对照，避免把脚手架增益或 evaluator 共适应误算作蒸馏效果。
