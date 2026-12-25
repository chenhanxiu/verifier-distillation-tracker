# Titrate: Evaluating LLM agents with fewer executions

- 作者：He, Junda；Sun, Zhensu；Shi, Yuling；Yang, Zhou；Lo, David
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.40453](https://arxiv.org/abs/2612.40453)
- 代码/项目/数据：[https://github.com/JundaHe/titrate-replication](https://github.com/JundaHe/titrate-replication)
- 收录方向：短线

## 一句话结论

用历史重复运行估计停止规则，在目标误差下有选择地分配重复执行，而不是每题同样重跑。

## 核心方法

利用历史完整多次执行结果回放选择停止规则，提供 conformal 变体和随机基线；在六个 benchmark 上比较估计误差与重复成本。

## 原文实验结果

论文报告目标 95% 覆盖率的实际范围约 91–97%，在相近估计误差下，自适应重复分配节约约 20% 执行。

## 证据质量与局限

校准依赖历史数据的可交换性，随机划分的覆盖不能保证模型或题目分布变化之后仍成立。

## 可验证的下一步（分析建议，非论文原文结论）

保留一个新的固定配置批次，以同样执行预算比较均匀重跑与高方差题优先策略；检查实际置信区间覆盖率、估计误差和资源消耗。
