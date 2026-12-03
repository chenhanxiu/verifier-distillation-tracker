# AdaOPD: Mitigating Language-Style Gap in On-Policy Distillation for Medical VLM Post-Training

- **作者**：Cheng Wan, Chenjun Li, Haomiao Chen, Rachit Saluja, Fengbei Liu, Johannes C. Paetzold, Qingyu Zhao
- **首次公开日期**：2026-12-01
- **当前版本日期**：2026-12-01（arXiv v1）
- **原始论文**：[arXiv:2612.02892](https://arxiv.org/abs/2612.02892)
- **项目页**：[AdaOPD](https://jornywan.github.io/AdaOPD/)
- **Canonical URL**：https://arxiv.org/abs/2612.02892
- **DOI**：10.48550/arXiv.2612.02892
- **代码**：截至本次检查，论文页和项目页未给出代码仓库

## 一句话结论

AdaOPD 用“同一 student token 在有图像与无图像条件下的 teacher 分数差”分离视觉证据贡献与语言风格偏差，再按偏差大小动态混合 teacher-output SFT 和 OPD，避免标准 OPD 在 student rollout 上通过重复文本获得虚假低损失。

## 真正新增的内容

**论文原文结论**：

- specialist teacher 对 student token 的低概率既可能来自视觉证据冲突，也可能只是措辞/风格不同。
- 对同一 student rollout 再做一次无图像 teacher scoring：有无图像的分数差估计视觉贡献，去掉视觉后的残差刻画 language-style gap。
- 报告生成 teacher 的风格差达到 3.05 nats/token，并主导标准 OPD 信号；重复先前文本反而能减小惩罚，导致 loss 下降但输出退化。
- AdaOPD 在 gap 大时提高 teacher-output SFT 权重，gap 缩小时再转向 on-policy token feedback。

**分析推断**：该分解为 score-level OPD 提供了一个通用诊断：先用“遮蔽关键条件/工具证据”的反事实 teacher pass 估计任务证据贡献，再把剩余差异视为 teacher–student 表达偏差，而不是把全部 logit gap 当成能力差距。

## 核心方法

1. student 从当前策略生成报告或回答。
2. teacher 在完整多模态条件下评分这些 token。
3. 额外移除图像，再由同一 teacher 对相同 token 评分。
4. 完整条件与无图条件之差作为 visual evidence signal；无图条件下 teacher–student 的差距作为 language-style gap。
5. 根据 gap 自适应混合两项：teacher 输出上的 SFT，以及 student rollout 上的 OPD。
6. 随着 student 接近 teacher 风格，训练从覆盖 teacher modes 逐步转向在 student states 上求改进。

## 关键实验结果

**论文报告**：

- 标准 OPD 在放射学报告训练几步内进入重复循环，并低于 offline distillation。
- language-style gap 为 3.05 nats/token；每个 rollout 只增加一次无图像 teacher pass。
- 项目页报告 MIMIC-CXR 的 1/RadCliQ 从标准 OPD 的 0.726 提升到 AdaOPD 的 0.931。
- 在 MIMIC-CXR 和 IU X-ray 上，AdaOPD 的 1/RadCliQ 优于标准 OPD、GKD、offline distillation 和固定 schedule 混合。
- 联合训练报告生成与 VQA 时，AdaOPD 取得比较方法中最高报告分数，并保持 VQA 准确率；也能给只做过 VQA 训练的 student 增加报告生成能力，而标准 OPD 崩溃。

## 证据质量与局限

- **强项**：明确给出机制性反事实评分、量化 gap、退化案例和多种蒸馏基线；另有多任务保留实验。
- **局限**：任务集中于胸片报告/VQA；“无图像”是该领域自然的条件消融，开放 Agent 中如何遮蔽工具证据并不唯一；1/RadCliQ 仍是代理指标，不能替代临床事实核验；代码尚未公开。
- **外推边界**：无条件分数残差可能同时包含语言风格、先验知识和长度等因素，不能自动解释为纯“风格”。

## 最接近的相关工作

- Generalized Knowledge Distillation / standard OPD
- teacher-output SFT 与 fixed-schedule SFT–OPD mixing
- modality ablation、counterfactual scoring
- medical report generation 的 RadCliQ 评估
- style-aware / tokenizer-aware knowledge transfer

AdaOPD 的关键区别不是再提出一种 KL，而是用一次条件消融 teacher pass 在线估计当前 rollout 的监督成分，并据此决定蒸馏方式。

## 如何复用或推进 LLM-as-a-Verifier

**分析建议**：

- 对 Agent state 做两次 teacher verifier 评分：一次含工具证据/环境观察，一次遮蔽该证据；差分作为 evidence-grounded score，残差作为 style/prior score。
- score-level student 不应直接匹配总 teacher gap；可主要匹配证据差分，并用 SFT 或较弱正则吸收表达风格。
- 对 generative verifier，可分别蒸馏“证据支持程度”和“解释表述质量”，避免措辞偏好压过事实正确性。
- 将 repeated critique、冗长格式等退化模式设为独立监控项，而不是假设 OPD loss 会暴露它们。

## 对现有 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：增加 full-context / evidence-masked 双 teacher pass；门控 SFT 与 OPD 的量由残差 gap 决定。
- **pairwise A/B/T 与序数分布**：用证据差分决定 A/B，用残差很大或证据不足标记 T；序数 head 同时输出 evidence 与 style 两个轴。
- **程序化/环境真值门控**：只有遮蔽前后差分与执行真值一致时，才让软 teacher 分数影响梯度大小。
- **student-generated critique states**：对 critique 进行有证据/无证据双评分，筛掉只符合 teacher 文风但不增加可验证信息的 critique。
- **高熵分叉保留探索**：当差异主要来自风格而非证据时，不应把 student 分布强拉向 teacher；保留措辞和策略多样性。
- **sealed eval**：用独立事实抽取器、临床标签或隐藏程序 verifier 验收，避免 RadCliQ/teacher 风格成为训练与评测共同目标。

## 结论边界

论文直接支持在医学 VLM 中分离视觉贡献与语言风格差并自适应混合 SFT/OPD；把“去图像”推广为 Agent 的“去工具证据”反事实属于分析推断，需要逐环境定义遮蔽协议并做 sealed eval。
