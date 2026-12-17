# StatValidBench: Benchmarking Statistical Conclusion Support in Data Analysis Agents

- 收录方向：短线
- 作者　Liang You、Jingzhuo Hu、Zhiyin Zhou、Chuchu Wu、Di Zhu、Ziwei Wang、Chen Xie
- 首次公开　2026-12-17（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-16 UTC）
- 原始论文　[arXiv:2612.26972](https://arxiv.org/abs/2612.26972)
- 代码与数据　[代码](https://github.com/liangyou03/StatValidBench)

## 核心方法

用 72 个模拟任务和 20 个公开数据任务核对 Agent 最终的统计结论。模拟真值使用预先指定的可执行分析重算。公开数据真值由专家按完整任务和可运行记录确认。参考 Agent 分别恢复分析目标、执行计算、留存证据并核验结论是否由证据支持。

## 原文结果与局限

六模型同题配对，72 个模拟任务上受支持的答案从 320/432（74.1%）升至 369/432（85.4%）。公开数据只有 20 题。实验验证统计结论是否受支持，未单独隔离哪一步核验贡献最大，也未直接验证账单一致性召回。

## 可验证的下一步

将业务金额题拆成口径选择和确定性复算两步。用同一份真值逐一替换口径、输入和报告结果，检验 Judge 能否定位各阶段的漏判。
