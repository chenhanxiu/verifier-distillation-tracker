# Keep the Receipts: A Justification Ledger Helps Open LLMs Approach Frontier Performance on Dialogue Revision

- 收录方向：长期主线｜长程 Agent benchmark
- 作者：Sanjay Raghavendra、Zefang Liu、Kushal Chawla、Sangwoo Cho、Shi-Xiong Zhang、Sambit Sahu
- 首次可核实公开：2026-12-14（此 arXiv 版本的公开公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-11 18:27:19 UTC
- 原文：[arXiv:2612.18963](https://arxiv.org/abs/2612.18963)
- DOI：10.48550/arXiv.2612.18963
- 代码或数据：作者计划发布 SGD-RA 和账本代码，未核实下载地址。

## 一句话结论

用户改口后的验收应逐轮检查受影响和不应受影响的槽位，才能发现只识别到新值却漏掉旧依赖的错误。

## 新增内容与核心方法

SGD-RA 从 Schema-Guided Dialogue 构造 1,065 个修订案例，按对话划分训练、开发和测试，测试集 334 条。跨服务值复制构造依赖边，符号算子计算每轮金标，every-turn JGA 检查全状态。语言模型逐轮抽取改动，带来源的符号账本负责撤销、传播和恢复状态。实验包含改口后撤销的对话，并在同一提示优化预算下对照。

## 结果、证据与局限

未调优的 Opus-4.6 和 Sonnet-4.5 能识别 74%–81% 的新值，完整状态却只对 9%–11%。有 oracle 标注依赖槽位时，三种开放模型在改口再撤销情境的 JGA 提升 0.08–0.24。独立推断依赖边的单次修订 JGA 只有 0.33–0.71。数据只覆盖复制关系、每条一次修订及最多三个依赖项，未测开放式意图与真实执行（表 1、7，附录 C）。

## 最接近的工作与下一步

该基准扩展 Schema-Guided Dialogue 的对话状态跟踪。可加入最小改口对和恢复对，分别统计本轮意图识别、受影响约束传播、原有约束保留，并用完整会话逐轮验真。
