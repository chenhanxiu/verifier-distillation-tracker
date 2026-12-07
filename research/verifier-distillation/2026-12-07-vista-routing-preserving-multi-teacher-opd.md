# VISTA: Efficient Multi-Teacher On-Policy Distillation for Large Language Models via Routing-Preserving Importance Sampling

- 收录方向：长期主线
- 作者：Lingyuan Liu、Mengxiang Zhang
- 首次可核实公开：2026-12-07（arXiv 首次公告，北京时间）
- 版本：arXiv v1；版本提交日期：2026-12-04 UTC
- 原始论文 / Canonical URL：[arXiv:2612.07534](https://arxiv.org/abs/2612.07534)
- DOI：10.48550/arXiv.2612.07534
- 代码：未核实到作者公开代码链接。

## 一句话结论

每个样本保留路由 teacher，再随机调用有非零概率的辅助 teacher，可削减多 teacher OPD 的打分成本并估计全池更新。

## 真正新增的内容（原文）

把路由 teacher 变成控制变量，而非简单丢弃未选专家；对辅助残差做重要性校正，目标是固定当前池与轨迹时的更新。

## 核心方法（原文）

用既定领域路由选择必调专家；根据历史残差设置其他专家调用概率，对抽到的辅助残差按入样概率反权重。论文的无偏结论针对条件化、停止梯度的全池更新项。

## 关键实验结果（原文）

原文在三个任务域/专家的对照中，Qwen2.5 条件下平均每条 1.50 次 teacher 评估、全池为 3 次；相对作者定义的平均全池恢复率为 97.3%。这是相对全池的性能恢复，不是绝对准确率。

## 证据质量与局限

条件无偏不代表低方差，更不保证 teacher 输出正确、稀有冲突可检出，或校准/拒判阈值不变。报告是有限领域与模型族的离线对照，不是 Agent verifier 结果。

## 最接近的相关工作

MiMo/DeepSeek V4 的领域硬路由和 MiniMax Forge V2 的分阶段多 teacher OPD 是实务对照；VISTA 多付出一定辅助调用，用以估计被硬路由舍弃的信号。

## 如何复用或推进 LLM-as-a-Verifier（分析建议）

对规则真值可结算的轨迹保证独立 oracle，不把它当可抽样的辅助 judge；对剩余同任务分叉使用覆盖 A/B/T 与序数桶的固定锚头，再抽辅助 teacher。

## 对 Agent verifier × OPD 实验路线的具体影响（分析建议）

以已结算 on-policy 分叉对照等权全池、硬路由、VISTA 式抽样；记录 propensity、有效样本量、截断后的偏差及每类冲突率。保留高熵、真实平局、student critique 异常的抽样下限；将预算优势和策略收益分开，确保 sealed eval 的 evaluator 不参与采样或打分优化。
