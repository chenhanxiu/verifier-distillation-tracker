# Does a Benchmark Auditor Beat Flagging Everything? Pricing Defects in Evaluation Environments by Expected Loss

- 作者：Theodoro, Caio；Sberse, João Vitor Basso；Theodoro, Matheus
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.49351 （arXiv:2612.49351v1）
- 公开代码/数据/项目页：https://github.com/caiotheodoro/assay；https://huggingface.co/datasets/caiotheodoro/assay-corpus；https://huggingface.co/spaces/caiotheodoro/assay-demo
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

审计不只应统计发现数量，还应证明确实优于全标记/不标记的简单决策。

## 新增内容与核心方法（原文）

Assay 11组动态 probe覆盖16缺陷类型，以漏报、误报成本计算 expected loss；四级证据独立性、预注册 held-out 对照、已确认外部缺陷对比随机同标记率。

## 可核实结果（原文报告）

33环境54注入缺陷开发集预期损失474→57，但25环境为作者自建；87 inspect_evals held-out任务未发现任何40个已标缺陷；62 τ²-bench已独立修复缺陷召回0.339，对随机 p=0.486。

## 证据质量与局限

外部检验不支持开发集亮眼结果；成本比和缺陷流行率敏感，部分标注来自模型而非独立人类。

## 最接近的公开相关工作

BenchGuard、ABA、BenchJack；以成本和 negative result 检查审计效用。

## 可复用设计或下一步实验（分析建议，非论文结论）

元评测模块验收设 flag-all、flag-none、随机同检查量三个基线，预注册外部留出缺陷池，报告不同漏/误成本下效益。
