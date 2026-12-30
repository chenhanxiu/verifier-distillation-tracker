# BenchAudit: Auditing Construct Validity and Oracle Reliability in App-Generation Benchmarks

- 作者：Yang, Xikai; Liu, Xuan; Sun, Dong; Wu, Wenyang; Bi, Hongbo; Kong, Lingtao; He, Jiawei
- arXiv ID：2612.45996
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.45996>
- DOI：<https://doi.org/10.48550/arXiv.2612.45996>
- 代码 / 数据 / 项目：<https://anonymous.4open.science/r/BenchAudit-DC70/>
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

元评测须区分指标测量的构念、Judge 可靠性和聚合规则敏感性。

## 真正新增的内容与核心方法（原文）

从源码重建公式、全体 corpus 明确分母、字节级相同 prompt 控制重评分，同一证据重算十种聚合规则，再形成五条校准规则。

## 实验结果（原文报告）

2120 条生产条目、172 workspace；2119/2119 可查成功率实际等价于生成并启动 gate；有业务测试的 1906 满分条目中 1879（98.6%）至少一项业务测试失败；相同五 agent 的排序按维度逆转。

## 证据质量与局限（分析）

业务测试通过率也是代理指标，非全部真实体验；单平台、部分数据不可公开复现。

## 最接近的相关工作或比较基线

应用生成评测、construct validity 和 oracle reliability。

## 可复用设计 / 可验证下一步（分析建议）

对指标逐一画出需求→证据→评分代码→聚合，固定 trace 独立重评分，抽查满分与失败的实际业务证据。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
