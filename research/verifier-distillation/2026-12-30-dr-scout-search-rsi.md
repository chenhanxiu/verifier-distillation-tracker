# Dr. Scout: Teaching Self-Evolving Search Agents Where to Search Next

- 作者：Wang, Zhongan; Zhou, Zhenglin; Wu, Zhiliang; Li, Kun; Fan, Hehe
- arXiv ID：2612.42089
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-25（UTC）
- 版本：v1，2026-12-25（UTC）
- 原文：<https://arxiv.org/abs/2612.42089>
- DOI：<https://doi.org/10.48550/arXiv.2612.42089>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 1 — Agent Evaluation / RSI

## 一句话结论

利用已失败搜索轨迹的分支纠正训练检索 policy 和 verifier。

## 真正新增的内容与核心方法（原文）

Wikipedia 构题后以参考答案监督搜索；失败时回到历史同一处，一次生成多个替代查询并隔离探索。成功分支从被修改的 turn 开始蒸馏，正负分支训练 test-time verifier 选择回搜。

## 实验结果（原文报告）

四共享 backbone 的 greedy 比 Dr. Free 平均 +2.0 exact-match 点，主要在多跳问题；test-time verifier 在六 backbone 平均再 +2.4 点。

## 证据质量与局限（分析）

正确答案标注适用于开放检索的子空间，分支成功不等于完整来源证据；须在独立题集验证。

## 最接近的相关工作或比较基线

Dr. Free、自进化搜索 RL、分支搜索。

## 可复用设计 / 可验证下一步（分析建议）

在相同失败点做改查询与不改查询的配对回放，用独立 evidence recall 和答案正确率验证修复。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
