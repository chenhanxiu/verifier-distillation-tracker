# MontageBench: Can Agents Recreate Applications from Screen Recordings Alone?

- 作者：Xu, Zhou；Li, Hanlei；Zhou, Bowen；Li, Wanli；Li, Hong；Yu, Yunyao；Chen, Wei；Zhang, Haoyue；Wang, Jiahao；Xiao, Jingyu；Wang, Haoqian
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.49163 （arXiv:2612.49163v1）
- 公开代码/数据/项目页：https://github.com/Zeo-Xu/MontageBench
- 收录方向：主线4：职业 benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

软件复刻应从界面结构、功能实现和真实业务行为三层验收，而非截图相似度。

## 新增内容与核心方法（原文）

57个闭源 Web/SaaS/Desktop 应用，每个25–379段屏幕录像且原应用隔离；MontageForge 探索应用状态模型、固定录像，组合已展示功能生成未见任务、新输入，并用原应用两次一致执行冻结 answer；ID driver 及结构/结果检查验证重建。

## 可核实结果（原文报告）

7 agents/6原生 harness，最佳 TaskPass 37.6%、FuncPass 61.9%；领先 agent 多为结果错误，较弱者多为未实现功能。

## 证据质量与局限

从录像推断功能是特定职业任务，录制与 stable control ID 仍限制实现自由，不能理解为视觉完全任意等价。

## 最接近的公开相关工作

MirrorCode、RecreationWorld、GameReplica、video-to-code；新增无原应用访问的功能重组 holdout。

## 可复用设计或下一步实验（分析建议，非论文结论）

对每条演示冻结可见操作，另用新输入/跨功能组合检查实际状态；分别统计未实现、表层一致但结果错误、合法替代实现。
