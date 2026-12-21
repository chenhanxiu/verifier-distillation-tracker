# Small Models, Safer Agents: Adaptive Runtime Supervision for Tool-Using LLMs

- 收录方向：长期主线 2｜生成式/概率 Verifier
- 作者：Zhengyang Shan、Yanjun Lin、Shuo Liu、Hechuan Guo、Yue Zhang、Qin Hu、Minghui Xu
- 首次可核实的论文公开公告：2026-12-21（[arXiv 当日新公告](https://arxiv.org/list/cs.AI/new)；v1 元数据提交日期 2026-12-18，两者不混同；未发现更早的公开全文）
- 版本日期：2026-12-18（arXiv v1）
- arXiv ID：2612.30197；DOI：[10.48550/arXiv.2612.30197](https://doi.org/10.48550/arXiv.2612.30197)
- 原始论文：[摘要](https://arxiv.org/abs/2612.30197) · [全文 v1](https://arxiv.org/html/2612.30197v1)
- 代码/数据：原文未核实到公开实现链接；评测使用 OpenAgentSafety 等公开来源。

## 一句话结论

独立小模型生成结构化风险/置信度及原因，配合计划、动作、结果三门与历史证据，可减少跨步遗漏。

## 真正新增的内容

将分层 checkpoint 检查与全任务状态/历史追踪结合；确定性规则保留最终执行权限，低置信度触发升级而非强制作答。

## 核心方法（原文）

主 Agent 提交带类型的计划、工具调用和结果。监督模型输出建议标签、风险 0–100、置信度、风险类别、理由及可选修复；外部规则基于拒绝/升级阈值与硬约束决定 Allow/Reject/Escalate。运行记录用于更新经冲突检查及离线 replay 的允许规则。

## 关键实验结果（原文）

表5 的 19 条渐进漂移攻击中加入历史后模型捕获 2/19→17/19（10.5%→89.5%）；规则合并后的拦截 63.2%→94.7%。五轮 216 条适配轨迹的 slow-path 比率 91.67%→58.80%；54 条留出测试 64.81% vs 冻结 96.30%。OpenAgentSafety 留出银标签上 1B 监督模型微调 balanced accuracy 30.09%→74.22%，false allow 87.91%→5.58%（表9）。

## 证据质量与局限

重点是安全和授权风险，不是一般任务质量；风险/置信度未展示人类真实概率校准。历史消融只有 19 个攻击；银标签来自模型审阅，未重新执行环境，false allow 不是线上实际违规率。

## 最接近的相关工作

AgentSentinel、规则层 ACE、OpenAgentSafety；区别于只看单步工具调用。

## 可复用设计 / 可验证的下一步（分析建议，非原文结论）

在通用轨迹 verifier 中保留三个证据 checkpoint、类型化风险与拒判字段；将历史开关和证据完整性做配对消融，按漏判类别计 recall、错误升级率、有效覆盖与保留集表现。
