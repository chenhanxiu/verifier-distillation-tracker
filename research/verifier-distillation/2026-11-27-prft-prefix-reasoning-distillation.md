# PRFT: Prefix Rejection Fine-Tuning for Multimodal Reasoning Distillation

- **作者**：Binjie Zhang；Jiahao Tang；Alex Jinpeng Wang；Mike Zheng
- **首次公开日期**：2026-11-27
- **版本日期**：2026-11-27（v1）
- **原始论文**：https://arxiv.org/abs/2611.37223
- **代码链接**：论文元数据未提供公开代码链接

## 一句话结论

**论文原文结论**：PRFT 从未完成 teacher 轨迹中回收已经形成正确视觉推断的 prefix，只监督信息段并清除重复尾部，在两种 student 尺度上同时提升准确率并约减半思考 token。

## 真正新增的内容

标准 RFT 按终局答案筛轨迹，未完成但前缀正确的样本会被全部丢弃；全轨迹 SFT 又会模仿视觉歧义引发的重复自检尾部。PRFT 把“已获得关键证据”和“能否顺利终止”拆开，在 prefix 级做奖励探测和信用截断。

## 核心方法

Prefix Reward 以一次探测读取缓存 teacher prefix state，判断早期推理是否已指向正确答案；Prefix Credit Assignment 只保留有效推理前缀，删除重复尾部，再拼接干净的 stop-and-answer transition 进行 SFT。

## 关键实验结果

- Qwen3.5-4B 相对标准 RFT 的自然准确率从 **68.0% 提升到 74.7%（+6.7）**。
- Qwen3.5-9B 从 **70.8% 提升到 75.5%（+4.7）**。
- 思考 token 减少约 **1.97×–2.25×**。
- **论文原文**：优势覆盖不同 student 尺度、域内/域外科学 VQA，以及零样本图表和数学基准，并超过所比较的 SFT 变体与在线 RL 基线。

## 证据质量与局限

跨尺度与跨域结果支持方法不是单一数据集技巧，但核心场景仍是多模态推理蒸馏，不是长时程工具 Agent。Prefix Reward 是否依赖 teacher 隐状态可访问性、探测器是否校准、截断是否删除后续纠错机会，公开摘要未充分回答。

## 最接近的相关工作

Rejection Fine-Tuning、reasoning distillation、prefix supervision、process reward/step credit、early-exit probing、student-generated critique state。

## 如何复用或推进 LLM-as-a-Verifier

对 Agent 轨迹不再只按终局成功筛样本：在每个工具返回或证据更新点探测“当前状态是否已经满足关键义务”，把有效 prefix 蒸馏给 student；但 stop-and-answer 必须由环境检查器确认，不让隐藏状态探针单独决定终止。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—score-level OPD**：把 prefix reward 作为逐状态蒸馏权重，并与终局环境奖励分账，避免失败尾部抹掉早期正确决策。
- **分析推断—student-generated critique states**：仅在 critique 后的环境状态或程序断言改善时保留该 critique；重复自检尾部不写回训练集。
- **分析推断—A/B/T**：正确证据已形成但终局未完成的 prefix 应标为 T/可恢复，而不是 B；明确错误证据才标 B。
- **分析推断—高熵探索**：截断只用于训练监督，不应在线删除尚可能纠错的分支；保留一组未截断探索对照。
- **分析推断—sealed eval**：在 teacher probe 不可见的冻结任务上评价，并单独报告过早停止率。
