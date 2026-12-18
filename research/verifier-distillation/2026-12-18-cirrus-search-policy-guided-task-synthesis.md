# Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis

- 收录方向：1｜RSI 评测闭环
- 作者：Siqi Miao, Xuehan Xiong, Youbao Tang, Bo Wu, Pan Li, Ting Yu
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 09:52:55 UTC（arXiv submission history）
- arXiv ID：2612.28290；DOI：10.48550/arXiv.2612.28290
- 原始论文：https://arxiv.org/abs/2612.28290（v1：https://arxiv.org/abs/2612.28290v1）
- 代码/数据：未在核读正文中确认独立公开代码链接。
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
让当前搜索策略生成位于自身能力边界的新任务，再用可验答案和证据奖励迭代更新。

## 真正新增的内容与核心方法
在 6.45 亿文档本地搜索环境中，从知识图构造多跳问题，以当前策略的求解情况筛选难度；SFT 后两轮 RL，第一轮新策略参与第二轮数据生成；只有最终答案正确才给证据覆盖、压缩保留辅助奖励，避免证据分数替代任务成功。

## 原文实验结果
内部同集基座 17.5%、SFT 46.8%、RL1 69.6%、RL2 73.1%；最终固定库 BrowseComp-Plus 95.5%，live BrowseComp 85.6%、HLE text+tools 55.4%、DeepSearchQA 88.0%；本地检索在 3,923 条保留查询上支持页 top10 召回 73.9%。

## 证据质量与局限
固定内部评测用于跟踪，独立公共基准验证最终性能，但不能完全归因第二轮增益为数据刷新（预算/迭代亦变）；单答案任务及语言覆盖限制，公开环境并非实时网页。

## 最接近的相关工作
近邻：BrowseComp-Plus、DeepSearchQA 搜索基准，以及固定数据 RL；差别是当前策略参与课程构造。

## 可验证的下一步（分析建议，不是原文结论）
在总预算相同的条件下对比静态难数据与策略刷新数据，每轮用同一盲测和不同问题家族报告成功、证据覆盖和检索分布。
