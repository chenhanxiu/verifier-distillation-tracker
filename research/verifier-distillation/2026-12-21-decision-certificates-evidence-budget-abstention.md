# Decision Certificates Without a Shared Snapshot: Budgeted Evidence Planning for Tool-Using Agents

- 收录方向：短线
- 作者：K. Bhargavi、Muralidhar Kurni
- 首次可核实的论文公开公告：2026-12-21（[arXiv 当日新公告](https://arxiv.org/list/cs.AI/new)；v1 元数据提交日期 2026-12-18，两者不混同；未发现更早的公开全文）
- 版本日期：2026-12-18（arXiv v1）
- arXiv ID：2612.31172；DOI：[10.48550/arXiv.2612.31172](https://doi.org/10.48550/arXiv.2612.31172)
- 原始论文：[摘要](https://arxiv.org/abs/2612.31172) · [全文 v1](https://arxiv.org/html/2612.31172v1)
- 代码/数据：原文声明释放 planner、replay fixtures 和 verifiers；未核实独立代码链接。

## 核心方法（原文）

面向多个异步数据源的匹配 roster 阈值规则，源本地双 revision fence 限定观察窗口；以各组计数上下界计算可独立复核的阈值 decision certificate。动态规划估计请求剩余组计数后最乐观的界限，如即使补数据也不可判定便拒判。PostgreSQL、SQLite fixture 演示 receipts 和独立 verifier。

## 可核实的结果（原文）

6,435 个采购与县级 replay 场景（6,405个不同窗口-规则-阈值组合），budget=4 时相对同一贪心策略保留所有裁决，采购额外请求减少26.8%、县级减少37.9%；已出判定均与对齐参考一致。采购规则包括发票有记录但无正收货余额的计数；回放不覆盖一般语言推断。

## 证据质量与局限

确定性脚本策略和聚合计数规则，不是 LLM Judge；无共享快照时很多场景无法裁决，尤其近阈值；零已决错误不等于零遗漏。重复窗口及受限规则不能直接推论到复杂会话的任意金额运算。

## 通用 Agent 评测实验建议（分析建议，非原文结论）

将数字一致性 verifier 拆成可重算的规则与自然语言抽取；对缺失、时间不一致、矛盾来源使用显式 unknown/补证/确定冲突状态，按证据完整度报告 coverage 与已决错误率；记录每条数字的来源、单位、时间与可复算表达式。
