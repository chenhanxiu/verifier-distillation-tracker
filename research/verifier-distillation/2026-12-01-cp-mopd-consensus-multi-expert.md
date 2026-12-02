# CP-MOPD: Consensus Policy-Guided Multimodal Multi-Expert On-Policy Distillation

- **作者**：Qinxuan Wang、Shuo Tang、Zheyu Zhang、Yijing Yang、Han Shu、Chuang Wang、Peipei Yang、Mingyu Zhang、Jie Hu、Shiming Xiang
- **首次公开日期**：2026-12-01
- **版本日期**：2026-12-01（v1）
- **原始论文**：https://arxiv.org/abs/2612.01698
- **DOI**：https://doi.org/10.48550/arXiv.2612.01698
- **代码**：截至本次检查未发现公开代码链接

## 一句话结论

CP-MOPD 不为整条轨迹固定一个 teacher，而是在每个 token 选择最匹配的专家，再以跨专家共识和正向能力对齐过滤监督；约 60% token 被屏蔽时性能仍能提升。

## 真正新增的内容

**论文原文结论**：方法把“谁来教”和“这个 token 是否值得教”同时做成动态决策，允许不同专家在同一条 student-generated trajectory 内交错监督。

**分析推断**：对多 verifier 系统而言，关键不是平均专家分数，而是把专家能力、方向一致性与监督可靠性联合建模；这直接对应 score-level OPD 的逐状态路由。

## 核心方法

1. 估计每位专家在目标能力上的专长以及其 teaching direction 与当前 student 状态的对齐度。
2. 每个 token 选择专长与方向最匹配的专家。
3. 仅保留跨专家 teaching consistency 较高且与专长正向对齐的监督。
4. 用两个分别擅长全局 STEM 视觉推理与局部细节识别的 MLLM teacher 蒸馏 Qwen3-VL-4B/8B，并让局部专家使用可恢复的 privileged visual information。

## 关键实验结果

**论文原文**：Qwen3-VL-4B 和 8B 在视觉 STEM、细粒度感知和通用视觉理解上均相对基座稳定提升；即使屏蔽约 60% token-level supervision，蒸馏表现仍改善，说明监督质量比密度更关键。摘要未给出各基准绝对分数。

## 证据质量与局限

包含两个 student 尺度、多能力域和明确的高比例 masking 分析，支持 token 级筛选机制。局限是教师只覆盖两个多模态专长，未验证更多冲突 verifier、长时程 Agent 环境或跨模型族校准；“共识”也可能放大相关错误。

## 最接近的相关工作

与 multi-teacher OPD、verifier-gated OPD、跨专家蒸馏和 consensus filtering 最接近。区别在于同时进行逐 token 专家选择与一致性屏蔽，而不是轨迹级选择单一 teacher 或简单平均。

## 如何复用或推进 LLM-as-a-Verifier

把每个专家替换成 outcome、process、safety、evidence 等 verifier，并把“专长对齐”定义为该 verifier 在 sealed calibration set 上的局部可靠性；共识只作为软证据，程序化真值拥有否决权。

## 对 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：实现 per-state/per-token verifier router，比较固定 teacher、最强 teacher、平均与 CP-MOPD 式路由。
- **A/B/T 与序数分布**：保留各 verifier 的完整分布；若方向不一致或 T 概率高，则 mask 而非强行投票。
- **真值门控**：执行 oracle 与环境状态检查作为不可覆盖的 hard gate，专家共识只控制软更新幅度。
- **critique states**：根据 critique 类型路由到对应专家，并要求证据指针与修复后的执行复验。
- **高熵探索**：在专家不一致处减少监督密度，避免把少数有效分支压掉。
- **sealed eval**：按能力域、专家家族和分歧强度分层，检验路由器是否只学会 evaluator 身份或表面风格。