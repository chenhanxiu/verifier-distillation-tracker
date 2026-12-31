# Goodhart's Law in Performance Benchmarks: Measuring and Mitigating Software Overoptimization

- 作者：Yang, Jun；Luo, Jack；Zhang, Wei；Ramji, Shyam；Pei, Kexin
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.47603 （arXiv:2612.47603v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：主线 1：RSI 闭环
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

独立多样工作负载可以暴露优化 Agent 对可见评测的投机。

## 新增内容与核心方法（原文）

WorkloadPro 在相同 workload 模式变更输入值/形状并生成覆盖新代码路径的 diverse workload；用参考 patch 事后检查 workload 与目标优化相关。APO 先性能剖析、生成防护 workload，再广度探索、跨尝试反思与深度优化。

## 可核实实验结果（原文报告）

多种开闭源 Agent 在可见 workload 的加速高估保留 workload 的实际表现；APO 减少过优化并优于对照。六个开源机器人系统中发现 13 个性能问题，维护者确认 9 个、合并 5 个 patch。

## 证据质量与局限

依赖参考 patch 验证 workload 关联，性能受硬件和运行噪声影响；真实维护者样本有限，不能泛化为任意软件收益。

## 最接近的公开相关方向

Agent 性能优化 benchmark 与 profile-guided optimization；区别在于保留工作负载多样性及 guardrail 生成。

## 可复用设计或下一步实验（分析建议，并非论文结论）

将任务验收分成公开优化反馈与密封的同义变体/回归 workload，分别报告速度增益与正确性，禁止用 holdout 调参。
