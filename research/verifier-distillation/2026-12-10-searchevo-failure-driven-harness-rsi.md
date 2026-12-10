# Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement

- 收录方向：长期主线｜RSI
- 作者：Xikai Liu、Chunyang Li、Yingxin Li、Kaiyu Jiang、Bin Wen、Tingting Gao
- 首次可核实公开：2026-12-10（论文 arXiv 新提交公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-09 16:17:22 UTC
- 原文：[arXiv:2612.15230](https://arxiv.org/abs/2612.15230)
- DOI：10.48550/arXiv.2612.15230
- 代码或数据：正文未提供已核实的 SearchEvo 实现。

## 一句话结论

SearchEvo 冻结模型权重，用失败轨迹诊断驱动脚手架改动，并在独立盲测中验证迁移。

## 新增内容与核心方法

作者将系统拆成七层。沙盒、无缓存网关和固定版本评判器属于锁定层，可演化层按因果顺序组织。Evolver 聚类弱任务的失败模式，从可疑层提出单层为主的候选，提前写明预期改变的行为和指标，再用逐任务对照决定接受、回滚或升级验证。空输出和超时计零，避免成功样本偏差。

## 结果与证据局限

论文在三个冻结骨干上，仅用 DRACO 的 25 条练习任务演化。对 76 条 ResearchRubrics 盲测任务，S0 到 S4 的分数分别增加 12.6、11.7 和 15.9 分。另将域内盲测和域外基准与候选选择隔离。报告生成指标仍依赖模型 Judge，实时网页也会漂移，当前证据集中在文本检索与报告生成（§4、§5.2、§6）。

## 最接近的工作与下一步

[HarnessEvolve](https://arxiv.org/abs/2609.00829) 从参考轨迹学习脚手架改动，[Meta-Harness](https://arxiv.org/abs/2603.28052) 端到端搜索脚手架配置。SearchEvo 在文本搜索环境中以固定评判端和逐层诊断约束候选变更。可在独立盲测中比较单层编辑与不限层编辑，固定模型、预算和 Judge，同时记录成功率、每任务调用数及回滚次数。
