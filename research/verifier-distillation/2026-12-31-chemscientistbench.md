# ChemScientistBench: can AI agents work as computational chemists?

- 作者：Li, Fangyuan；Chen, Hongyi；Ge, Lingli；Zhong, Zhiyan；Li, Dong；Li, Jiaxin；Liu, Jianxing；Qi, Biqing；Li, Yuqiang
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.48285 （arXiv:2612.48285v1）
- 公开代码/数据：https://github.com/lfy-123/ChemScientistBench
- 收录方向：主线 4：职业 benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

科学 Agent 需要根据可重复计算证据验收结论，而不是仅看计算是否运行成功。

## 新增内容与核心方法（原文）

40道文献源开放计算化学研究题，作者重新计算文献事实作为参考；同预算下自主研究 vs 给参考研究计划，评估论文级结论、计算证据与关联；专业工具和分项 rubric。

## 可核实实验结果（原文报告）

14 agents 自主研究均分13.54–64.67/100；计算任务成功率均值82.45%，与科学分数 Spearman 0.22。6 agents 提供计划均分40.21→49.42，仍缺关键证据或越界推断。

## 证据质量与局限

题数和学科覆盖有限，计算近似与科学结论可能非唯一；模型 judge 需专家校验，结果不代表真实前沿发现能力。

## 最接近的公开相关方向

Chemistry agent 和科学推理/自动研究 benchmarks；区别是文献复算、结论与证据双验收而非预定研究方案。

## 可复用设计或下一步实验（分析建议，并非论文结论）

拆分计算可执行、证据充分及结论一致三个 gate；给专家审查不同合法研究路径，并使用保留文献跨题复测。
