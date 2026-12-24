# DocLayout-MM-RAG Bench: A Provenance-Linked Benchmark for Document-Structure Representation, Supporting-Evidence Retrieval, and Answer Generation

- 收录方向：短线
- 作者：Brown, Andrew；Baker, Christopher；Rafferty, Karen；Devereux, Barry
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.38955
- DOI：https://doi.org/10.48550/arXiv.2612.38955
- 项目、代码或数据：https://doi.org/10.5281/zenodo.25562830

## 一句话结论

用标准证据输入给出证据检索与答案判断的可分离对照。

## 核心方法与新增内容

对 80 份报告、1,559 条证据锚定问答进行模拟检索，分开评估文档结构、证据召回和答案生成。

## 原文实证

作者报告模型 Judge 口径下，无证据 22.19%，自动检索 74.86%–87.24%，输入标准支持证据 92.82%。

## 证据质量与局限

样本是有复杂版式的文档问答，且准确率依赖模型评分；无法直接外推到跨日 Agent 行动。

## 可验证的下一步

固定题与评分器，复跑无证据、实际检索、标准证据三组，估计证据补齐后的可恢复空间。
