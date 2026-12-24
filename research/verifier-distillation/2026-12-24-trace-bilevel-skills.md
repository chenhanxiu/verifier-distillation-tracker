# Trace Bilevel Skills: Learning Reusable Agent Skills from Execution Traces

- 收录方向：评测驱动的 Agent 递归自我改进
- 作者：Ma, QingChang；Ma, Hui；Xing, Fei；Xu, Yang；Jiao, Yang
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.38377
- DOI：https://doi.org/10.48550/arXiv.2612.38377

## 一句话结论

用下游表现决定保留哪些轨迹和怎样修改技能。

## 核心方法与新增内容

上层选择有互补价值的轨迹，下层在证据来源与编辑兼容约束下协调增删改。仅在开发样本上优化，测试时冻结技能库。

## 原文实证

论文表 1 在七个子任务中六项最优，平均 73.5，相对最强对照 ReCreate 高 5.9%；AppWorld 使用官方 Normal 和 Challenge 留出切分。

## 证据质量与局限

子任务得分口径不同；技能编辑集固定，无法检验上线后持续漂移。反思模型或自动评测出错会影响选样。

## 相关工作

ReCreate 是作者比较的最强基线，AppWorld 衡量状态型工具任务。

## 可验证的下一步

拆分随机选轨迹、按失败频次选轨迹、按下游贡献选轨迹三组，冻结技能库后用相同预算复测。
