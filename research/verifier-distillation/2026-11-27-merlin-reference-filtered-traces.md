# MERLIN-DDx: Learning Clinical Diagnostic Reasoning from Reference-Filtered Traces

- **作者**：Jan Frick；Dennis Fast；Conor Fallon；Konstantin Schlüter；Roseli Neuschäfer；Jonas Antonio Cittadino；Felix Gers；Alexander Löser
- **首次公开日期**：2026-11-27
- **版本日期**：2026-11-27（v1）
- **原始论文**：https://arxiv.org/abs/2611.37309
- **代码链接**：https://github.com/DATEXIS/merlin
- **发表信息**：ACL 2027 Findings

## 一句话结论

**论文原文结论**：MERLIN-DDx 用外部医学参考和真实出院结局逐阶段过滤生成推理轨迹；相对同病例、同标签但无轨迹的控制，带来 1.7–6.9 个 macro-F1 点增益。

## 真正新增的内容

论文构造了“生成—逐阶段验证—过滤—蒸馏”闭环，并用 case-matched label-only 对照隔离轨迹监督本身的贡献，而不是把新增病例或标签信息误算为 reasoning trace 的收益。

## 核心方法

四阶段 generator-verifier pipeline 在真实入院记录上生成结构化鉴别诊断轨迹；每个中间步骤同时对照 WikiDoc 外部参考与 MIMIC-IV 记录的患者结局打 verifier 分。最终得到 10,400 次入院、124,510 个阶段记录，其中 117,580 条带 verifier score，并用于微调 Qwen3 0.6B–32B。

## 关键实验结果

- 临床医生在审查样本中确认参考诊断的比例为 **77%**，标注者一致性 **κ=0.91**。
- 相对同病例、同 gold code 的 label-only 控制，所有尺度的 macro-F1 增益为 **1.7–6.9 点**；micro-F1 并非持续提升。
- 8B 数据消融显示 verifier 过滤越严格，macro-F1 越高，但保留轨迹越少。
- 增益覆盖所有频率层，低频代码提升更大但仍未解决。

## 证据质量与局限

真实医院数据、双参考、临床复核和 case-matched 对照使证据较强；macro/micro 分歧和严格度—覆盖率权衡被如实报告。局限是 WikiDoc 覆盖与出院诊断并非完美因果真值，临床场景不可直接外推到通用 Agent；77% 参考确认率也说明 teacher gate 仍有噪声。

## 最接近的相关工作

合成 CoT/trace distillation、process verifier filtering、outcome-grounded critique、MedSNIP、程序真值门控数据飞轮、label-only matched controls。

## 如何复用或推进 LLM-as-a-Verifier

把 Agent 长轨迹拆为阶段记录，每段输出结构化状态、证据指针和未完成义务；先由环境/API/程序断言验真，再让 LLM verifier 评分解释质量。训练时保留与相同任务/终局标签匹配的 label-only 对照，测量 critique/trace 的真实增量。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—程序/环境真值门控**：采用双锚点：外部知识/规范验证局部事实，环境结算验证最终结果；两者冲突进入 T。
- **分析推断—student-generated critique states**：只接纳带证据指针且通过阶段断言的 critique，记录过滤严格度与覆盖率曲线。
- **分析推断—score-level OPD**：verifier score 可作样本权重，但不得替代硬 gate；需比较“同任务同终局标签、无 trace”控制。
- **分析推断—序数分布**：同时报告宏观稀有失败与总体成功，避免 micro 指标掩盖长尾错误。
- **分析推断—sealed eval**：冻结未参与生成/过滤的病例或环境，独立重算真值，防止 generator 与 verifier 共同适配 WikiDoc 模式。
