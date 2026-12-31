# Claims Are Not Evidence: How the Grade of Evidence Shapes Repair, Learning and Monitoring in LLM Agent Systems

- 作者：Grynets, Oleg；Lyashkevych, Vasyl；Kovalchuk, Danylo；Babarytskyi, Dmytro；Koziuberda, Dmytro；Tsymbal, Viktoriia；Huseynov, Fuad；Fedorchuk, Ivan；Tsudzenko, Iryna；Mysiuk, Roman
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.47646 （arXiv:2612.47646v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：主线 1：RSI 闭环
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

执行成功、自我报告及独立业务真值不应视为同一证据等级。

## 新增内容与核心方法（原文）

在 Oracle→PostgreSQL 转换的六项研究中对比执行反馈、LLM judge、独立 Oracle 差分真值、经验规则和 prompt 修改；按可得证据区分修复、规则接受和监控。

## 可核实实验结果（原文报告）

3 个 judge 对 45 例与执行真值一致 28–35；只用执行反馈完成 84/87（首次 71），加自我诊断记忆 85/87 且 token 多约 23%。28 条经验中 7 条仅在 PostgreSQL 测试产生，Oracle 核验删除 6、修订 1；开发集正确接受中位数 17→46/80，保留集仅 10→11/36。

## 证据质量与局限

特定数据库迁移和部分既有观察；开发集与保留集差异揭示泛化风险，不能将执行成功或自报告视为业务准确率。

## 最接近的公开相关方向

Reflexion、差分测试、SWE-bench；强调独立真值与经验规则的证据等级。

## 可复用设计或下一步实验（分析建议，并非论文结论）

把成功报告、目标环境执行、独立语义验收分列；从已接受的案例随机复审，只有独立验收通过才进入经验库，保留独立任务检验。
