# Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents

- 作者：Xi, Suyang；Hu, Songtao；Wang, Shansong；Safari, Mojtaba；Hu, Mingzhe；Xie, Qiyi；Yang, Chenxi；del Balzo, Luke；Chen, Zhaolin；Yang, Xiaofeng
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.41292](https://arxiv.org/abs/2612.41292)
- 代码/数据：未核实独立公开地址。
- 收录方向：主线 1｜Agent Evaluation RSI 系统构建

## 一句话结论

临床决策 Agent 的闭环不仅修正目标错误，而且用安全门控和锁定测试集检查新增错误。

## 新增内容与核心方法

沙盒中的元 Agent 修订决策程序与自身修复流程，在保留患者样本上检查安全门槛；最终锁定测试患者，另将原始与演化后的修复器迁移到新 Agent。

## 原文实验结果

2400 名患者的实验，错误率从 32.6% 降至 23.3%；新增错误为 10.1%，基线重跑为 9.7%；在新 Agent 上两种修复器的错误减少分别为 7.3 和 10.5 个百分点。

## 证据质量与局限

论文结果来自特定回顾性任务与安全定义，不构成临床部署验证；新增错误仍存在，平均增益不能代替个体回归检查。

## 最接近的相关工作

Darwin Gödel Machine、harness 自改进和回归门控；将新增错误作为与目标分数分离的检验。

## 可验证的下一步（分析建议，非论文原文结论）

每次修复同时报告纠正旧失败、破坏旧成功两张转移表，并以独立保留集、固定回归门槛和一次锁定终测验收。
