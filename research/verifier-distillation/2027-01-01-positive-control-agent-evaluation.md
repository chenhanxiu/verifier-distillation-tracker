# Sensitive Benchmark, Inert Patches: A Positive-Controlled Replay of Budgeted LLM Agents for Repository Performance Optimization

- 作者：Pathak, Prashant Kumar
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.49863 （arXiv:2612.49863v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

评测未检测到提升需要正对照证明量测对真实提升是敏感的。

## 新增内容与核心方法（原文）

五个 SymPy 性能任务（SWE-fficiency改编），将 Agent patch、upstream fix、未改代码和故意错误 patch 同机 fresh/warmed endpoint 配对 replay；10 paired blocks、familywise bootstrap 区间；确认 oracle coverage 与时延噪声。

## 可核实结果（原文报告）

150次评估约50小时，4题可检测参考加速1.20–5.50倍且拒负对照，最小可验速度提升1.06–1.07倍；60个 Agent patch 无一获证实加速，31个主要 oracle-pass patch 的CI上界均低于1.03倍。

## 证据质量与局限

小样本、单7B模型；性能效应受 endpoint 和固定开销影响，不能泛化其他编码 agent 性能。

## 最接近的公开相关工作

SWE-fficiency、paired benchmarking、control gates。

## 可复用设计或下一步实验（分析建议，非论文结论）

元评测验收加入已知正确、已知错误、无效变化三类控制，估计最小可检测变化，再决定‘未发现差异’是否有解释力。
