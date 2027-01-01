# Robust-RSI: Fault Repair in Autonomous Model Training for Recursive Self-Improvement

- 作者：Chen, Zeyi；Cai, Enqi；Yu, Weifan；Ding, Zihan；Zhang, Lejun；Liu, Xianyang；Guo, Zihan；Yang, Fan；Feng, Qian；Wang, Guanchu；Chen, Guang；Zhang, Weinan；Hu, Xia；Gu, Shangding
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50976 （arXiv:2612.50976v1）
- 公开代码/数据/项目页：https://github.com/SAIL-Research-Lab/Robust-RSI
- 收录方向：主线1：RSI 评测体系
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

更高的模型得分不等于被继承的训练管线变得更正确。

## 新增内容与核心方法（原文）

116个可执行后训练环境、4范式，构造80种 silent fault；独立 hidden behavioral probes 检查数据处理、监督对齐、loss、参数更新和导出。Agent 只见正常任务说明，可更改代码及实验，逐轮独立跟踪真实修复、丢失修复及新故障，另测 held-out 模型表现。

## 可核实结果（原文报告）

3个 Agent 系统；含10个故障的管线，试验预算0到10令保留集平均分+14.9但修复率89.5%→75.3%；最终未修复故障过半曾在较早尝试修正。

## 证据质量与局限

故障为受控注入，每次训练从相同权重起始，Agent 本身能力固定；未验证无限递归或自然故障分布。

## 最接近的公开相关工作

autonomous post-training/ML research benchmarks；新增故障级独立探针及随试验历史追踪。

## 可复用设计或下一步实验（分析建议，非论文结论）

为每轮升级分别建结果门和基础设施 invariant gate，保存修复台账，发现此前已消失的故障复现则拒绝发布。
