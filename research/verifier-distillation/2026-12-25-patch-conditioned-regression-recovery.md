# Patch-Conditioned Regression Recovery from Partial Success in Coding Agents

- 作者：Anh, Lang Hong Nguyet；Luong, Ho Viet Duc
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.41320](https://arxiv.org/abs/2612.41320)
- 代码/项目/数据：[https://huggingface.co/datasets/DataRepo/pcrr-artifact](https://huggingface.co/datasets/DataRepo/pcrr-artifact)
- 收录方向：主线 4｜职业及专业工作 Agent benchmark

## 一句话结论

用真实部分成功补丁作为恢复任务起点，要求既保留已经实现的目标又消除新引入的回归。

## 新增内容与核心方法

在 43 个真实问题上采集 67 个经验证的部分成功补丁；14 个问题具有多个不同候选状态。恢复 Agent 必须满足原始修复目标和回归消除两套检查。

## 原文实验结果

recover@1 仅 11.9–23.9%；同一问题从不同部分成功状态出发的恢复难度不同。

## 证据质量与局限

只涉及有限代码问题和已知回归，不能直接推断开放式多工具长期恢复；候选状态分布也可能有筛选偏差。

## 最接近的相关工作

SWE-bench、迭代自修复评测；以有条件的已改状态而非干净初始问题作为测试对象。

## 可验证的下一步（分析建议，非论文原文结论）

从同一任务保留多个历史状态或部分成功快照，独立评估恢复旧条件与新增任务成功；用状态配对而不只按任务平均。
