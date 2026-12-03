# Beyond Decodability: Visual-JEV for Auditing Frozen Multimodal Decisions

- **作者**：Zhijie Zhu, Youshan Zhang
- **首次公开日期**：2026-12-02
- **当前版本日期**：2026-12-02（arXiv v1）
- **原始论文**：[arXiv:2612.03252](https://arxiv.org/abs/2612.03252)
- **代码**：[staryzj/jev_visual](https://github.com/staryzj/jev_visual)
- **Canonical URL**：https://arxiv.org/abs/2612.03252
- **DOI**：10.48550/arXiv.2612.03252

## 一句话结论

Visual-JEV 用可训练接口把外部视觉 encoder 的特征写入冻结 Open-JEV 的图像槽位，在不改 backbone、LoRA 与候选打分头的条件下直接输出候选概率；它把“视觉特征能否被解码”推进为“冻结决策器是否真正使用这些证据”。

## 真正新增的内容

**论文原文结论**：

- 不训练新的生成模型，而是把不同外部视觉表示投射到同一个冻结的 27B JEV decision receiver。
- 保持候选评分接口，从而避免先生成 rationale 再解析答案。
- 用 complete-split benchmark、固定权重空间干预、validation-controlled probe 和 label-changing image pairs 审计视觉迁移。
- 空间对应关系有助于迁移，但最终准确率还取决于 frozen receiver 如何利用证据，单纯“特征可解码”不足以证明决策使用。

**分析推断**：该架构是“冻结 verifier + 可替换感知接口”的原型。它适合测试 student verifier 是否能复用同一 ordinal/candidate head，也能把 encoder 改动与决策头改动解耦。

## 核心方法

- 选择一个外部视觉 encoder（LLaVA-OneVision、InternVL、Qwen3-VL、SigLIP2 等）。
- 只训练 adapter，把 encoder feature 对齐到 Open-JEV 的 image slots。
- 冻结 Open-JEV backbone、已有 LoRA 与 candidate-scoring head。
- 对固定候选集输出概率，不做 autoregressive answer/rationale decoding。
- 用 spatial intervention 与 label-changing pairs 检查成功是否依赖正确视觉位置和证据使用。
- 代码仓库提供固定 26,325 题 manifest、四种 interface checkpoint、评测脚本、hash 与复现审计材料。

## 关键实验结果

**论文报告**：

- 多个 VQA benchmark、四种 encoder 上，相对各 encoder 原始输出的平均相对准确率提升 40.31%。
- 在 full matched timing benchmark 上，相对显式 rationale generation 的平均端到端延迟加速 11.61×。
- 保持空间对应关系能改善 transfer；但某些 encoder/任务仍受 frozen receiver 使用方式限制。
- 公开仓库还记录早期 cross-backbone 研究中 21/32 系统比较提升、29/36 adapter cell 中 nonlinear+CE 优于 linear+CE；这些历史结果使用不同 head/checkpoint，不能与当前 frozen-27B 主结果混为一谈。

## 证据质量与局限

- **强项**：冻结 receiver 能隔离视觉接口变量；有完整 split、空间干预、held-out confirmation、固定 manifest、hash 和源代码。
- **局限**：以固定候选 VQA 为主，不等价于开放式 Agent action/value 评估；adapter 训练仍使用任务标签；“相对准确率 +40.31%”可能掩盖不同任务的绝对基线；11.61× 比较的是直接候选决策与 rationale generation，两者输出能力不完全相同。
- **复现注意**：仓库同时保留历史架构结果，论文主结论应以 frozen-receiver release 为准；部分 gated weights、原始图像和 feature cache 需使用者自行取得。

## 最接近的相关工作

- Open-JEV / JEV-style candidate scoring
- frozen decoder/receiver 与 soft-prompt/feature adapter
- multimodal probing 和 visual representation transfer
- rationale-free classification 与 generative verifier
- spatial intervention / label-changing counterfactual pairs

区别在于目标不是证明视觉表征“能被线性读出”，而是把它接入冻结决策模型并审计该模型是否把证据用于候选判断。

## 如何复用或推进 LLM-as-a-Verifier

**分析建议**：

- 冻结统一 Judge/ordinal head，只训练不同 observation encoder 的 adapter，比较接口而非同时改变 verifier。
- 对 Agent 工具输出，可把结构化状态、截图和日志映射到同一 candidate slots，输出 A/B/T 或多档序数概率。
- 使用 label-changing counterfactuals：改变环境事实但保持文本候选，检查 verifier 概率是否随证据翻转。
- 将 candidate probability 作为低延迟在线路由器；复杂 generative verifier 只处理低 margin 或高熵样本。

## 对现有 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：可固定 receiver，用 adapter 把 student state 映入同一 score space，减少 teacher/student tokenizer 与表征不一致。
- **pairwise A/B/T 与序数分布**：JEV candidate head 天然输出候选概率；新增 T/abstain candidate，并用排序与校准指标验收。
- **程序化/环境真值门控**：用 label-changing environment pairs 检查概率是否响应真值，而非只识别视觉风格。
- **student-generated critique states**：将 critique 作为另一路 interface 输入，比较它是否增加真值条件下的 decision margin。
- **高熵分叉保留探索**：高熵或接口间分歧样本路由到 generative verifier，不在冻结 head 上强制塌缩。
- **sealed eval**：冻结 receiver、adapter 选择准则和候选顺序；用隐藏 counterfactual pairs 验证证据敏感性及跨 encoder 泛化。

## 结论边界

论文直接支持外部视觉表征接入冻结 JEV 决策器并在候选 VQA 上提高准确率/降低延迟；将该接口扩展到长时程 Agent 状态和 OPD 属于分析建议，尚缺开放动作空间验证。
