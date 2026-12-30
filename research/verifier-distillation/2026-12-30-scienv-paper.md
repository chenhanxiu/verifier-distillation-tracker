# SciEnv-Paper: Scaling Verifiable Scientific Environments from 10K+ Top-Tier Papers with Paired Code and Data

- 作者：Shao, Yuting; Yang, Yutao; Zhou, Jie; Guo, Han; Wang, Xinzhi; Cai, Yuxuan; Chu, Pei; Fan, Tengyuan; Wang, Xiaoyang; Peng, Yangzhe; Peng, Jiahui; Ge, Zhilong; Ren, Zhifei; Liu, Yuhong; Yu, Jia; Wang, Guangyu; Li, Wei; Xu, Chao; Du, Lin; Zhan, Bihao; Mao, Bo; Ji, Wenkai; Pan, Qianjun; He, Jiakai; Li, Xin; Chen, Qin; Zhang, Bo; Jin, Zhenong; Qiu, Jiantao; He, Conghui; He, Liang
- arXiv ID：2612.43247
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.43247>
- DOI：<https://doi.org/10.48550/arXiv.2612.43247>
- 代码 / 数据 / 项目：<https://doi.org/10.5281/zenodo.22110254>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

把原始科学论文、代码和数据变成隔离可执行任务及独立验证环境。

## 真正新增的内容与核心方法（原文）

基于 56 discipline 基础镜像、四角色权限隔离闭环及 25 审计规则，离线双容器把论文编译成盲测；扣住方法、作者代码与派生表，连续 [0,1] bottleneck reward 由独立 verifier 算。

## 实验结果（原文报告）

3391 双容器、8 大学科、55 小学科；99.5% 不需额外包复用镜像，3390 构建 trace 83.9% 闭环修订。统一 harness 评测中位 61 tool calls、72.6min 活跃执行。

## 证据质量与局限（分析）

成功构建不等于全部真值正确或代表真实科研；作者论文和数据可能污染，必须复核抽样及许可。

## 最接近的相关工作或比较基线

ScienceAgentBench、SWE-bench、可执行科研环境。

## 可复用设计 / 可验证下一步（分析建议）

任务构造器、环境恢复器、grader 分权限运行；隔离答案代码并验证真实数据与业务约束。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
