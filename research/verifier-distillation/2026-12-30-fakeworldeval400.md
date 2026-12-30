# FakeWorldEval400: A Contract-Grounded Benchmark for Evaluating Multi-User Coordination in Language Agents

- 作者：Feng, Haoen; Yin, Siyuan; Chen, Renzhang
- arXiv ID：2612.43175
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.43175>
- DOI：<https://doi.org/10.48550/arXiv.2612.43175>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 3 — Personal / Mobile / 长程 Agent Benchmark

## 一句话结论

用显式协调合同将多用户目标、权限、证据及时间约束纳入可验收的任务。

## 真正新增的内容与核心方法（原文）

400 个人工任务、22 工作流族，五轴 target/scope/authority/source/time；统一 action 接口，确定性合同检查与 criterion 语义判断结合，冻结 trace 定位失败。

## 实验结果（原文报告）

四基线 1600 条当前轮 observation 轨迹的 hybrid strict pass 38.00–54.75%；207 个需核验任务中 81.7–89.9% 的规则失败发生于核验项通过时，指向其他硬义务。

## 证据质量与局限（分析）

人工构建、当前轮观测、混合评判会影响外推；本文不验证多月真实工作。

## 最接近的相关工作或比较基线

多用户协作与 contract-grounded benchmark。

## 可复用设计 / 可验证下一步（分析建议）

定义合同 ID、当前授权版本和历史来源，逐条验收并保留硬门未达的因果标签。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
