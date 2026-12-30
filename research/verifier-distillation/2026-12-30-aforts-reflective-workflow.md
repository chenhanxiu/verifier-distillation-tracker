# AFORTS: Reflective Tree Search with Pareto Guidance for Agentic Workflow Optimization

- 作者：Nguyen, Viet Anh; Truong, Tue Minh; Vu, Gia Nam; Nguyen, Thi Ha; Pham, Vu Tuan Dat
- arXiv ID：2612.44590
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.44590>
- DOI：<https://doi.org/10.48550/arXiv.2612.44590>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 1 — Agent Evaluation / RSI

## 一句话结论

用失败轨迹定位应修改结构还是指令，同时保留质量–成本的不同解。

## 真正新增的内容与核心方法（原文）

AFORTS 输入失败开发用例、block 执行轨迹和历史搜索，反思决定结构级或指令级改动；Pareto 树搜索按重新采样偏好探索，最终用置信感知 archive 筛选。

## 实验结果（原文报告）

6 个数学、代码、阅读 benchmark 中 5 个最好，均分 85.19；MBPP 82.70% pass@1，比最强自动基线高 2.35pp、推理 token 少 15.6%、成本少 55.7%。

## 证据质量与局限（分析）

任务主要为静态问答/代码；不是实际跨工具长期业务验证，部署成本取决于价格。

## 最接近的相关工作或比较基线

自动 workflow 优化 AFlow、Pareto 搜索。

## 可复用设计 / 可验证下一步（分析建议）

将失败用例与 block 级 trace 一起喂给修复器，所有候选须同时过独立质量和成本门槛。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
