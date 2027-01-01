# RoboLesson: Closing the Learning Loop for Robot-Use Agents via Adaptive Curricula

- 作者：Chen, Rongkang；Kang, Yuchen；Zhang, Ning；Qiu, Yu；Wang, Chenhui；Yue, Xiaoyu；Yi, Lei；Zhang, Wenwei；Ge, Yixiao
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50057 （arXiv:2612.50057v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：主线1：RSI 闭环
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

机器人 Agent 可用弱点诊断驱动场景和行为双课程，独立复评迭代增益。

## 新增内容与核心方法（原文）

RoboLesson 从完整模拟执行定位弱点，联合选择场景条件及需要纠正的决策；检索/编辑/生成环境，在 reference execution 与规则验收后生成全轨迹及恢复片段，SFT/RL 更新模型。更新后独立 held-out 测试，再在单独学习任务运行供下一轮。

## 可核实结果（原文报告）

2B、27B、35B Qwen 上联合 adaptive curriculum 均优于静态；35B 三轮成功率16.79%→64.12%，低层技能向高层任务迁移。

## 证据质量与局限

完整有序多任务和自主长程任务（L5、L6）不在评估范围，主要模拟环境；跨真实机器人迁移需验证。

## 最接近的公开相关工作

SAGE-3D、AVeG、固定/单维课程；新增同时按环境与决策弱点组织验证数据。

## 可复用设计或下一步实验（分析建议，非论文结论）

对任务难度和失败原因分层；生成新练习并用独立保留集跟踪前轮技能退化与跨场景迁移。
