# What Should LLM Agents Learn from Their Peers? Selective Experience Transfer with FLEET

- 作者：Yang, Ruiyi；Yin, Du；Li, Zechen；Li, Lihuan；Chen, Baiyu；Wang, Jiru；Razzak, Imran；Xue, Hao；Salim, Flora D
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.48281 （arXiv:2612.48281v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：主线 1：RSI 闭环
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

同伴成功轨迹有策略依赖，过滤后再迁移可避免成功示范传播错误。

## 新增内容与核心方法（原文）

FLEET 用两路记忆：成功轨迹遮去依赖原策略的动作及紧邻结果；失败轨迹只有成功重试、测试或证据支持才提炼条件规则。冻结模型在接收方策略任务上检验经验。

## 可核实实验结果（原文报告）

三个模型 11 个过程迁移设置中组合经验与规则 10 个平均优于单一路径；AppWorld 无同伴解决的任务上报告增加 Qwen 完成率 11 pp；Airline 策略冲突时错误从 63/112 到 16/112。

## 证据质量与局限

固定练习池、三个模型、两个模拟域策略；遮蔽仍可能被后续记录泄漏；跨组织需权限与数据脱敏。

## 最接近的公开相关方向

Reflexion、AutoGuide、ReasoningBank、Memp；新增双策略结果评估与选择性遮蔽。

## 可复用设计或下一步实验（分析建议，并非论文结论）

为同一轨迹按来源策略和目标策略双重验收；仅存储经重试证实的条件规则，在未见任务上检验增益、策略冲突和回归。
