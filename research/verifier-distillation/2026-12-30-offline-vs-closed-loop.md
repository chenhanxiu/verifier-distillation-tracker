# When Offline Evaluation Picks the Wrong In-Context Agent

- 作者：Arryanto, Bahiskara Ananda
- arXiv ID：2612.45616
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.45616>
- DOI：<https://doi.org/10.48550/arXiv.2612.45616>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

离线固定历史得分排序不一定能选择部署后的最佳学习型 agent。

## 真正新增的内容与核心方法（原文）

对固定外部收集历史的 next-decision evaluator 与 agent 自产历史的闭环执行分别排序，建模历史分布变化和选择差异。

## 实验结果（原文报告）

BoxingGym peregrines 的离线选中 Qwen3-32B 在 300 新任务误差为在线选择 Phi-4 的 1.7 倍；Dark Room 差 0.51；fault-localization 差0.24 但未过校正显著性门槛；另 15 模型与 bandit 池差≤0.03。10% 全在线预算的 successive halving 回放避免故障定位选错。

## 证据质量与局限（分析）

实验任务与 in-context 学习设置受控，未证明所有静态评估不可用；需查看任务分布。

## 最接近的相关工作或比较基线

离线 policy evaluation、闭环 AI scientist。

## 可复用设计 / 可验证下一步（分析建议）

同任务设置固定正确历史、真实自生成历史、修复历史三臂，报告静态和闭环排序是否一致。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
