# Reliability for Analytics Agents: One-Hop Retrieval, Deterministic Computation, and Single-Source Truth Maintenance

- 收录方向：短线
- 作者　Dong Hyeon Park、Yikai Zhao、Saurabh Pandey、Pradeep Kumar Misra、Arun Bhat Kottur
- 首次公开日期　2026-12-15（arXiv 新论文公告，北京时间）
- 版本　v1（2026-12-15 公告）
- 原始论文　[arXiv:2612.19310](https://arxiv.org/abs/2612.19310)
- 代码与数据　未核实到可下载的公开实现或数据

## 核心方法

把每个问题映射到有类型的指标节点。Agent 读取相邻的口径、切片与约束，实际数值交给确定性引擎沿依赖链重算。引擎在证据不足或口径不适用时显式产出缺项或拒答信息。

## 原文结果与局限

供应链报表实验使用三个语言模型、39 道有数字真值的问题和 1,999 次运行。按 0.5% 容差，知识图谱方案正确率为 82%–90%，文本技能基线为 67%–75%。作者报告 25 次数据不足时系统均拒答并说明缺项。问题领域单一，重复运行多于独立题目，且数值回答的正确率不能直接作为对第三方 Agent 回答的矛盾检出率。

## 可验证的下一步

为数值一致性评测建立确定性重算基准，显式记录输入、单位、公式版本和复算值。人工标注同一批轨迹中的数值一致、矛盾与证据不足，在固定证据下比较自由判断、提供重算结果和直接规则判定的矛盾召回与误报。
