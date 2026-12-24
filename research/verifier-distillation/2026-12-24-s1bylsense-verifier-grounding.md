# S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor

- 收录方向：生成式／概率型 Verifier
- 作者：Xu, Yifei；Agarwal, Rakshanda；Nunes, Leonardo de Oliveira；Kıcıman, Emre；Chandra, Ranveer；Chakraborty, Tusher
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.39510
- DOI：https://doi.org/10.48550/arXiv.2612.39510

## 一句话结论

用校准概率决定哪些候选验证器值得追加沙箱取证。

## 核心方法与新增内容

S1 给出关于候选验证器可靠性的概率信号。S2 读取工具和沙箱状态、修订规则并构造对照探测，产出可复用验证器集合。

## 原文实证

AutomationBench 六个企业域上，论文以 ROC-AUC、评分相关性、Best-of-N 选择和在线引导完成率验证，整体超过无需真值轨迹的基线。

## 证据质量与局限

建造阶段可无需真值轨迹，实验衡量仍依赖基准的独立判定。概率校准能否迁移到新域需实测。

## 相关工作

论文对照包括 Veritas、CTT-Exec 和 CodeT。

## 可验证的下一步

冻结证据充分性标签，在相同追加工具预算下比较概率门控、随机复核和按分数阈值复核。
