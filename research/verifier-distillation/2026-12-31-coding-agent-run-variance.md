# Same Agent, Same Task, Different Outcome: What Can a Harness Recover from Coding-Agent Run-to-Run Variance?

- 作者：Shabani, Milad
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-27
- 原始论文：https://arxiv.org/abs/2612.47484 （arXiv:2612.47484v1）
- 公开代码/数据：https://github.com/miladshabanii/coding-agent-variance
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

同一配置的单次成功不足以证明 harness 修复有效。

## 新增内容与核心方法（原文）

对两个 SWE-rebench 集（48配置）和 Terminal-Bench 2.0（67配置）的逐任务五次记录进行 flakiness、重启策略、patch选择和多模型多样性审计；对比零模型与噪声基线。

## 可核实实验结果（原文报告）

28–36% agent-task 对不稳定；pass@5较pass@1高13–18 pp；约100题上区分3 pp差异需各12–15次。等预算定时重启无优势，较新 judge 恢复39–49%差距、较早 judge 26%。

## 证据质量与局限

公开榜单观察研究，重启与 selector 结果依赖任务和配置；较新 judge 可能接触题目。

## 最接近的公开相关方向

重复运行及多次抽样的方差分析。

## 可复用设计或下一步实验（分析建议，并非论文结论）

复审同一 trace 时固定 judge 版本；对 Agent、Judge 各自多次独立复跑，分解方差和置信区间，再决定复测预算。
