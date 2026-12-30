# HandoffHarness: Adaptive Task Recovery Across Human-Agent Handoffs on Mobile Devices

- 作者：Wang, Ruiqi; Lyu, Shengzhe; Ling, Chensheng; Xu, Weitao
- arXiv ID：2612.44234
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.44234>
- DOI：<https://doi.org/10.48550/arXiv.2612.44234>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 3 — Personal / Mobile / 长程 Agent Benchmark

## 一句话结论

把用户临时接管但目标不变设计成可复现的手机任务恢复评测。

## 真正新增的内容与核心方法（原文）

HandoffBench 200 个任务实例、18 个手机应用、5 类接管；同一任务比较不间断与接管后恢复，检查已完成步骤保留、未完成需求和用户合法修改。HandoffHarness 将恢复计划与 GUI 执行解耦，另在四台 Android 手机实测。

## 实验结果（原文报告）

13 个 GUI agent 直接恢复全部下降，最大 20.63pp；恢复率汇总 57.48→68.15%；实机成功率 30.00→41.88%。

## 证据质量与局限（分析）

预设接管类型及模拟环境不能覆盖任意用户行为；实机样本较小，不等于长期部署稳定性。

## 最接近的相关工作或比较基线

AndroidWorld、MobileAgentBench、人机协作恢复。

## 可复用设计 / 可验证下一步（分析建议）

做同状态无接管、合规用户编辑与恢复三臂对照；将重复动作和覆盖用户修改独立评分。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
