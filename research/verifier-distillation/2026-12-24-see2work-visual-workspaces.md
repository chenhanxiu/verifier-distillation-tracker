# See2Work: Benchmarking Working Agents in Realistic Visual Workspaces

- 收录方向：职业／专业工作 Benchmark
- 作者：Fang, Zhen；Liu, Xinyu；Zhang, Zhiming；Zhu, Yiran；Su, Qisheng；Li, Haodong；Lv, Yongxuan；Liu, Ziyan；Shi, Kou；Ye, Yixuan；Chen, Zehui；Chen, Lin
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.39200
- DOI：https://doi.org/10.48550/arXiv.2612.39200
- 项目、代码或数据：https://see2work.github.io/

## 一句话结论

让职业交付物的每项评分都能追溯到工作区中的具体证据。

## 核心方法与新增内容

120 项任务覆盖九个职业域和 24 类场景。以图像、视频及文件构成工作区，人工审查证据图、任务和评分口径；文件有效性、内容项和功能验证分层，两个评测 Agent 对功能独立验收。

## 原文实证

九种模型与脚手架组合的规则项通过率 46.3%–68.9%，整项全部达标仅 2.5%–11.7%。

## 证据质量与局限

任务覆盖广但每域样本有限；自动评测模型可能共享偏差，争议仲裁仍依赖模型。

## 相关工作

GDPval 同样评职业交付物，See2Work 增加可定位的图像和视频证据。

## 可验证的下一步

让证据表、任务要求和 rubric 共用同一证据 ID，并同时报告分项和整件交付通过率。
