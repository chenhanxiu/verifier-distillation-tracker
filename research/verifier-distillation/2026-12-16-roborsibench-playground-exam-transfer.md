# RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents

- 收录方向：Agent Evaluation 的递归自我改进
- 作者　Weiye Hu、Baijun Chen、Zhangzheng Tu、Chen Jing、Zeming Yang、Zihuan Peng、Zanxin Chen、Yuhao Wang、Shengfang Zhai、Zihan Yang、Jiaheng Zhang、Mingyu Ding、Weinan Zhang、Xiaokang Yang、Yao Mu
- 首次公开　2026-12-16（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-15 UTC）
- 原始论文　[arXiv:2612.25122](https://arxiv.org/abs/2612.25122)
- 代码与数据　[项目页](https://scalelab-evolve.github.io/roborsibench.github.io/)

## 一句话结论

练习峰值会夸大保留下来的能力。把练习快照冻结后，用不同种子做单次盲考，可以测出实际留存和技能迁移。

## 新增内容与核心方法

在连续物理仿真中构造 30 个有动态条件和时间限制的操作任务，用三级技能依赖图界定前置任务。Agent 在 Playground 内有 6,000 控制步，可获物理验真和进度反馈并更新代码、技能或记忆。Exam 固定经验快照，在与练习不重叠的种子上各运行一次，不反馈评分。零样本、直接练习目标、只练前置任务三种条件匹配同一批目标和考试种子。

## 原文结果与证据边界

15 项基础任务上，EmbodiedEvo 练习峰值均分 88.0，提交前末次均分 59.3。15 项未见的下游任务上，两种 Agent 的前置技能迁移都增加 5.3 个百分点成功率，但部分任务回退。前置练习可累计多个任务，直接练习与迁移结果无法解释等练习量效率。仅测试两种 Agent 和模拟平台。见原文表 7–9。

## 相关工作与可复用设计

[RoboRSI](https://arxiv.org/abs/2610.12424) 在真实机器人操作中验证经验发布。RoboRSIBench 把经验来源和冻结版本纳入可控的练习迁移对照。可复用的验收应同时记录练习峰值、提交快照成绩和持久的跨任务收益，并将随机种子和任务家族分层留出。
