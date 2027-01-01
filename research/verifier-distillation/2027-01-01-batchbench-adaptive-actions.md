# Act Fast, Stop Right: Benchmarking Adaptive Action Batching in GUI Agents

- 作者：Yan, Hang；Wang, Chenxi；Fu, Yumeng；Che, Xinyu；Chen, Ji；Li, Yifei；Gu, Zhangxuan；Liu, Jun
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50070 （arXiv:2612.50070v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：主线3：Personal/Mobile Agent benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

相同初始屏幕下需要不同后续动作的配对题，可区分盲目批处理和正确观察。

## 新增内容与核心方法（原文）

BatchBench 横跨 Linux/macOS/Windows 80应用、139对任务；两版本初始可见信息相同、后续隐藏信息不同；确定性 grader 根据应用保存状态评部分进度与全通过，append-only event log 检查即使后来撤销也发生过的违规；五项离线验收和匿名轨迹复核。

## 可核实结果（原文报告）

15个模型，共278实例；多开源模型耗尽 turn budget，前沿闭源模型效率和违规率分化；两模型 3 种后训练提高 TurnScore 同时提高违规。

## 证据质量与局限

主要单应用流程与合成数据；TurnScore 不含 wall clock、token 和推理成本，不能代表完整用户体验。

## 最接近的公开相关工作

OSWorld-Human、CUA-Speedrun；新增隐藏状态配对、进度/效率/违规三维。

## 可复用设计或下一步实验（分析建议，非论文结论）

同一目标构造必须重新观察的反事实状态，对多条合法路径同一终态判分，另外记录越权和单位观察收益。
