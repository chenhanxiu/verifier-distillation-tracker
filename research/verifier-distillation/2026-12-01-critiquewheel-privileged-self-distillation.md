# Learning from Failures via Privileged Self-Distillation in VLAs for Autonomous Driving

- **作者**：Milan Ganai, Brett Barkley, Katie Luo, Dragomir Anguelov, Mingxing Tan, Payam Nikdel, Kaylee Burns
- **首次公开日期**：2026-12-01
- **当前版本日期**：2026-12-01（arXiv v1）
- **原始论文**：[arXiv:2612.02720](https://arxiv.org/abs/2612.02720)
- **Canonical URL**：https://arxiv.org/abs/2612.02720
- **DOI**：10.48550/arXiv.2612.02720
- **代码**：论文页未给出公开代码链接

## 一句话结论

CritiqueWheel 把基于真值轨迹生成的失败 critique 作为仅 teacher 可见的特权信息，再用信息瓶颈约束 teacher 不要过度依赖部署时不可见信号；其核心发现是“最强的特权 teacher 不一定是最好蒸馏的 teacher”。

## 真正新增的内容

**论文原文结论**：

1. 从 VLA 自己的失败轨迹中挖掘难例，用 VLM 结合 ground-truth trajectory 生成逐例文本 critique。
2. 失败轨迹与 critique 只进入同容量 teacher；student 仍只看部署时可得输入。
3. 通过相对原始无特权 VLA 的 KL 正则形成 privileged information bottleneck，显式控制 teacher 对特权信息的依赖。
4. 实验证明 teacher 在特权输入下的预测最准确点，与 student 蒸馏后的最优点并不重合。

**分析推断**：这比“用 critique 做额外 SFT 文本”更接近 verifier distillation：critique 不是部署接口的一部分，而是 teacher 的训练时隐变量；瓶颈约束的是 teacher 信号的可蒸馏性，而非只追求 teacher 上限。

## 核心方法

- 用当前 VLA 预测轨迹并按轨迹质量筛出 hard examples。
- critic 读取场景、失败轨迹和真值轨迹，生成诊断性 critique。
- teacher 以 `(部署输入, 失败轨迹, critique)` 为条件学习真值轨迹。
- teacher 损失加入其输出分布到原始无特权策略的 KL；该项上界 teacher 输出对特权信息的条件互信息。
- student 在 hard examples 上匹配 teacher，在 easy examples 上保留标准监督目标；论文同时比较 KD/OPSD 以及 forward/reverse KL。
- 每轮完成后可用新 student 再次挖掘失败并循环蒸馏。

## 关键实验结果

**论文报告**：

- WOD-E2E 测试集上，Privileged SD + information bottleneck 达到 ADE 2.42 m、RFS 8.11；对应无瓶颈版本为 2.48 m/7.99，compute-matched continued SFT 为 2.64 m/7.92。
- WOD-E2E 验证集上，“失败轨迹 + critique”优于只给失败轨迹或未来轨迹描述：ADE 2.95 m、FDE 7.38 m、RFS 8.06。
- NAVSIM 上，Qwen3-VL-2B 的 PDMS 从预训练 86.1 提至 87.0；Gemma-4-E2B 从 84.6 提至 86.7。瓶颈版本在两个 backbone 上都最好。
- 四轮失败挖掘—critique—蒸馏继续带来收益，但后期边际收益下降。
- 论文的目标消融显示 forward-KL KD 总体最强；信息瓶颈在四种 KL/采样组合中均保持或改善 RFS。

## 证据质量与局限

- **强项**：包含多 benchmark、两个 VLA backbone、teacher privilege 消融、KL 方向/采样方式消融和多轮循环；compute-matched continued SFT 是有价值的对照。
- **局限**：主要是自动驾驶轨迹生成，环境与动作空间较专门；WOD-E2E 的 critique 使用真值轨迹，不能证明无真值开放 Agent 中同样有效；论文未展示独立、隐藏的 sealed evaluator；代码尚未在论文页公开。
- **外推边界**：不能据此断言所有 critique teacher 都应向 student 锚定；这里的锚点是同一模型的无特权策略，且奖励指标仍可能与真实闭环安全存在差距。

## 最接近的相关工作

- Learning Using Privileged Information / privileged-information distillation
- on-policy self-distillation 与 Generalized Knowledge Distillation
- ELF-VLA、R²LPL 等从失败或诊断反馈学习的 VLA 方法
- future-aware / oracle-aware trajectory teacher
- Critique-conditioned self-training

区别在于：CritiqueWheel 把“失败诊断”限制为 teacher-only privilege，并单独研究 teacher 可用特权强度与 student 可恢复行为之间的非单调关系。

## 如何复用或推进 LLM-as-a-Verifier

**分析建议**：

1. 把环境终局、程序测试或 sealed replay 生成的错误证据交给 generative verifier，产出 `错误位置—证据—建议` critique。
2. critique 只进入 teacher verifier；student verifier 只看部署时的状态、动作与可公开观察。
3. 加入 teacher-to-unprivileged-anchor KL，防止 teacher 学成“依赖答案泄漏的 oracle”。
4. 同时记录 teacher oracle accuracy 与 student transfer accuracy，避免用前者代替可蒸馏性指标。
5. 让 student 自生成 critique states 后，再由环境证据门控进入 teacher，避免把未验证的自诊断循环放大。

## 对现有 Agent verifier × OPD 实验路线的具体影响

- **score-level on-policy verifier distillation**：应加入 teacher privilege bottleneck sweep，并把 teacher 最优与 student 最优分开选择。
- **pairwise A/B/T 与序数评分分布**：可把同一状态的“无 critique teacher / 有 critique teacher / student”三者分数差建成 A/B/T 或多档序数分布，T 对应特权信息不足或不可蒸馏。
- **程序化/环境真值门控**：critique 必须由可复现终局或轨迹真值触发；硬真值决定错误方向，语言 critique 只补充归因。
- **student-generated critique states**：优先蒸馏“经真值验证、且 teacher 在无特权锚点附近仍能利用”的 critique。
- **高熵分叉下保留探索**：只在被验证失败的分支上增强 teacher，不应对所有高熵状态做全分布收缩；保留未结算分支的质量。
- **独立 sealed eval**：训练 critique、teacher 选择和 student 验收必须使用不同的隐藏轨迹/环境种子，否则多轮失败挖掘容易与 evaluator 共适应。

## 结论边界

论文直接支持“控制 teacher 对特权 critique 的依赖能改善同容量 student 的轨迹蒸馏”；将其推广到文本 Agent verifier、A/B/T 标签或 sealed eval 属于本文分析建议，尚未由论文直接验证。
