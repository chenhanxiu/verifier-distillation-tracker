# Claim vs. State: Evidence-Conditioned Recovery and Shared-Error Consensus in Multi-Agent Systems under Partial Observation

- 作者：Zhiheng Zhang
- arXiv ID：2612.45840
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.45840>
- DOI：<https://doi.org/10.48550/arXiv.2612.45840>
- 代码 / 数据 / 项目：<https://github.com/zhiheng-zhang-Mera/CRI-arxiv-pub>
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

回执丢失时应把真实状态与声称完成分开，不能用一律拒绝换取表面零误报。

## 真正新增的内容与核心方法（原文）

200 合成工作流，四故障类×三严重度×五 policy 共12000 runs；直接状态回执、不可重放、stale observation replay 等对照，另审计三 judge。

## 实验结果（原文报告）

直接状态 policy 2333/2400 真完成且零误报（由使用 scoring oracle 构造）；never-replay 168 假完成；三 Judge 一位零误放却拒掉全部146 合法完成。

## 证据质量与局限（分析）

合成 judge 输入缺少必要 effect log；oracle-aware policy 零误报属于构造结果，不是可部署证明。

## 最接近的相关工作或比较基线

有状态工具回执、完成声称 verifier。

## 可复用设计 / 可验证下一步（分析建议）

对疑似误拒先补齐可独立获取的 effect log，采用 true completion/false claim/unknown/duplicate 四分类对照，避免零误报门槛全面错杀。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
