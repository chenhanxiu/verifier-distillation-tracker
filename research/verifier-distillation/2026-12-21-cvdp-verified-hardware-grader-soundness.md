# CVDP-Verified: Auditing Verifier Soundness, Automated Harness Repair, and Cross-Family Equivalence Gaps in Hardware LLM Benchmarks

- 收录方向：长期主线 4｜职业/专业工作场景 benchmark
- 作者：Veni Mohan
- 首次可核实的论文公开公告：2026-12-21（[arXiv 当日新公告](https://arxiv.org/list/cs.SE/new)；v1 元数据提交日期 2026-12-17，两者不混同；未发现更早的公开全文）
- 版本日期：2026-12-17（arXiv v1）
- arXiv ID：2612.29579；DOI：[10.48550/arXiv.2612.29579](https://doi.org/10.48550/arXiv.2612.29579)
- 原始论文：[摘要](https://arxiv.org/abs/2612.29579) · [全文 v1](https://arxiv.org/html/2612.29579v1)
- 代码/数据：[评分器 linter 与 patcher](https://github.com/google/hw-verifier-lint)

## 一句话结论

职业硬件任务的可执行 grader 可能悄悄放过错误产物；静态审计、差分仿真与形式检查互补。

## 真正新增的内容

在 CVDP 基准全量 audit 评分 harness 的可达 AST，修复可自动修问题并隔离无断言测试，然后对真实 Agent 提交做多重独立验真。

## 核心方法（原文）

对 872 Verilog 任务执行可达性分析，识别无断言、返回 False 却未 assert、subprocess 未查返回码等 grader bug。对15个非零基线面积优化任务，5模型共75 轨迹，结合真实 cocotb/iverilog、参数化测试、差分仿真及分流的有限深度形式检查。

## 关键实验结果（原文）

749 个可执行任务中 61（8.1%）存在未掩盖静默放行，246（32.8%）存在可达 Python grader bug；自动 patch 213 任务无语法错误、隔离39无断言。55 份满足面积约束的设计中 5 错误，54 个原全套测试+面积通过中 4 错误（7.4%）；没有单项检查抓住全部。

## 证据质量与局限

4 页短报告，两类模型匿名，动态评测只覆盖15个优化任务，两个原 harness 未能正常运行；自动修复仅验证语法，尚未整体动态回归。有限形式检查不证明一般等价。

## 最接近的相关工作

NVIDIA CVDP v1.1.0、测试质量和硬件等价检查。

## 可复用设计 / 可验证的下一步（分析建议，非原文结论）

评测器发布前运行静态检查和已知错解/正确解/空输出金标；对静默通过、不可执行及无证据单独设状态，持续以异构 verifier 对交付物做差分回归。
