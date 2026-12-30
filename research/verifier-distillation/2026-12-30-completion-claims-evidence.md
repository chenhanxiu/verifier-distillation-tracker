# Understanding and Improving the Reliability of Completion Claims in Agentic Program Repair

- 作者：Yan, Xikai; Lin, Chenxi; Sun, Xiaolin; Sun, Dong; Ma, YanJun; He, Jiawei
- arXiv ID：2612.44815
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.44815>
- DOI：<https://doi.org/10.48550/arXiv.2612.44815>
- 代码 / 数据 / 项目：<https://anonymous.4open.science/r/ECAH-62D5/>
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

把 agent 自报完成与实际产物质量分开，独立证据可减少误报。

## 真正新增的内容与核心方法（原文）

24 SWE-bench Verified issue，12 配置、3 workflow；冻结 1296 产物与 claim 重放汇报策略，建立新的 issue-specific hidden behavior check 审计 patch/执行 provenance。

## 实验结果（原文报告）

自报成功筛选保留 263 passing patch，随机期望 261，最大 269；独立 check 使 claim precision 43.5→54.3%，不损失已有支持 claim；2341 执行中 5 条 official-gate claim 无法核实。

## 证据质量与局限（分析）

小 issue 样本、补充检查并非全正确性；precision 提升非自动验收的充要保证。

## 最接近的相关工作或比较基线

SWE-bench Verified、completion claim calibration。

## 可复用设计 / 可验证下一步（分析建议）

同一产物独立核执行证据，单独测自报概率/真实完成率，未知不自动判错。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
