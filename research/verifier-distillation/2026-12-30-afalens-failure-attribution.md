# Read Forward, Diagnose Backward: Decoupling Decisions in Multi-Agent Failure Attribution

- 作者：He, Xinrui; Darbari, Mayank; He, Jingrui; Wu, Liang
- arXiv ID：2612.41921
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-25（UTC）
- 版本：v1，2026-12-25（UTC）
- 原文：<https://arxiv.org/abs/2612.41921>
- DOI：<https://doi.org/10.48550/arXiv.2612.41921>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

失败归因应区分当时可用信息与事后完整轨迹，先定位角色再定位步及错误类型。

## 真正新增的内容与核心方法（原文）

AFALens 单 LLM judge 前向浏览 trace 按行动在当时信息下的可预测性定位 Who，反向回顾完成轨迹判断该角色决定步 When 和错误类型 What；共享 prefix 缓存。

## 实验结果（原文报告）

在 Who&When Pro 和 AEGIS、5 judge 上三项及联合准确均改善，输入 token 处理约降 85%。

## 证据质量与局限（分析）

标签和模型归因仍非真正反事实；若前向 Who 错误后续诊断会受限。

## 最接近的相关工作或比较基线

Who&When、AEGIS、LLM trace judge。

## 可复用设计 / 可验证下一步（分析建议）

用独立专家 adjudication 分别测试 Who/When/What，后续症状只标传播关系，另外以根因修复回放验证。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
