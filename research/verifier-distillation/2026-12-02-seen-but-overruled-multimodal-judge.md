# Seen but Overruled: Why Multimodal LLM Judges Miss Visual Errors and What Repairs Them

- **作者**：Shuyang Hou, Xuan Qi, Ting Ye, Simon Shaolei Du
- **首次公开日期**：2026-12-02
- **当前版本日期**：2026-12-02（arXiv v1）
- **原始论文**：[arXiv:2612.03224](https://arxiv.org/abs/2612.03224)
- **Canonical URL**：https://arxiv.org/abs/2612.03224
- **DOI**：10.48550/arXiv.2612.03224
- **代码**：论文页未给出公开代码链接

## 一句话结论

多模态 Judge 经常不是“没看到”视觉矛盾，而是内部已有正确视觉证据，却在最终打分时被文本偏好压过；读取 Judge 自身隐藏状态并与原分数融合，比提示它“看仔细”、放大注意力路径或简单校准更有效。

## 真正新增的内容

**论文原文结论**：

- CrossExam 构造 5,713 个四元组：两张配对图像 × 两个分别只对其中一张图为真的回答，从而把 score 分解为视觉证据与 response preference。
- 11 个开源 Judge 和 4 个 API Judge 在 37%–84% 四元组上误判；多数失败中，视觉证据方向已经正确，但文本偏好与之同量或更强。
- 开源 Judge 的线性 hidden-state readout 比其最终 verdict 高 6–41 点，说明可用证据已存在于内部状态。
- 点式协议下，更强提示、route amplification 与 RL debiasing 未稳定修复；将 state readout 与输出分数融合在 6 个 Judge 上均有提升，并可做带风险保证的选择性拒答。

**分析推断**：对 verifier distillation 而言，teacher 的 final score 不是唯一监督面；内部“已感知证据”与最终“决策偏好”应分账，否则 student 可能蒸馏到 teacher 的覆盖错误，而不是其更可靠的 latent evidence。

## 核心方法

1. 用配对图像与配对回答构造反事实四元组，正确排序必须随图像改变。
2. 将 Judge score 表示为 image-dependent evidence 与 image-independent response preference 的组合。
3. 在线性探针、activation patching 和注意力/MLP 路径分析中定位视觉证据如何传至最终 score。
4. 训练轻量 state reader，从 Judge 隐状态恢复反事实正确方向。
5. 将 reader 输出与原 Judge score 融合；同时测试 readout-only、外部 encoder、自检、提示强化、校准和表示干预。
6. 用同一 reader 信号构造 abstention，控制接受样本中的错误风险（限同分布）。

## 关键实验结果

**论文报告**：

- 15 个 Judge 在 CrossExam 上误判 37%–84%；多次失败中 visual evidence 已是正确符号。
- hidden-state 线性 readout 相对 Judge verdict 提升 6–41 点。
- 6 个开源 Judge 的 score+readout fusion 提升 5.5–29.1 点；若 ties 不计作错误，提升仍为 4.3–27.1 点。
- readout-only 提升 9.4–41.5 点；fusion 在自然错误集 VL-RB/PPJD 上也显示转移，但幅度和稳定性依模型、数据集而异。
- 与同标签拟合的外部图文 encoder 或 Judge 自己的零样本一致性自检相比，Judge-state fusion 在六个模型上更好。
- 简单 calibration、likelihood fusion 和 route amplification 的修复幅度通常明显更小，且某些干预会破坏已有正确判断。

## 证据质量与局限

- **强项**：反事实设计能把视觉证据与文本偏好识别开；覆盖开/闭源 Judge、因果路径分析、替代修复法和自然错误转移。
- **局限**：主要修复实验依赖可访问 hidden states 的开源模型；reader 使用 benchmark 反事实标签拟合，可能对构造分布过适配；风险保证仅限同分布；四元组正确性不等同开放式多模态质量。
- **外推边界**：内部状态“可解码”不自动意味着可用于所有任务；论文也显示把信号写回前向过程只在部分模型上达到同等修复。

## 最接近的相关工作

- multimodal LLM-as-a-Judge 与 preference reward models
- counterfactual vision-language evaluation
- probing / activation patching / representation engineering
- selective prediction 与 conformal risk control
- Judge calibration、position/style bias

该工作不同于只统计 Judge 错误率：它通过反事实分解证明“证据被看见但被偏好覆盖”，并比较多种机制修复。

## 如何复用或推进 LLM-as-a-Verifier

**分析建议**：

- teacher verifier 同时输出 final ordinal score、evidence-direction score 与 preference/style score；student 分头蒸馏。
- 对闭源 teacher，可用成对反事实输入近似 latent evidence，而不是依赖 hidden state。
- 将 readout disagreement 作为 T/abstain 信号：latent evidence 支持 A、final score 支持 B 时不强制蒸馏 verdict。
- generative verifier 的 critique 必须引用图像区域、工具结果或环境事实，使 evidence channel 可单独验收。

## 对现有 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：不要只匹配 final Judge score；增加反事实 evidence score，或对“score 与 evidence 相冲突”样本降权。
- **pairwise A/B/T 与序数分布**：A/B 由证据差决定，T 用于 final preference 覆盖 evidence 或 reader 高熵；序数 head 保留完整分布而非硬标签。
- **程序化/环境真值门控**：执行真值覆盖软偏好；若 teacher 已内部编码正确证据但 final verdict 错，训练目标应对齐硬真值。
- **student-generated critique states**：只接纳能指出可验证证据、且反事实交换后方向同步改变的 critique。
- **高熵分叉保留探索**：当 teacher 的 evidence 与 preference 冲突时保留两支，不用单一 verdict 收缩策略。
- **sealed eval**：隐藏反事实配对、冻结 reader，并在自然错误集和分布外环境分别验收；防止 reader 与 CrossExam 模板共适应。

## 结论边界

论文直接支持“多模态 Judge 常有正确内部证据但错误最终加权”；将 hidden-state reader 用于 Agent score-level OPD 属于分析建议，且对 API Judge 需要可观测替代信号。
