# Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work

- 收录方向：长期主线｜长程 Agent benchmark
- 作者：Jiaji Deng、Hao Chen、Yue Wu、Zhaoyang Liu、Bolin Ding
- 首次可核实公开：2026-12-10（论文 arXiv 新提交公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-09 17:36:59 UTC
- 原文：[arXiv:2612.15352](https://arxiv.org/abs/2612.15352)
- DOI：10.48550/arXiv.2612.15352
- 代码或数据：[运行代码](https://github.com/tapeo-ai/robot-daily-exam) · [数据](https://hub.harborframework.com/orgs/robot-daily-exam)。

## 一句话结论

把用户仿真和终态验证分开，可发现模型级排序近似一致时，单任务完成度仍被用户模拟器系统性抬高。

## 新增内容与核心方法

六个 MuJoCo 工作场所各有十个连续工作日。状态化用户模拟器分批给任务并保有隐藏的工作场所约束。Agent 可以跨日保留笔记和控制代码。任务通过参考执行验证可解性，独立物理验证器读取真实仿真状态作为正式分数。环境提供低层电机控制与导航辅助两种口径。

## 结果与证据局限

八个模型使用统一 Codex harness，低层电机模式前两名为 31.7% 和 31.5%。论文报告用户模拟器打分与物理验真在模型层级相关系数为 0.998，单日完成度仍系统性偏高。作者还比较了跨日保留与每日重置工作区、隐式与显式提供约束。结果来自仿真，实际机器人泛化、陌生场景的独立迁移仍待验证（§3、§5、§7）。

## 最接近的工作与下一步

BEHAVIOR-1K 侧重日常物理活动，Evo-Memory 侧重跨任务记忆。此基准把跨日用户反馈、持久工作区与独立状态验真放在同一评测里。可在移动 Agent 任务中保留同一虚拟用户的历史并用业务状态旁路验真，同时报告每案例分歧率和模型排名相关性。
