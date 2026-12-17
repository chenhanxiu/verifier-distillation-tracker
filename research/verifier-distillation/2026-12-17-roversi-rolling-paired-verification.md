# RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams

- 收录方向：递归自我改进
- 作者　Hui Liu、Ziwei Wu、Ziwei Dong、Yan Han、Juanhui Li、Xing Wu、Hongye Sun、Rui Mao、Zhiji Liu、Qi He
- 首次公开　2026-12-17（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-15 UTC）
- 原始论文　[arXiv:2612.25282](https://arxiv.org/abs/2612.25282)
- 代码与数据　[代码](https://github.com/roversi-paper/RoVeRSI) · [项目](https://roversi-paper.github.io/)

## 一句话结论

把改动的提出与验收隔开，用后续任务做配对验证并保留撤回机制，可削弱一次错误反馈对演化的影响。

## 方法与新增

从当前反馈批次提出配置改动，记录来源、适用条件和先决改动。候选只在后续、未参与提案的任务上以有无改动的配对执行收集证据。达门槛后合入，持续监控，证据逆转时移除或重提。演化使用同一含噪反馈流，最终分数在留出集核验。

## 原文证据与局限

含噪条件下，公开 ServeLearnBench 银行任务的留出分数为 92.70，同表 Meta-Harness 为 88.20。RoVeRSI 在该任务保留约 89.5% 的干净反馈增益。取消合入前验证后，含噪时跌至 85.96，干净时略升至 98.88。噪声由实验注入，研究范围为两个数据域。未来任务重用同一来源的系统性错误时，滚动验证仍可能一致偏误。见表 1–2。

## 相关工作与下一步

[Continual Harness](https://arxiv.org/abs/2605.09998) 也研究部署期间持续适配。可用时间切片复跑近似真实的错误流，保留以人工抽验的回归锚点，比较同批合入和次批复验的收益、回退和处理成本。
