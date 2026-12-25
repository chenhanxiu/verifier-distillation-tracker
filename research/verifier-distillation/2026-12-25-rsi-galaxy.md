# RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

- 作者：Li, Yingxin；Liu, Mingqiao；Jiang, Kaiyu；Fan, Yiyang；Diao, Muxi；Yang, Lele；Li, Chunyang；Liu, Xikai；Chen, Xiaohui；Wen, Bin；Gao, Tingting
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.41368](https://arxiv.org/abs/2612.41368)
- 代码/数据：未核实独立公开地址。
- 收录方向：主线 1｜Agent Evaluation RSI 系统构建

## 一句话结论

把任务反馈驱动的模块化 harness 演化与成功轨迹内化结合，同时报告训练轨迹覆盖与外部基准表现。

## 新增内容与核心方法

固定主循环，暴露 Prompt、Plan、Tool、Memory、Compact 模块；生成、诊断、演化在资源预算内进行，诊断可见公开轨迹和标量奖励而非隐藏测试；随后对通过的轨迹进行 SFT。

## 原文实验结果

论文报告覆盖超过 1000 个 MCP、1 万个任务，训练池成功覆盖从 52.4% 提高至 79.5%；外部测试中 ReAct 在 AutomationBench 提升 6.33 个百分点；内化后的平均分为 64.93，对原生 harness 为 56.55。

## 证据质量与局限

逐题反复尝试的训练池覆盖不等同于未见任务的单次成功率；外部基准所用预算、底座和 harness 均影响可比性。

## 最接近的相关工作

GEPA、MetaHarness、Darwin Gödel Machine；相比单一提示优化，强调模块级多轮演化与内化。

## 可验证的下一步（分析建议，非论文原文结论）

将失败轨迹按工具、记忆、计划和压缩模块归因，隔离各模块的改动，以外部保留集和等预算对照测增益。
