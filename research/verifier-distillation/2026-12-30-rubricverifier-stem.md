# RubricVerifier-STEM: Auditable Criterion-Level Rewards for STEM Reasoning

- 作者：Zhao, Yufeng; Zheng, Shenghe; Luo, Yun; Zhao, Jiatong; Cheng, Qianjia; Yu, Fangchen; Huang, Mingtao; Cui, Ganqu; Ding, Ning; Shen, Yuan; Chen, Kai; Cheng, Yu
- arXiv ID：2612.43851
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.43851>
- DOI：<https://doi.org/10.48550/arXiv.2612.43851>
- 代码 / 数据 / 项目：<https://github.com/epsilondylan/rubricverifier-stem>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 2 — 生成式、过程与分布式 Verifier

## 一句话结论

将 rubric 评分建模为可审计 criterion vector，并同时校验判分、表达不变性及输出接口。

## 真正新增的内容与核心方法（原文）

500 例、5 STEM 领域、4149 criterion labels 的 Rubric-Hard-STEM；4B verifier 经多源 SFT、agreement-first RSFT 与 interface-aware RL，逐条证据/判决形成奖励向量。

## 实验结果（原文报告）

criterion accuracy 84.79%、例宏平均 83.94%，completion token 为 GPT-OSS-120B 的 27%；给 Qwen3-4B-Thinking 做 reward 后 17 STEM benchmark 均分 38.26→47.52%，距 120B reward 组 0.42pp。

## 证据质量与局限（分析）

STEM 长文本而非工具交互；criterion 打分准确并不直接意味着证据定位正确或长轨迹校准。

## 最接近的相关工作或比较基线

RubricRM、RubricEval、GPT-OSS judge。

## 可复用设计 / 可验证下一步（分析建议）

复用 criterion-level audit 集和 paraphrase invariance；在 Agent verifier 蒸馏时分别度量奖励向量、schema 合规与真实终态一致性。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
