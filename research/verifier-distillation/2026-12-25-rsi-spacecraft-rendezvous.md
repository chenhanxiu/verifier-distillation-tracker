# Recursive Self-Improvement of Agentic Systems for Spacecraft Rendezvous Trajectory Design

- 作者：Brosius, Eleanor；Liparulo, Leonardo；Gammelli, Daniele；Pavone, Marco
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.40340](https://arxiv.org/abs/2612.40340)
- 代码/项目/数据：[https://rsi-rpo.github.io/](https://rsi-rpo.github.io/)
- 收录方向：主线 1｜Agent Evaluation RSI 系统构建

## 一句话结论

以外部约束检查器产生的失败证据为依据，将经验提炼为可重用规则，再用独立轨迹设计任务检验。

## 新增内容与核心方法

从失败的求解约束与实验反馈总结简明规则，供后续问题形式化使用；训练 80、验证 35，并在两组各 35 个保留任务上检查标准与复杂请求。

## 原文实验结果

论文报告复杂请求成功数最高相对提升 87.5%，同时基本保持标准任务能力。

## 证据质量与局限

这是窄领域、有明确求解器与专业约束的实验；相对增幅不是百分点，不能推论真实航天作业安全或一般 Agent 增益。

## 最接近的相关工作

Reflexion 等反馈/经验提炼工作；使用外部可执行约束作为闭环真值。

## 可验证的下一步（分析建议，非论文原文结论）

把规则来源绑定到可验证失败条件，冻结规则后评估新任务，并用标准任务回归集确认无明显退化。
