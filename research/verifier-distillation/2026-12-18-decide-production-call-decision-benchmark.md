# DECIDE Benchmark: Decision Evaluation in Calls

- 收录方向：4｜职业/专业工作场景 benchmark
- 作者：Harsh Pare, Naman Jain, Jayakrishna Sahit Patnala, Sachin Kumar Singh, Siddharth Batra
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 07:40:36 UTC（arXiv submission history）
- arXiv ID：2612.28106；DOI：10.48550/arXiv.2612.28106
- 原始论文：https://arxiv.org/abs/2612.28106（v1：https://arxiv.org/abs/2612.28106v1）
- 代码/数据：https://benchmark.tazolabs.com；https://github.com/tazolabs/DECIDE；https://huggingface.co/datasets/tazolabs/DECIDE-samples
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
真实语音客服的岗位子任务评测应分解意图、路线、工具与轮流发言决策，且联合衡量质量、延迟和成本。

## 真正新增的内容与核心方法
570 条生产 AI-人通话中截取 3–25 秒段，4 名人类审阅者标注 4,867 问、32 小任务、六家族（业务/会话、图路由、工具、轮次、声音属性、语言切换）。比较直接音频模型与 ASR 转录文本模型；准确率、平均延迟、成本组成 DBS，非端到端流程得分。

## 原文实验结果
论文评估 25 模型；Gemini 2.5 Flash 准确率 77.83%最高，Tazo Large 74.34%、474ms、DBS 71.70 最高。语音属性上六个文本模型平均 2.1%，19 音频模型平均 69.8%。

## 证据质量与局限
商业数据全量私有、公开样本与托管评测可用；片段不等同多轮完整通话，DBS 权重属作者业务取舍；不能凭总分推断任务真正完成。

## 最接近的相关工作
近邻：EARS-bench、AudioDecisionBench、VoiceBench；这里真实生产决策分类与多目标评分。

## 可验证的下一步（分析建议，不是原文结论）
从真实职业日志按决策类型和歧义/证据范围采样；相同案例对比片段和全上下文，报告各类召回、人工一致与开销，而非仅 DBS。
