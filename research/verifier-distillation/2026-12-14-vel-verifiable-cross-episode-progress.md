# VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents

- 收录方向：长期主线｜RSI
- 作者：Zhengzhou Cai、Yuxin Chen、Siyue Hao、Ziang Ye、Zihan Wang、Zhiyuan Yao、Fan Wu、Qi Gu、Xiang Wang、An Zhang
- 首次可核实公开：2026-12-14（此 arXiv 版本的公开公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-11 08:11:54 UTC
- 原文：[arXiv:2612.18128](https://arxiv.org/abs/2612.18128)
- DOI：10.48550/arXiv.2612.18128
- 代码或数据：未核实作者代码；正文附训练及重试口径。

## 一句话结论

奖励相邻尝试间可验真的进展差，可以训练 Agent 把过去尝试中的经验变成下一次的行动改进。

## 新增内容与核心方法

同一任务重置环境后逐轮尝试，下轮接收前一轮蒸馏出的经验。EGAR 用环境可验真的部分进度及相邻两轮差值给经验分配信用。对比基线控制轨迹预算。不同任务实例的跨任务评测与同题重试分列，并将仅在 Minesweeper 训练的系统放到 ALFWorld 验证。

## 结果、证据与局限

四个基准中，首次到第三次尝试的平均相对提升为 49.3%。Minesweeper 的三次内成功率为 88.3%，比 LaMer 高 13.9 个百分点。跨任务实验中 ALFWorld 的总成功率为 37.18%，比 GRPO 高 7.69 个百分点。迁移来自同类任务的相邻实例，主要训练形式仍是同题重试，且梯度训练依赖稳定的可验证部分进度（表 1、2，附录 A）。

## 最接近的工作与下一步

RetroAgent 也通过回顾反馈改进尝试，VEL 显式用相邻可验证进度度量经验价值。可固定尝试预算，比较保留经验、无经验和随机经验三组，同时报告同题重试与陌生实例迁移。
