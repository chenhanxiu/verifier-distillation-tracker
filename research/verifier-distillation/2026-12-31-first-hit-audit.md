# Better Pass@k, Worse Decisions: Identifiability and Auditing of Verifier-Guided Selection

- 作者：Rui, Yuhan；Zhu, Guanyu；Hou, Dongsheng；Chen, Yanqiao；Chen, Xiang；Zhou, Tianze；Cheng, Xiaoye；Wu, Zhuoqun；Lin, Ziyao；Zhang, Junxi；Zhong, Athena Zhuoming
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.48338 （arXiv:2612.48338v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

候选池 Pass@k 上升不保证 verifier 级联决策更好。

## 新增内容与核心方法（原文）

错误候选单独通过固定 gate 可提前退出，阻止可靠 fallback；推导从 aggregate pass@k 的 partial identification 和固定 gate oracle ceiling；FH-Audit 对已接受候选随机打乱，逐个揭示真值到首个正确命中。

## 可核实实验结果（原文报告）

LiveCodeBench、MATH-500、EvalPlus上预计真值标签节省71–96%；42种配置中无价格/计入价格时分别排除22/38种固定 gate reranker；336个符号中248被证实、0错误。

## 证据质量与局限

针对固定 gate 快慢级联与可获得金标的数学/代码任务；不自动适用于开放轨迹、不同 gate 或未知真值。

## 最接近的公开相关方向

pass@k 和 verifier-guided selection 的可识别性审计。

## 可复用设计或下一步实验（分析建议，并非论文结论）

将错误接受、错误拒绝和 fallback 机会损失分开统计，用随机抽查已接受候选估计固定 gate 是否值得继续优化。
