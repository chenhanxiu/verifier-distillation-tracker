# Procedo: Learning Process References from Passing Runs to Evaluate Computer-Use Agents

- 作者：Sharma, Reshabh K；Mittal, Gaurav；Hu, Yu
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50281 （arXiv:2612.50281v1）
- 公开代码/数据/项目页：https://github.com/reSHARMA/Procedo
- 收录方向：主线2：轨迹 Verifier
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

从多条通过轨迹学习共同必经状态，比固定动作序列更有希望兼容合法多路径。

## 新增内容与核心方法（原文）

Procedo 用前缀树和多级状态等价合并，至少3条一致通过轨迹，其中1条留出；从共识状态机抽取 dominator milestones。输出过程经济性、DTW 路径符合度及失败轨迹里程碑进度，参考低置信时降低使用。

## 可核实结果（原文报告）

OSWorld-Verified 15 agents，15/50步预算；离开被评价 Agent 的参考仍区分同终态分数的行为。15步外部轨迹上与原 checker 准确率72.4%，F1 64.7%，与最强终态/序列基线差异未显著；完全不同的有效路径时可退化为起终态。

## 证据质量与局限

需足够多通过轨迹，界面截图无法证明隐藏文件/账户等状态；路径偏离不必然错误，分数不宜直接成为硬门。

## 最接近的公开相关工作

OSWorld-Verified、OSWorld-Human、序列相似度评分；由多通过轨迹自动提取可退化的共同 milestone。

## 可复用设计或下一步实验（分析建议，非论文结论）

对同一任务采多样合法解与失败例，留一执行器建立 reference，独立验证部分分、错误拒绝率和低置信任务的降权机制。
