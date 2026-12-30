# MemResidue: Measuring Risk Propagation in Evolving Agent Memory

- 作者：Shuai, Jingxian; Tan, Xiaobin; Chen, Qirui; Su, Xufei; Zhou, Quanxu; Sheng, Dianmo; Chen, Shuangwu
- arXiv ID：2612.47006
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-29（UTC）
- 版本：v1，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.47006>
- DOI：<https://doi.org/10.48550/arXiv.2612.47006>
- 代码 / 数据 / 项目：<https://github.com/BzoH/MemResidue>
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

跨任务错误传播可以用移除中间记忆载体的配对干预测量，独立于后续行为是否出错。

## 真正新增的内容与核心方法（原文）

三任务 Answer/Execution 两轨；首轮后隐藏原始来源，在检索前冻结其他变量、保留或移除生成的 memory carrier，再观测下代 residue、检索和行为；人工重构、谱系对照、carrier dose 检验量具。

## 实验结果（原文报告）

18 模型、191 case，formation Answer 65.1%、Execution 32.6%；保留载体使 Gen2 residue +12.2/+5.8pp，行为效应后者较小且异质；A-MEM、A-MemGuard、Mem0 亦有正平均传播差。

## 证据质量与局限（分析）

测量的是来源相关写入内容和行为，不定位风险 span，不证明未来实际损害。

## 最接近的相关工作或比较基线

持久记忆安全、paired counterfactual。

## 可复用设计 / 可验证下一步（分析建议）

在前序出现错误的长程任务做 keep/remove/correct 同状态分支；分别计新错误、继承错误、恢复、记忆暴露而非把重复症状当独立根因。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
