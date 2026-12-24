# RushHour: A Recovery Framework and Correctness Benchmark for LLM-Based Repair of HPC Workflows

- 收录方向：职业／专业工作 Benchmark
- 作者：Pan, Haochen；Chard, Ryan；Oh, Song Young；Raj, Suman；Nguyen, Hai Duc；Chard, Kyle；Foster, Ian
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-22（UTC）
- 原文：https://arxiv.org/abs/2612.38027
- DOI：https://doi.org/10.48550/arXiv.2612.38027

## 一句话结论

将修复正确、必须交给人工、完成但偏离科研意图区分开。

## 核心方法与新增内容

WFB 在 Dask、Parsl、Ray 中构建 101 个可复现失败，其中 62 个源于公开报障。RushHour 用科研意图、资源与站点约束校验修复前后的执行。

## 原文实证

论文 §V 中可修复故障的正确修复率为 85%–97%，必须人工介入时的正确停止率为 49%–94%。

## 证据质量与局限

覆盖三个框架，结果随流程和模型变化；作者称待论文接收后公开代码及基准。

## 相关工作

领域相近的 HPC 工作流故障恢复研究通常以重启或执行结果为中心。

## 可验证的下一步

给每类错误标记可恢复、需澄清、需升级人工，分别统计修复正确率和误重试率。
