# Agreement Where It Counts: LLM Judge Validity at the Decision Boundary

- 作者：Balaji, Vignesh; Bruce, Melvin Smith Sam
- arXiv ID：2612.43286
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.43286>
- DOI：<https://doi.org/10.48550/arXiv.2612.43286>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

Judge 的全局一致率可能掩盖通过线附近的系统性误判。

## 真正新增的内容与核心方法（原文）

在 MT-Bench 和 HelpSteer2 上事前定义 close call，与清晰样本比较六 Judge；分离 tie handling 和标度偏移，留出阈值校准。

## 实验结果（原文报告）

close call 一致率差 MT-Bench 47–51pp、HelpSteer2 12–15pp；tie precision 83–93% 但 recall 9–14%；HelpSteer2 相邻 2/3 人工等级 AUC 0.58–0.62，清晰样本 0.83–0.87。

## 证据质量与局限（分析）

静态回答评价不等于 Agent 轨迹，人工 tie 也有噪声；边界定义、样本难度决定实测差。

## 最接近的相关工作或比较基线

MT-Bench、HelpSteer2、人类偏好 Judge calibration。

## 可复用设计 / 可验证下一步（分析建议）

围绕 pass/fail 阈值建立盲标对照组，报告边界 false reject、false accept 和 abstain coverage。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
