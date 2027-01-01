# How Faithful Is Environment Generation? Shared Drift in LLM-Built Benchmarks

- 作者：Xing, Sixue；He, Haoyu；Tong, Haibo；Guo, Yipin；Chiu, Ching-Hao；Wu, Kerui；Wang, Qi R.；Shi, Yiyu
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.49496 （arXiv:2612.49496v1）
- 公开代码/数据/项目页：https://github.com/xingsixue123/fidelity-in-environment-generation
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

多个模型生成的评分器共识可能同样错误；需要独立参考环境真值。

## 新增内容与核心方法（原文）

8模型/6厂商构建14环境、6类任务；以维护版 benchmark 为 reference，计算13,409留出答案的 verdict drift。分离 verifier-only、完整环境、一次判分与反复按生成 verifier 优化，控制提供参考信息种类。

## 可核实结果（原文报告）

8个 builder 的独立信息约等于1.5个，投票未优于最强单 builder。一次评分往往差异不显著，但 test-time refinement 可在报告成功时偏离 reference。提供参考评分规则、工具行为可减少漂移。

## 证据质量与局限

reference 本身也可能有缺陷；环境与模型样本有限，不意味着所有异源模型投票都无效。

## 最接近的公开相关工作

LLM-built environments、reward misspecification；共漂移实验证据。

## 可复用设计或下一步实验（分析建议，非论文结论）

同时用人工或确定性 oracle 与维护版回归核验生成 grader；分别报告同错、同对和不一致，不能仅看多 Judge 共识。
