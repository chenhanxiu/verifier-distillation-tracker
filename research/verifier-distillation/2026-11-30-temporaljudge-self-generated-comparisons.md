# From Knowing to Judging Temporal Relations in Video LLM-as-a-Judge via Self-Generated Comparisons

- **作者**：Jiho Choi；Inha Kang；Seojeong Park；Seungjun Yu；Hyunjung Shim
- **首次公开日期**：2026-11-30
- **版本日期**：2026-11-30（v1）
- **原始论文**：https://arxiv.org/abs/2611.41711
- **代码链接**：论文元数据未提供公开代码链接

## 一句话结论

**论文原文结论**：Video LLM 隐状态虽包含时序信息，单条 claim 评分却主要反映事件内容；TemporalJudge 用内容保持、顺序重排的自生成对比监督显著改善时序判断。

## 真正新增的内容

论文区分“模型知道事件顺序”和“Judge 分数能表达顺序”两件事，并将失效拆成同视频内顺序偏好弱、跨视频共享分数偏置。它用最小对照式 pair 构造监督，而不是增加人工时序标签。

## 核心方法

从视频的时间段生成置信过滤描述，构造真实时序 claim 与事件内容完全相同但顺序重排的负例；在同一视频内比较，抵消跨视频 offset。另加 content anchor 保持对事件内容错误的敏感性。训练无需人工 claim 或时序标签，推理时仍独立评价单条 claim。

## 关键实验结果

**论文原文**：跨多个 Video LLM 和 benchmark，TemporalJudge 持续提升时序关系判断，且可迁移到粗粒度 temporal localization 和连接词式时序 claim。公开摘要未给出统一数字、种子或置信区间，因此不补造量化幅度。

## 证据质量与局限

表示探针、分数分解和受控负例使机制分析较清晰；跨模型/基准与迁移任务提供一定外部效度。局限是监督由模型自生成并经模型置信过滤，可能遗漏其共同盲区；内容保持不保证语义自然性，且视频时序不等于一般 Agent 的因果/权限约束。

## 最接近的相关工作

LLM-as-a-Judge、contrastive verifier training、counterfactual pair generation、MAWILE 不变性审计、Temporal relation verification、self-generated critique data。

## 如何复用或推进 LLM-as-a-Verifier

为 Agent 轨迹构造内容保持的反事实 twins：固定动作和观察集合，只交换关键步骤顺序、权限获得时点或前置条件。让 verifier 学会区分“元素都正确”与“执行顺序正确”，并用环境回放确认反事实标签。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—pairwise A/B/T**：用最小顺序对构成 A/B；若环境不支持唯一顺序或两者均可行，则标 T。
- **分析推断—student-generated critique states**：critique 应指出具体时序约束和证据位置，而非只复述事件内容。
- **分析推断—程序真值门控**：DFA/LTL/工作流契约验证顺序标签，生成式 verifier 学习解释和泛化。
- **分析推断—sealed eval**：保留人工或程序生成的未见顺序扰动集，防止自生成负例与 Judge 共适应。
