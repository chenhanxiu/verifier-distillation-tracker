# Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement

- 作者：Yang, Fan；Wu, Junsong；Cai, Yihui；Fu, Chenyang；Zhang, Ruiyuan；Liu, Xianyang；Yan, Ge；Feng, Qian；Han, Xinyang；Sun, Jiankai；Wang, Guanchu；Li, Boyi；Shi, Tianyu；Lin, Zhenya；Chen, Guang；Zhang, Weinan；Hu, Xia；Wang, Jun；Gu, Shangding
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50975 （arXiv:2612.50975v1）
- 公开代码/数据/项目页：https://github.com/SAIL-Research-Lab/RSI-Gym
- 收录方向：主线1：RSI 评测体系
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

RSI 评估不能只报告首次到末次的提升，需要测持续性、回撤、保留和跨任务迁移。

## 新增内容与核心方法（原文）

统一基础设施接入7种物理 RSI 方法、3个机器人 benchmark，保留各自原生执行和更新逻辑；定义任务内提升/持续性/波动以及任务间 retention、初始迁移和目标任务继续学习。

## 可核实结果（原文报告）

66.7% 多次更新轨迹发生性能回退；跨任务遗忘出现频率为过拟合的2.6倍；83.0%正迁移案例的初始优势在目标适应中缩小。

## 证据质量与局限

物理机器人任务和有限更新预算，不能泛化到所有数字 Agent；频率取决于实验中的回归定义及测量波动。

## 最接近的公开相关工作

机器人自改进、robot-use agent framework；不同于只评最终回报的框架，显式评连续迭代。

## 可复用设计或下一步实验（分析建议，非论文结论）

记录每轮各子任务/能力维度成绩，报告最大回撤、连续增益、holdout retention 和顺序交叉迁移，重复种子区分随机方差。
