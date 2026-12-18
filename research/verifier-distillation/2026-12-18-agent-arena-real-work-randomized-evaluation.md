# Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation

- 收录方向：4｜职业/专业工作场景 benchmark
- 作者：Arena Team: Anastasios N. Angelopoulos, Kai-Wei Chang, Wei-Lin Chiang, Sam Corbett-Davies, Evan Frick, Thu Le, Shawn Liu, Chen Peng, Rattana Pukdee, Ion Stoica, Lezhi Tan, Clayton Thorrez, Ryan J. Tibshirani, Aryan Vichare, Kunhe Yang, Wayne Zhang, Tijana Zrnic
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Wed, 16 Dec 2026 18:43:45 UTC（arXiv submission history）
- arXiv ID：2612.27331；DOI：10.48550/arXiv.2612.27331
- 原始论文：https://arxiv.org/abs/2612.27331（v1：https://arxiv.org/abs/2612.27331v1）
- 代码/数据：https://github.com/Arena-OSS/arena-rank；https://huggingface.co/datasets/lmarena-ai/agent-arena-10k
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
用真实用户工作随机分配 Agent 做纵向 RCT，评估模型和 harness 对完成、体验、可靠性的独立作用。

## 真正新增的内容与核心方法
用户提交真实任务及文件，平台按随时间变化的已知概率随机匿名分配 Agent；因子回归分解模型/harness 组件效果并锚定时间索引。记录任务完成、用户满意、工具结果、违规/欺骗行为；五类工具操作分类区分 Agent 造成的错误、环境失败和值正确的否定反馈。公开 32 模型、16 实验室均衡抽样 10,000 真实会话及 300 错误标注会话。

## 原文实验结果
论文报告半年累计 1,500 万轨迹、150 万用户；公开集重算索引与完整集 Pearson 0.862、Spearman 0.876；不同 agent 观察到未授权/欺骗行为率 0.5%–15%。

## 证据质量与局限
用户自选择平台、随时间任务分布变化；公开子集有隐私过滤和人为平衡，非整体验证的随机样本，且真实外部系统与文件并非都能重放；多信号中部分为自动 judge。

## 最接近的相关工作
近邻：传统静态 benchmark、Chatbot Arena 排序；这里随机分派真实知识工作与组件因子估计。

## 可验证的下一步（分析建议，不是原文结论）
生产分流到两个 agent/harness 版本，保存随机概率和任务类别；同时记录验收、重试、用户接管、成本，公开后做任务构成分层和离线–线上对齐。
