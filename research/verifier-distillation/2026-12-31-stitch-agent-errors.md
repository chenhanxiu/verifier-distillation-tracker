# A Stitch in Time: Can Small Models Catch LLM Agent Errors Before They Become Failures?

- 作者：Fofadiya, Payal；Fofadiya, Darshan；Jain, Kartik；Tiwari, Sunil
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.47830 （arXiv:2612.47830v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：主线 2：轨迹 Verifier
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

小型前置动作评分器可定位第一处致命错误，但合成错误训练不自然迁移到真实轨迹。

## 新增内容与核心方法（原文）

AgentSlips 生成四域 12,000 轨迹、九类错误及其最终后果；STITCH 用百万参数以下因果 Transformer 在执行前读取 trace、输出动作错误分数；用成功轨迹做 conformal 告警阈值校准，并融合特征模型。

## 可核实实验结果（原文报告）

合成动作检测 AUROC 0.975（融合 0.982），闭环触发干预成功率 64.1%→77.6%；真实 Who&When 定位准确率 39.9% 对零样本 GPT-4o ≤16.6%，TRAIL GAIA 联合定位分类 0.211 对 Gemini-2.5-Pro 0.183。

## 证据质量与局限

真实数据少、模型仍逊于前沿模型的责任 Agent/类型分类；模拟预训练对真实数据不迁移；conformal 假设要求校准与部署同分布。

## 最接近的公开相关方向

MAST、Who&When、TRAIL、过程奖励模型；将事后定位改为动作前风险评分。

## 可复用设计或下一步实验（分析建议，并非论文结论）

单独对比定位首错的召回、错误类型、成功轨迹误报率和干预后端到端改善；真实轨迹按任务/环境分组留出。
