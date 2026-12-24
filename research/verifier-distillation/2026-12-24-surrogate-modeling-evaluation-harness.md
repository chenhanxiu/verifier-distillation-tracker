# A harness for evaluating coding agents that build surrogate models

- 收录方向：职业／专业工作 Benchmark
- 作者：Bolt, Maxwell；Reimer, Maurice；Bilionis, Ilias
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.39727
- DOI：https://doi.org/10.48550/arXiv.2612.39727

## 一句话结论

固定数据、时限、会话隔离和评分，只改变科学建模工具供给。

## 核心方法与新增内容

用统一 harness 比较裸 Agent、有领域技能的 Agent、加规划工具的 Agent；十项任务覆盖表格建模和 PDE 代理，最终在 Agent 不可见的测试集机械验收。

## 原文实证

每个任务每种配置运行十次，共 300 次，283 次交付通过；报告将重复运行用来估计通过率可信度。

## 证据质量与局限

仅十种问题且总体通过率较高。结论限于代理模型构建，未覆盖广泛的科研流程。

## 相关工作

科学编程基准通常以结果型任务为主，本工作额外把评分访问和重复性写入 harness 边界。

## 可验证的下一步

为题目校准保留未见测试集，把逐题重复通过率与总体得分一同汇报。
