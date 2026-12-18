# When Is Accuracy Enough? Verifiers as Replacements versus Verifiers as Tests under Correlated AI Experts

- 收录方向：短线
- 作者：Md Shihabul Islam Shovo, Nishi Kanta Paul, Guanghui Wang
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 12:44:37 UTC（arXiv submission history）
- arXiv ID：2612.28564；DOI：10.48550/arXiv.2612.28564
- 原始论文：https://arxiv.org/abs/2612.28564（v1：https://arxiv.org/abs/2612.28564v1）
- 代码/数据：https://github.com/Shihabul-Shuvo/SDM
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
选择用于复核的 verifier 不能只看单独准确率，应度量它能否检出初判的错误以及误报。

## 核心方法
区分替代初判（采用 verifier 结果）和检测初判（不一致则拒判/人工升级）。Shared Detectability Model 从多 verifier 的共同错误结构建模风险、检测率和 false alarm，并用贝叶斯更新引入新 verifier；若共享结构不成立转独立估计。

## 原文实验结果
MMLU-Pro 11 个 LLM 上，考虑重合错误比最强 competence-based learner 每千题净收益 +6.8；影像任务用 100 标注引入 held-out verifier 后 +3.0/千题。

## 证据质量与局限
在相似模型和有限适配下有效，未见模型架构或家族上不稳定；不是对话 verifier 的直接证据，净收益依赖错误/升级成本。

## 可验证的下一步（分析建议，不是原文结论）
在相同已人工标注案例上，按错误类型构造 A×B 联合混淆矩阵；估计 B 在 A 错误条件下的召回、A 正确时误报与双漏判，比较替代、并行复核、人工升级三种策略。
