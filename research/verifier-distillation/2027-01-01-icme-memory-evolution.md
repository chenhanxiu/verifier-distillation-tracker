# Information-Constrained Memory Evolution for Self-Improving Language Agents

- 作者：Lu, Yiyi；Qiu, Jiayi；Shao, Wanru；Zhu, Ruihan；Hu, Saisai；Zhang, Xander
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.49604 （arXiv:2612.49604v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：主线1：RSI 闭环
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

限制重复反馈的信息泄漏，可提升 Agent 记忆编辑的泛化。

## 新增内容与核心方法（原文）

ICME 固定 actor 与 retriever，评估每次编辑对整体 memory bank 而非单条经验的效用；同一反馈任务前后配对，仅传固定比特数、量化零收益编码训练 editor。部署时向新记忆库应用编辑而不再访问评估反馈；在明确独立性假设下推导有限反馈导致的泛化差距上界。

## 可核实结果（原文报告）

Qwen3-14B 相比 Auto-Dreamer，在未见 ALFWorld、ScienceWorld 任务的成功率分别 +3.9、+5.9 pp；评估还覆盖 WebShop、AppWorld、WebArena 等，报告 editor transfer 与 drawdown。

## 证据质量与局限

泛化界依赖受限信息通道、反馈集独立以及固定时长等假设；对同一反馈集多次使用仍需外部独立检验，不能直接保证每次编辑都改进。

## 最接近的公开相关工作

ReasoningBank、ACE、Auto-Dreamer：区别在于整库边际效用与反馈信息预算。

## 可复用设计或下一步实验（分析建议，非论文结论）

将记忆编辑的候选生成与保留集隔离，只反馈量化配对增量；以新任务成功率、遗忘和最大回撤同时门控。
