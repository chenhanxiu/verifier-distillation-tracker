# Criterion-Level LLM Judging Improves Human Alignment in Enterprise Evaluation

- 收录方向：短线
- 作者　Adam Niedziałkowski、Patryk Skalski、Bartosz Ziółko、Konrad Wadas、Damian Jaglowski、Jakub Zawadzki、Jan Nowak、Mariusz Mikoszek、Michal Stadryniak、Amadeusz Hercog
- 首次公开　2026-12-16（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-15 UTC）
- 原始论文　[arXiv:2612.24087](https://arxiv.org/abs/2612.24087)
- 代码与数据　作者报告提供两款 Judge 的运行产物与分析流程，未核实独立下载地址。

## 核心方法

固定 63 个问题的答案和人工制定的 182 条二元标准，比较整体打分、整体计数、批量逐条输出、每条标准独立调用。Gemini 与 Sonnet 的各机制各运行 100 次。

## 原文结果与局限

每条独立调用在两款 Judge 的问题级指标上平均排名最高。逐条一致性相对批量方案的 Cohen κ 差值为 +0.027 与 +0.010，但机制间成对比较未达统计显著。只有约 12–16 个标准曾判错，且正负错误不对称。运行次数无法替代更多独立易错样本，限制来自单一内部领域和少数信息量较高的标准。见原文 §7 和附录。

## 可验证的下一步

固定输出和证据，比较每条单判与批量逐条判。优先纳入人工已确认的各类漏判以及外观相近的正常对照，按题目配对汇报召回、误报、重复稳定性与调用成本。
