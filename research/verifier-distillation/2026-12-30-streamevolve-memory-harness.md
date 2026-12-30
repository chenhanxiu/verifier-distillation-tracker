# StreamEvolve: Harness Evolution for Memory-Augmented Streaming Video Agent

- 作者：Gong, Sitong; Yan, Tianyu; Tu, Fangyuan; Yu, Xinzhuo; Ruan, Xiang; Lu, Huchuan; Zheng, Bo; Zhang, Kaipeng; Zhuge, Yunzhi; Huang, Yifei
- arXiv ID：2612.46088
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.46088>
- DOI：<https://doi.org/10.48550/arXiv.2612.46088>
- 代码 / 数据 / 项目：<https://github.com/SitongGong/StreamEvolve>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 1 — Agent Evaluation / RSI

## 一句话结论

把历史证据是否存在与工具能否找到它拆开，进化记忆读取 harness。

## 真正新增的内容与核心方法（原文）

固定模型和已写记忆，通过失败分析、合成候选工具代码/接口描述/使用 skill、开发集验证、完整 bundle 晋级，五轮每轮四个候选。582 题、196 视频开发集与三测试集视频隔离，含 48 条不可回答样本。

## 实验结果（原文报告）

冻结 harness 在 StreamArena 获 53.2% RTP、41.7% HR，超过人工 reference；OVO-Bench、StreamingBench 报告泛化收益。

## 证据质量与局限（分析）

只观察存储有覆盖的题目来学习访问，不能将提升归因为写记忆本身；视觉流式 QA 与其他持久 agent 不同。

## 最接近的相关工作或比较基线

StreamArena、OVO-Bench、人工记忆访问 harness。

## 可复用设计 / 可验证下一步（分析建议）

在失败 trace 中分开 missing evidence / inaccessible / misused，按独立测试集选整包工具+说明+技能。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
