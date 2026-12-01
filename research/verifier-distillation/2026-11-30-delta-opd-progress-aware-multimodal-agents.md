# Progress-Aware On-Policy Distillation for Multimodal Agents

- **作者**：Meng Yang；Rongxue Li；Shurui Li；Hao Zhou；Yongliang Tao；Lulu Hu；Bin Yang；Zhao Xu；Weihua Luo；Bowen Xu
- **首次公开日期**：2026-11-30
- **版本日期**：2026-11-30（v1）
- **原始论文**：https://arxiv.org/abs/2611.40952
- **代码链接**：代码随补充材料提供；论文元数据未给出独立仓库链接

## 一句话结论

**论文原文结论**：Δ-OPD 根据 student 的实际任务进展切换 reverse/forward KL，并屏蔽已成功轨迹中的低进展续写，使 OmniGAIA 准确率由 40.8% 提升到 45.4%，预算耗尽率由 15.3% 降到 9.8%。

## 真正新增的内容

标准 OPD 对 student 访问的所有状态使用统一目标，但长时程多模态 Agent 会出现“低进展续写”：继续搜索或调用工具，却没有提高答案就绪度。Δ-OPD 将 teacher 对齐强度与 student 在当前交互后实现的进展绑定，而非仅看 token 分歧或策略熵。

## 核心方法

作者用逐步 **answer readiness** 变化量衡量进展。对有进展的交互保留 reverse KL；对低进展交互改用 forward KL，扩大 teacher 支持的替代动作覆盖。若轨迹最终验证成功，且当前 readiness 已超过该轨迹的成功答案参考值，则屏蔽低进展续写损失。方法只使用 student-generated trajectories，不增加 rollout，也无推理时开销。

## 关键实验结果

- 在 OmniGAIA、VideoDR、VisualSimpleQA 上，Qwen3.5-4B 与 2B student 的平均准确率均优于标准 OPD。
- OmniGAIA 上，4B student 从 **40.8% 提升至 45.4%**。
- 预算耗尽率从 **15.3% 降至 9.8%**，相对下降 **35.9%**。
- 消融显示，forward KL 应用位置比其总体频率更重要；readiness masking 还能进一步增益。

## 证据质量与局限

**论文原文**：跨三项多模态任务、两个 student 尺度且含消融，证据与长时程 Agent 较贴近。局限是 answer readiness 依赖参考答案支持度；开放式任务、动态目标或无唯一答案场景不一定可直接计算。摘要未报告完整种子区间，低进展也可能是必要的信息收集阶段。

## 最接近的相关工作

标准 OPD、forward/reverse KL 门控、Progress-Aware Distillation、R2-OPD、Adaptive FastOPD，以及长轨迹预算耗尽和阶段信用分配研究。

## 如何复用或推进 LLM-as-a-Verifier

把 answer readiness 换成多维 verifier state：目标满足度、证据充分度、未完成义务、可恢复性和环境进展。由 verifier 输出进展分布及置信度，再决定蒸馏方向；环境断言应优先于模型估计。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—score-level OPD**：从统一损失升级为状态条件化 FKL/RKL；权重由“验证后进展增量”决定，而非只看 teacher–student KL。
- **分析推断—A/B/T 与序数分布**：正进展、停滞、证据不足分别对应 A/B/T 或序数分布，避免把必要探索误判为失败。
- **分析推断—高熵分叉**：低 readiness 但高信息增益的分支应保留探索配额，不可仅凭短期进展剪枝。
- **分析推断—sealed eval**：冻结 readiness estimator，并用独立环境完成率和预算耗尽率验收，防止进展模型与 student 共适应。
