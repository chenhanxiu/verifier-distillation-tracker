# AgenticOps: Accepting the Work of Coding Agents on Evidence, Not Agreement

- 作者：Duan, Yongyao; Gan, Xiangzhen; Luo, Peng; Lei, Da; Wang, Zhihong; Chen, Fang; Chen, Ran
- arXiv ID：2612.45715
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.45715>
- DOI：<https://doi.org/10.48550/arXiv.2612.45715>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

独立验收与同伴同意应分开，防止共享误解进入回归集。

## 真正新增的内容与核心方法（原文）

预定义验收约束、检查 merge exact version、任务所有权与可恢复 commit；对七个从头项目的 21 实现比较作者/同伴测试与隐藏测试，调查实际合并记录。

## 实验结果（原文报告）

14 个全过自身测试仅 1 个全过隐藏测试；15 对里 9 对 peer 测试偏好 hidden 低分实现；可选批准分支 380 变更 297 无批准或 agent review。

## 证据质量与局限（分析）

七项目小样本、单组织观察非因果；隐藏检查亦需审计。

## 最接近的相关工作或比较基线

AgentOps、独立 software test oracle。

## 可复用设计 / 可验证下一步（分析建议）

固定待交付版本，独立编写 acceptance test 并严格隔离出题和作答；对通过作者测试却失败的产物复核。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
