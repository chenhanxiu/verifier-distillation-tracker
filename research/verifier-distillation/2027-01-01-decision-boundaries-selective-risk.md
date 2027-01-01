# Decision Boundaries and Selective Risk in Reasoning Verification

- 作者：Zhong, Haitian；Xu, Ziyang
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50972 （arXiv:2612.50972v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：主线2：Verifier 评分与拒判
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

Verifier 的准确排序不保证拒判风险低，阈值及双尾置信排序需共同验证。

## 新增内容与核心方法（原文）

ORM 判整条解答，PRM 判每步前缀，以 VALID–INVALID logit 为 margin；ProcessBench 的 GSM8K/MATH/OlympiadBench 轨迹独立真值评估，按距阈值距离决定 deferred verdict，比较校准 cut 与排序变化；推导平滑交叉下选择性风险。

## 可核实结果（原文报告）

两模型家族中重排序解释 outcome verifier AURC 降幅的79.5%–98.3%；1024条 PRM800K 训练后最低步 margin AUROC 在 Gemma +0.1402、Qwen +0.0118；初始对照未足以判 ORM 或 PRM 优胜。

## 证据质量与局限

主要数学证明轨迹，不是工具执行轨迹；训练/校准 seed 同时变化、测试题重复，无法单独识别优化噪声。

## 最接近的公开相关工作

ProcessBench、PRM800K、selective classification；从 AUROC 和 accuracy 扩展到双侧风险–覆盖。

## 可复用设计或下一步实验（分析建议，非论文结论）

对真实 Agent 轨迹输出 pass/fail margin 及拒判，将误拒/误收和 AURC 分报，在保留轨迹上重标阈值而非仅追求 AUROC。
