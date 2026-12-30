# MemDist: Memory-Guided Self-Distillation for Recursive Agentic Post-Training

- 作者：Zhang, Shengtao; Wang, Jiaqian; Zhou, Ruiwen; Zhang, Haokai; Chen, Zimeng; Liao, Junwei; Xiong, Wenjun; Shi, Haoting; Meng, Albert; Wang, Bingning; Zhang, Weinan; Wang, Jun; Wen, Ying; Wen, Muning
- arXiv ID：2612.44208
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.44208>
- DOI：<https://doi.org/10.48550/arXiv.2612.44208>
- 代码 / 数据 / 项目：<https://ssttzhang.github.io/MemDist/>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 1 — Agent Evaluation / RSI

## 一句话结论

仅蒸馏记忆辅助 teacher 确实优于 parent 的轨迹，且通过验证才替换 parent。

## 真正新增的内容与核心方法（原文）

Discovery 冻结 parent 积累记忆并生成检索辅助轨迹；Selection 以 parent/teacher 同题优势选轨迹；Distillation 去掉检索记忆，离线 SFT student，验证通过才更新模型。

## 实验结果（原文报告）

三 Qwen3.5 backbone（9B/27B/35B-A3B）在 ALFWorld、WebShop、ScienceWorld、AutomationBench 平均测试成功率较最强基线高 7.9–9.9pp。

## 证据质量与局限（分析）

优势筛选依赖匹配任务评测及结果真值；去记忆蒸馏能否泛化到未见长轨迹需另测。本文蒸馏的是执行 policy，不是 verifier OPD。

## 最接近的相关工作或比较基线

记忆辅助训练、自蒸馏与拒绝采样。

## 可复用设计 / 可验证下一步（分析建议）

设计独立验证集比较优势筛选、全部成功筛选、随机筛选；保留未见任务与回归门控。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
