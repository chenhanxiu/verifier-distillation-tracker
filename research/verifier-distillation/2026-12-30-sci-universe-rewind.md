# Sci-Universe: Scaling Verifiable Scientific Environments via Trajectory Rewinding

- 作者：Cai, Yuxuan; Zhou, Jie; Yang, Yutao; Ge, Zhilong; Wang, Xinzhi; Shao, Yuting; Chu, Pei; Fan, Tengyuan; Guo, Han; Wang, Xiaoyang; Peng, Yangzhe; Peng, Jiahui; Ren, Zhifei; Liu, Yuhong; Yu, Jia; Xu, Chao; Wang, Guangyu; Du, Lin; Zhan, Bihao; Mao, Bo; Ji, Wenkai; Pan, Qianjun; Yu, Tianqi; He, Jiakai; Li, Xin; Chen, Qin; Li, Wei; Qiu, Jiantao; Jin, Zhenong; He, Conghui; He, Liang
- arXiv ID：2612.43389
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.43389>
- DOI：<https://doi.org/10.48550/arXiv.2612.43389>
- 代码 / 数据 / 项目：<https://doi.org/10.5281/zenodo.22110253>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

从真实科研轨迹反向恢复任务前环境、分离用户意图和答案，有利于评估真实专业工作。

## 真正新增的内容与核心方法（原文）

8 学科 56 子域筛选，precision-first 难度评级；双轨 rewind 恢复任务与原环境、no-leak latch；reference-decoupled 编译确定性断言，要求覆盖 requirement/difficulty point 均≥60%，不因参考 solver 失败删掉困难断言。

## 实验结果（原文报告）

原始硬科学轨迹中信息科学占 94.54%；难度分级审计 60 条 holdout 59/60（0 FP）；论文报告具体重放环境和门控数据。

## 证据质量与局限（分析）

原始日志样本选择偏差大、部分未观测环境需恢复；60% 最低覆盖并不保证完整验收，不能将参考 solver 当唯一真值。

## 最接近的相关工作或比较基线

SciEnv-Paper（论文编译路径）、Terminal-Bench Science。

## 可复用设计 / 可验证下一步（分析建议）

记录原始任务状态、约束证据与可测试断言映射，对参考失败的合法硬断言做人工复核而非自动删题。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
