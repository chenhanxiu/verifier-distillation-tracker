# DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents

- 收录方向：长期主线 1｜Agent Evaluation 的 RSI
- 作者：Wenxin Xu、Chen Jason Zhang、Xiao-Yong Wei、Yuanfeng Song
- 首次可核实的论文公开公告：2026-12-21（[arXiv 当日新公告](https://arxiv.org/list/cs.AI/new)；v1 元数据提交日期 2026-12-18，两者不混同；未发现更早的公开全文）
- 版本日期：2026-12-18（arXiv v1）
- arXiv ID：2612.30014；DOI：[10.48550/arXiv.2612.30014](https://doi.org/10.48550/arXiv.2612.30014)
- 原始论文：[摘要](https://arxiv.org/abs/2612.30014) · [全文 v1](https://arxiv.org/html/2612.30014v1)
- 代码/数据：[代码](https://github.com/wxxv/DuetHarness)

## 一句话结论

把策略模型与可执行 harness 交替训练，并用任务互斥的迁移批次验证修改，可以显著提升独立测试中的 Agent 表现。

## 真正新增的内容

不同于仅编辑固定模型的 harness，或先编辑再单次微调策略，本工作把二者视为共同收益博弈，交替学习近似最优响应。

## 核心方法（原文）

冻结策略时采集 rollout，压缩为错误与证据包；编辑器提出受 schema 限制的 hook 修改，以证据批次和未提供轨迹的任务互斥迁移批次共同评价。冻结 harness 时让策略在当前及历史 harness 上训练，减少策略对最新版环境的依赖。验证集选择策略—harness 配对 checkpoint，测试前冻结。

## 关键实验结果（原文）

表1：自身起点→最终 WebShop 成功率 22.2%→45.8%，ALFWorld unseen 41.8%→94.8%、seen 47.9%→90.7%，DBBench 59.0%→66.0%；WebShop 环境步数 7.8→4.4。表2 对比 policy-only、editor-only、顺序式等；交替方案更强。

## 证据质量与局限

作者仅测试一种 9B backbone 与三个环境，固定 hook schema、近似响应而非证明收敛至 Nash；正式训练/验证/测试互斥，测试仅对选定 checkpoint 运行一次，但没有证明跨环境或跨模型迁移。相对自身起点的增益不能等同于相对最强 baseline 的增益。

## 最接近的相关工作

Harness-R1（学习编辑器、固定策略）；ReAct、Reflexion（提示或反思而非双边训练）。

## 可复用设计 / 可验证的下一步（分析建议，非原文结论）

固定失败发现集、独立迁移批次和最终保留集；如改动 evaluator/harness 与策略，做 policy-only、harness-only、交替三臂实验，按错误类型记录修复、回归及成本，同时使用历史 harness 复测。
