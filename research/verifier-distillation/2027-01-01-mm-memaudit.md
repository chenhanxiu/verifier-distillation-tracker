# What Aggregate Accuracy Hides in Multimodal Agent Memory

- 作者：Liang, Congwen；Zhou, Quan；Jiang, Yaoyu；Long, Zijun
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50504 （arXiv:2612.50504v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

聚合准确率会掩盖记忆中多轮错误抵消；需要输入匹配和阶段反事实诊断。

## 新增内容与核心方法（原文）

MM-MemAudit 在同历史 cutoffs、同预算下比较存储与检索，控制图片加载、记录答案 flip；直接提供 ground-truth history 与已完成 state-transition histories 定位 storage/retrieval/reasoning 残余错误。

## 可核实结果（原文报告）

11系统、3 open VLM、4基准；8B WorldMemArena raw frames 平均+0.6 pp却翻转20.8%答案，76.5%在子任务内抵消。仅文本拒判时加载图片在2987留出题较 text-only/always-image +2.8/+1.7 pp；即使给完整状态历史仍有69%–83%错误。

## 证据质量与局限

固定 multi-session trace，非实时自主 closed loop；主要开源 VLM，实时工具恢复需要另测。

## 最接近的公开相关工作

多模态 Agent memory benchmarks、stage diagnosis；增加成对 answer-change 与 gold history。

## 可复用设计或下一步实验（分析建议，非论文结论）

在原始与正确历史两组中对齐 query、token 和工具证据，逐题统计纠正/恶化方向及首个缺失阶段，不以总通过率差直接归因。
