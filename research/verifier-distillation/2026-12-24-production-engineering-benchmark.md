# Production Engineering Benchmark (PEB): Grading AI Agents on Live Production Systems

- 收录方向：职业／专业工作 Benchmark
- 作者：Dubey, Shrey；Jain, Moida Praneeth；Lubrano, Kate M.；Bhalla, Naman；Singh, Aishvarya Vishvesh；Shukla, Manish；Whiting, Mark E.
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-22（UTC）
- 原文：https://arxiv.org/abs/2612.37838
- DOI：https://doi.org/10.48550/arXiv.2612.37838

## 一句话结论

在发布后的运行状态上给生产工程变更打分。

## 核心方法与新增内容

41 个来自五类工程职能的任务。Agent 在仍运行的可控环境里接手不完整工单、查线上状态或历史记录，经 Git 与发布流水线提交。回放重启、调度和迟到数据，另算损害与适当暂缓。上线前用已知正确、部分正确和典型错误解测试评分器。

## 原文实证

正文 §4、§7 报告 40 个模型，最高完全解决率 31%；被标为已完成的运行中，76% 在状态回放后得分低于 0.5。

## 证据质量与局限

论文宣布公开 10 项，其余留出。部分评分组件按任务类型变化，跨域复现应保留任务与评分器的对应版本。

## 相关工作

SREGym、DevOps-Gym 分别聚焦在线服务诊断、构建和部署。

## 可验证的下一步

为交付时正确但后续失效的用例添加延迟验收点，并对完整、部分和有副作用的对照解验分。
