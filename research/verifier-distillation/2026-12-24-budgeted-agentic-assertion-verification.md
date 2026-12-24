# Efficient Assertion Judgment Needs More than a Good Detector: A Measurement Audit of Budget-Constrained Agentic Verification

- 收录方向：短线
- 作者：Li, Mujing
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-22（UTC）
- 原文：https://arxiv.org/abs/2612.37895
- DOI：https://doi.org/10.48550/arXiv.2612.37895
- 项目、代码或数据：https://github.com/But-Not-Yet/claim-verify-audit

## 一句话结论

证据候选召回得到的收益需要在最终判决层复核。

## 核心方法与新增内容

分别审计选择标签、预算、覆盖率、批量执行和缓存成本，拆开选中错误与验证器纠错。

## 原文实证

在 343 个标注完备来源中，固定每份三条的预算时，MiniCheck 比长度基线多选 19 个错误，最终只多检出 8 个。

## 证据质量与局限

语料是编码 Agent 报告，固定证据和预算；不同误判成本会改变最优路由。

## 可验证的下一步

逐题记录标准证据是否存在、是否入选、是否被裁判正确使用，将失败分配到各阶段。
