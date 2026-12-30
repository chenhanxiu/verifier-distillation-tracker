# VERDICT: Verification-based Diagnosis via Causal Topology for Multi-Agent Failure Attribution

- 作者：Zhao, Zhengan; Wang, Xia; Wu, Kui; Champati, Jaya Prakash; Sprinkle, Jonathan
- arXiv ID：2612.43098
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.43098>
- DOI：<https://doi.org/10.48550/arXiv.2612.43098>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

结构化候选根因排序可以降低 Judge 阅读负担，但不能把诊断相似度称为因果证明。

## 真正新增的内容与核心方法（原文）

从执行 protocol 构造结构因果模型，零生成式调用用文本相似、角色、顺序等给动作评分；然后 shortlist 送 Qwen judge；修正模板 bootstrap 衡量敏感性。

## 实验结果（原文报告）

Who&When 注释辅助设定 agent 64.1%、exact-step 29.3%；规则原因代替人工 56.5/25.5%；top5+7B judge 71.2/40.2%，171 共同完成 trace 输入均长 -47%。

## 证据质量与局限（分析）

不真正执行反事实，也未用图边排名；原 baseline 输入不同、注释辅助可能有答案线索，不能直接作为因果准确率。

## 最接近的相关工作或比较基线

Who&When、Halpern–Pearl 结构因果。

## 可复用设计 / 可验证下一步（分析建议）

把排序仅作为人工复核候选，重要根因通过可重放状态干预及独立标签验证。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
