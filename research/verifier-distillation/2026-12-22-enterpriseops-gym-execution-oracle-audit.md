# Testing the Test Oracles of Enterprise Agents: An Execution-Grounded Audit of EnterpriseOps-Gym

- 作者：Jhih-ci Chao, Win Moe, Aung San Khaing
- 首次公开日期（arXiv 公告日）：2026-12-22；未另行证实更早的独立公开版本。
- arXiv 投稿/版本日期：21 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.35219](https://arxiv.org/abs/2612.35219) · [全文](https://arxiv.org/html/2612.35219v1) · [DOI](https://doi.org/10.48550/arXiv.2612.35219)
- 代码/数据：未核实独立代码仓库；明确固定 EnterpriseOps-Gym c8e538ea 版本。
- 收录方向：主线 4 — 职业/专业工作场景 benchmark

## 一句话结论

企业 Agent benchmark 必须先审查验收 oracle 是否可满足、是否精确处理数值和类型，否则模型排名可能不反映真实能力。

## 真正新增的内容与核心方法（原文）

固定 benchmark 版本、任务配置/初始状态；执行独立工作者，每项最多四次提交，验证断言名、反馈及状态，识别已知可满足任务；对 649 项任务与 10 个模型共 6,490 次尝试做执行审计。另对数字字符串与数值类型不一致进行校正。

## 关键实验结果与验证口径（原文）

475 个任务被保留为已知可满足；过滤后通过率增 1.4–12pp，bootstrap 中模型排序一致率约 58%。数值类型校正将 190 次失败中的 36 次重新归类，涉及 19 个任务。

## 证据质量与局限

未证明被剔除项全部不可满足，自动断言的漏放行率不清楚；更改任务/工具后须重审，不能把调整后的分数与旧榜直接等价。

## 最接近的相关工作

EnterpriseOps-Gym、可执行状态 oracle、benchmark auditing；增量在逐任务验证和差错修复对排名的实测。

## 可复用设计 / 验证下一步（分析建议）

对结构化数值先设置严格可执行 oracle（值、类型、单位、舍入策略），生成边界样例；将 oracle 不可执行、真实 Agent 错误和验收器误判独立报告。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
