# C-Bench: State-Conditional Rubric Compliance for Agent Trajectory Auditing

- 收录方向：生成式或概率 Verifier（轨迹 Judge 验证）
- 作者　Chunzheng Zhu、Lei Tian、Yijun Wang、Lei Zhao、Qianshan Wei、Jiawei Hu、Jianxin Lin
- 首次公开　2026-12-17（arXiv 新论文公告，北京时间）
- 版本　v1（2026-12-17 新论文公告）
- 原始论文　[arXiv:2612.25888](https://arxiv.org/abs/2612.25888)
- 代码与数据　[论文列出的代码与数据](https://github.com/zhcz328/C-Bench)

## 一句话结论

当规则是否适用取决于状态时，逐条判断的高准确率可能掩盖模型对关键状态变化不敏感。

## 方法与新增

把逐步规则拆为触发条件、先决条件、作用范围和失效时刻。Judge 依赖当时可见的轨迹状态，给出满足、违反、不适用三种判定。同一动作保留不变，仅改变一个决定性状态构成配对，要求两侧标签均正确才记为配对命中。

## 原文证据与局限

银行、临床、购物和代码等场景中，表现最好的 Judge 配对全对率仅 18.6%，强 Judge 的普通逐项准确率超过 80%。两种指标的评估单元不同。结果来自公开摘要与论文目录，可复核构造和主要结果，完整标注协议和分域结果未在本轮核实。成对干预提供明确对照，仍需在自然分布的真实轨迹中量化漏判。

## 相关工作与下一步

[CompliBench](https://arxiv.org/abs/2604.12312) 用有标注的多轮违规来检验判官定位能力。可按规则状态构造相同动作的失效前后对照，分别报告违规召回、不适用误报和配对全对率。
