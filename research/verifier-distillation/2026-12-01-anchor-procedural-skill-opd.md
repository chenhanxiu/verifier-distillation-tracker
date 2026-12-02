# Anchor: Amortized KV-Cache Compaction for Procedural Skills

- **作者**：Weixing Wang、Kexin Wang、Benjamin Bergner、Shayan Jawed、Yinghan Zhao、Bei Chen、Jens Lehmann、Cheng Wang
- **首次公开日期**：2026-12-01
- **版本日期**：2026-12-01（v1）
- **原始论文**：https://arxiv.org/abs/2612.02283
- **DOI**：https://doi.org/10.48550/arXiv.2612.02283
- **代码**：截至本次检查未发现公开代码链接

## 一句话结论

ANCHOR 用低权重 reconstruction anchor 约束 on-policy distillation，将长 procedural skill 压进 KV prefix；4× 压缩时在两种 backbone 上恢复完整上下文工具调用忠实度的 65.1% 和 58.9%。

## 真正新增的内容

**论文原文结论**：顺序训练“知识重构”与“指令跟随”会让第二阶段抹掉第一阶段保存的内容；联合保留 reconstruction anchor 能缓解这种遗忘。

**分析推断**：该 anchoring effect 与 verifier 蒸馏的 evaluator drift 同构：只追当前任务分数会丢失先前可核验约束，因此应保留一个不可被后续 OPD 覆盖的证据重构通道。

## 核心方法

1. emitter network 将长工具说明与程序技能摊销为紧凑 KV prefix。
2. 训练主目标用 on-policy distillation 提升真实 student 调用上的工具忠实度。
3. 以低权重 reconstruction objective 持续锚定已压缩知识，避免阶段式训练遗忘。
4. DomainBench 提供 100 个技能、716 个必须读取技能上下文才能回答的任务，并按工具名、参数键、参数值三级评分。

## 关键实验结果

**论文原文**：4× 压缩时，两种 backbone 分别恢复 full-context tool-use fidelity 的 65.1% 和 58.9%，四个基线范围为 5.5%–45.0%。作者还指出部分现有 agent benchmark 即使不给技能上下文也有高分，缺少测量 headroom。

## 证据质量与局限

包含两种 backbone、四基线和细粒度工具调用评分，并针对 benchmark shortcut 做了新数据集。局限是只报告相对 full-context fidelity，仍明显未完全恢复；KV prefix 的跨版本稳定性、长轨迹累积错误和真实环境结果尚未证明。

## 最接近的相关工作

与 on-policy context distillation、KV-cache compaction、procedural memory 和 continual distillation 接近。区别是把低权重重构作为训练全程的 held-on anchor，并专门构造排除“无需技能也能答”的评测。

## 如何复用或推进 LLM-as-a-Verifier

可将 verifier rubric、工具契约和历史环境证据压缩为 prefix，但同时要求重构头恢复关键约束、证据指针和 abstention 条件；压缩 verifier 只有通过三级契约回放才允许参与在线筛选。

## 对 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：主损失拟合 on-policy 评分，anchor 损失维持 rubric/证据重构；联合调权而非两阶段。
- **A/B/T 与序数分布**：分别检验压缩前后每一档概率与 T/abstain 条件，不只比较最终动作。
- **真值门控**：工具名、参数键、参数值以及环境后置条件逐级验真。
- **critique states**：压缩 critique 前保留来源、适用条件和未解决冲突，防止摘要变成无条件规则。
- **高熵探索**：若压缩后分布过尖或关键信息重构失败，回退完整上下文并保留分叉。
- **sealed eval**：必须使用从未参与 emitter 训练的新技能、新 schema 和隐藏参数约束，测压缩 fidelity 与终局成功。