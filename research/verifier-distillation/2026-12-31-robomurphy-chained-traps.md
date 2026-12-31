# RoboMurphy: Benchmarking Closed-Loop Recovery of Robot-Use Agents under Chained Physical Traps

- 作者：Wu, Zhiquan；Ying, Kaining；Wan, Guanglu；Hu, Jie；Ding, Henghui
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.47970 （arXiv:2612.47970v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

逐步增加障碍并配对无障碍场景能衡量长链恢复难度而非只看最终失败。

## 新增内容与核心方法（原文）

Isaac Sim 5.1中101个双臂桌面任务、202场景；同起始任务配一至四个物理陷阱和无陷阱反事实，四等级、五类别，测试连续控制下的发现、推因、恢复。

## 可核实实验结果（原文报告）

5模型共886 Trap/Normal episodes；覆盖全套的4模型 Trap 均值由单陷阱64.4%降为四陷阱27.0%，总体45.5%。

## 证据质量与局限

机器人仿真与数字办公 Agent 不同，陷阱数量和难度可能相关；其掉点本身不能证明首错的因果影响。

## 最接近的公开相关方向

物理操作 benchmark 的 nominal vs counterfactual trap 设计。

## 可复用设计或下一步实验（分析建议，并非论文结论）

给数字任务串生成 clean/faulty 配对状态，按已知依赖增加一个或多个故障，分别报告首错、条件恢复、最终状态。
