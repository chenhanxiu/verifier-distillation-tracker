# FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM

- 收录方向：Agent Evaluation 的递归自我改进
- 作者　Haobin Li、Zhichao Huang、Liang Jiang、Zhenyu Huang、Mouxing Yang、Xi Peng
- 首次公开　2026-12-16（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-15 UTC）
- 原始论文　[arXiv:2612.23954](https://arxiv.org/abs/2612.23954)
- 代码与数据　[代码](https://github.com/XLearning-SCU/FoamRSI)

## 一句话结论

用可执行的数值结果给轨迹贴标签，并分别更新技能和工具，在 OpenFOAM 仿真任务上带来可测增益。

## 新增内容与核心方法

从参考库归纳领域技能和软件操作技能。每轮收集新的成功和失败轨迹，按结果分别反思，再由不同角色更新技能与可调用工具、协调重叠内容，并生成下一批轨迹。成功判据要求仿真能运行，且结果场相对参考的标准化均方误差不超过 10%。

## 原文结果与证据边界

36 项专家编写任务专供演化，110 项 FoamBench 任务保留评估，四轮后五个基座模型平均成功率为 79.8%，同表 Codex 为 61.8%。Qwen3.8-Max 的消融中，仅初始技能为 64.5%，只叠加技能进化为 76.4%，技能工具共同进化为 80.0%。对成功和失败混合反思的版本为 73.6%。结果支持该软件和任务域内的迁移，未检验其他仿真软件。论文展示各轮测试曲线，尚无法据此确认对保留集完全盲选。见原文 §3.3、§4 和表 1–5。

## 相关工作与可复用设计

[MetaOpenFOAM](https://arxiv.org/abs/2407.21320) 也用 LLM Agent 自动化 OpenFOAM。这里新增反馈驱动的技能与工具共同演化。可复用的做法是冻结独立评分器和保留集，分别比较技能改版、工具改版和共同改版，发布前再测未见任务族和旧用例回归。
