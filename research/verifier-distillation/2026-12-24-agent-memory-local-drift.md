# When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments

- 收录方向：短线
- 作者：Liang, Yunhao；Meng, Li；Ni, Shiwen
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.38409
- DOI：https://doi.org/10.48550/arXiv.2612.38409
- 项目、代码或数据：https://github.com/dududuck00/agent-memory-boundaries

## 一句话结论

把已变更、仍有效和组合依赖的任务分开，能定位错误影响究竟传播到了哪里。

## 核心方法与新增内容

跨规则文本、SQL 与有状态 API 构造五组局部漂移，从不变条款、变化条款和多条款组合三个切面检查经验迁移。

## 原文实证

两组 RuleArena 的变更条款上，照搬旧卡片得到 0/48；无范围更新在部分未变与多条款切面降到 0/36。

## 证据质量与局限

实验人为布置可知漂移；原始数据中漂移的位置及强度未必清楚。

## 可验证的下一步

把依赖前序状态的后续任务和无依赖题分层，再单独检查混合依赖场景。
