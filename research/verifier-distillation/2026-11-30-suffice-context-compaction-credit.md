# SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation

- **作者**：Xiangyuan Xue；Yifan Zhou；Shengji Tang；Zidong Wang；Zeyu Lu；Zhenfei Yin；Wanli Ouyang
- **首次公开日期**：2026-11-30
- **版本日期**：2026-11-30（v1）
- **原始论文**：https://arxiv.org/abs/2611.41420
- **代码链接**：论文元数据未提供公开代码链接

## 一句话结论

**论文原文结论**：SuffiCE 延迟应用摘要，先在原始上下文取得 reference actions，再比较这些动作在原始与压缩上下文下的似然，为长轨迹摘要生成稠密局部奖励并克服冷启动。

## 真正新增的内容

现有 context-compaction Agent RL 只有稀疏终局奖励，失败时无法区分是摘要遗漏/错误，还是后续决策错误。SuffiCE 直接估计压缩状态对未来动作后缀的兼容性，把 summary quality 与 policy failure 分账。

## 核心方法

在训练时推迟摘要生效，让 Agent 先用未压缩上下文产生后续 reference actions；随后分别计算这些动作在原始上下文和压缩上下文下的似然，以 compatibility score 作为摘要的局部奖励。该信号不需要额外人工监督。

## 关键实验结果

**论文原文**：在多项 benchmark 与多种 backbone 上，SuffiCE 超过全部比较基线，并解决从零学习摘要模式的冷启动问题。公开摘要未提供逐项数值、种子或置信区间，因此此处不补造量化结论。

## 证据质量与局限

方法针对长时程 Agent 的真实信用分配难题，且跨 benchmark/backbone；但 compatibility 衡量的是“能否复现原上下文动作”，不是任务最优性。若原动作本身错误，局部奖励会保留错误；策略似然也可能偏好表面模仿而非因果充分信息。

## 最接近的相关工作

Agent context compaction、memory summarization RL、process reward、counterfactual/deferred evaluation、DENSE 轨迹压缩与 suffix-level credit assignment。

## 如何复用或推进 LLM-as-a-Verifier

把 compacted summary 当作 student-generated critique/memory state；除动作似然外，再用环境回放检查未完成义务、权限、关键实体和可恢复性是否保留。生成式 verifier可解释哪些证据缺失，硬检查器负责准入。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—student-generated critique states**：对每个摘要状态执行 deferred replay；只有能支持关键 reference actions 且通过环境断言的摘要才进入训练集。
- **分析推断—score-level OPD**：suffix compatibility 可作为局部分数幅度，但动作正确性仍由终局/阶段真值决定。
- **分析推断—A/B/T 与序数分布**：比较原始与压缩上下文下的动作分布；兼容但证据不充分的摘要标 T，而非直接判优。
- **分析推断—高熵探索**：reference actions 应来自多个可行分支，避免压缩器只保留单一路径并抹去探索。
- **分析推断—sealed eval**：在未参与摘要训练的任务和新工具 schema 上冻结回放协议，检查 compactor 与策略共适应。
