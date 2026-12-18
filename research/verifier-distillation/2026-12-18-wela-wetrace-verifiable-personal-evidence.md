# WeLA: Everything as Evidence for Local Personal Agents

- 收录方向：3｜长程 Personal/Mobile Agent benchmark
- 作者：Zhiqiang Yuan, Jinzhe Liu, Liwei Yang, Yang Liu, Qiwei Yan, Zhongyan Hou, Yu Qiu, Xudong Yan, Peixiang Luo, Jiapei Zhang, Ying Deng, Jie Zhou, Jinchao Zhang
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 08:30:27 UTC（arXiv submission history）
- arXiv ID：2612.28175；DOI：10.48550/arXiv.2612.28175
- 原始论文：https://arxiv.org/abs/2612.28175（v1：https://arxiv.org/abs/2612.28175v1）
- 代码/数据：作者称数据模型待批准后开放。
- 证据：论文摘要；以下数值为作者报告，未经独立复现。

## 一句话结论
个人 Agent 评测应检验记录级证据是否充足和可恢复，而不只是最终答对。

## 真正新增的内容与核心方法
WeTrace 构造 238 个合成个人世界、65.7 万生活事件、78.5 万五源记录和 3.8 万封闭证据任务；约 66% 跨源。WeLA-H 用可寻址证据 ledger、证据角色分类来管理活跃上下文和恢复；WeLA-R 以答案质量为上限，引用/检索质量决定剩余奖励。评分包括 Macro Evidence F1、答案质量和证据 grounding，便于检查跨记录漏证据。

## 原文实验结果
作者报告受限上下文下 WeLA-H 的 Macro Evidence F1 高于对照 harness；六指标跨模型平均相对改善 26.8%。

## 证据质量与局限
合成世界与真实个人生活分布不同；静态封闭证据任务不覆盖真实 GUI 操作后验状态，数据和模型需内部批准后发布，当前难复现。

## 最接近的相关工作
近邻：跨会话记忆与长上下文检索基准；区别为有记录级真值、证据恢复和跨源覆盖。

## 可验证的下一步（分析建议，不是原文结论）
设计完整证据/删除关键证据/加入干扰记录三种配对条件；分开测答案正确、必要证据召回、错误引用及无法确认时的拒判。
