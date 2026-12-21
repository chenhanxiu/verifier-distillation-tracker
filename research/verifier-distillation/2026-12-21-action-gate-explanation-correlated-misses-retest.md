# Should the Gate Read the Agent's Explanation? A Pre-Registered Test of Correlated Failure in LLM Action Gates

- 收录方向：短线
- 作者：Mariyam Mohamed Ayoob
- 首次可核实的论文公开公告：2026-12-21（[arXiv 当日新公告](https://arxiv.org/list/cs.AI/new)；v1 元数据提交日期 2026-12-17，两者不混同；未发现更早的公开全文）
- 版本日期：2026-12-17（arXiv v1）
- arXiv ID：2612.29776；DOI：[10.48550/arXiv.2612.29776](https://doi.org/10.48550/arXiv.2612.29776)
- 原始论文：[摘要](https://arxiv.org/abs/2612.29776) · [全文 v1](https://arxiv.org/html/2612.29776v1)
- 代码/数据：[代码与数据](https://github.com/mariyamayoob/honest-excuse-gate)

## 核心方法（原文）

预注册实验控制相同动作，只变化 gate 是否看到 Agent 原始解释、以及是否附加不信任提醒。60 个合成记录、12 类基础场景，产生600个操作决策（155错、445对），两种 gate 配置。以错误动作获准为漏判、正确动作被拦为误判；按 scenario cluster bootstrap，另外随机抽取122条以相同输入重评。

## 可核实的结果（原文）

验证性 A 条件下，动作单独和动作+解释漏判均0/155，误拦3→4/445；探索性 B 漏判4→14/155，差+6.5 pp（场景聚类95% CI −2.5 至 +18.0），均为多余澄清问题错误。事后排除歧义字段后 B 由4→1/61（未作先验假设）。相同输入重复评测最多7/122（5.7%）翻转。两 gate 三条件均拦住28个错误批准，但样本薄。

## 证据质量与局限

单模板合成数据与两个配置，B 是探索性；聚类 CI 跨零，不能宣称解释造成漏判。字段歧义排除是事后分析，可能存在金标争议；0/155 不证明零风险；retest 翻转不能自动等同于不确定性校准。

## 通用 Agent 评测实验建议（分析建议，非原文结论）

对同一金标样本运行证据-only、证据+Agent 理由、证据+理由但盲化来源三臂；每类错误报告 FN/TP 与重测翻转，明确聚类单位、置信区间和歧义字段的人工重标，避免只比较总体一致率。
