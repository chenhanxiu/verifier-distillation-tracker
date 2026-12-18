# Governing an AI-Built Evaluation: A Controlled Study of the audit-xls Agent Skill

- 收录方向：短线
- 作者：Gregory M. Ruddell (SnailSafe AI)
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 00:06:00 UTC（arXiv submission history）
- arXiv ID：2612.27668；DOI：10.48550/arXiv.2612.27668
- 原始论文：https://arxiv.org/abs/2612.27668（v1：https://arxiv.org/abs/2612.27668v1）
- 代码/数据：未核实公开代码链接。
- 证据：论文摘要；以下数值为作者报告，未经独立复现。

## 一句话结论
独立真值 oracle、变异测试及真实调用验证比评价 agent 是否装载技能的表面日志更重要。

## 核心方法
技术报告 SKV-01：13 阶段人工授权/审查，AI 实现评测系统；独立实现真值 oracle、deterministic scorer 变异测试，分上下文审查、模拟 runtime qualification 与真实调用；六个合成财务表格、相同 prompt、有无 audit-xls 技能配对。

## 原文实验结果
36 次运行/18 对；两种配置检测和定位均达上限，结构化诊断有技能 15/18 对无技能 18/18；有技能成本增 25.2%，时长增 14.0%；发现 client 参数使技能未被实际传入的缺陷。

## 证据质量与局限
样本小且天花板效应，client 交付差异；待独立复现和未知异常盲审。数字来自论文摘要，全文 PDF 本次访问失败，不推断更细节。

## 可验证的下一步（分析建议，不是原文结论）
建立独立数值复算 oracle，对一项正确结果注入金额/符号/舍入/列错配错误，确认 scorer 真能检出；按检测、定位、分类分别计数并核验每次输入证据完整。
