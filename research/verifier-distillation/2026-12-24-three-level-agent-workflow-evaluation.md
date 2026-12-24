# Where Does the Error Live? A Three-Level Framework for Evaluating Multi-Agent Workflows in Production

- 收录方向：短线
- 作者：Elmokashfi, Ahmed；Costanzo, Stefano
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-22（UTC）
- 原文：https://arxiv.org/abs/2612.38007
- DOI：https://doi.org/10.48550/arXiv.2612.38007

## 一句话结论

把轨迹抽取的随机性与最终评分的随机性分别测量。

## 核心方法与新增内容

三级分别用结案记录做端到端对照、独立重建因果链做局部归因、用规则验证中间轨迹。

## 原文实证

论文 §5–7 报告粗粒度判定 κ=0.631、细分错误原因 κ=0.431；LLM 抽取阶段 F1 跨抽样波动约 ±0.10，确定性分类路径约 ±0.005。

## 证据质量与局限

单一基础设施诊断工作流，细粒度归因只有中等一致性。

## 可验证的下一步

固定轨迹反复抽取和打分，再固定抽取结果只重复打分，用配对结果定位波动层。
