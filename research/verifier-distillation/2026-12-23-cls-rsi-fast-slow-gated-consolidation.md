# CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents

- 作者：Ziyang Zhou, Fangzhou Xie, Ziqi Liu, Moayad Aloqaily, Kun Wang, Yang Liu
- 首次公开日期（arXiv 公告日）：2026-12-22；此前一次检查时该批公告页尚未可读，本次补核。未另行证实此前独立公开版本。
- arXiv 投稿/版本日期：21 Dec 2026 (v1), last revised 22 Dec 2026 (this version, v2)；本次核对 v2。
- 原文：[arXiv:2612.35114](https://arxiv.org/abs/2612.35114) · [全文](https://arxiv.org/html/2612.35114v2) · [DOI](https://doi.org/10.48550/arXiv.2612.35114)
- 代码/数据：原文可读部分未核实公开实现或数据链接。
- 收录方向：主线 1 — Agent Evaluation 的 RSI（评测驱动闭环）

## 一句话结论

用快速局部修复和慢速全局巩固两层门，使事例成功不自动变成全局策略。

## 真正新增的内容与核心方法（原文）

CLS-RSI 的 wake 阶段以近期失败与已成功任务的匹配 probes 判断局部技能、代码的净修复数，限定适用范围；sleep 阶段回放近期经历，删除无法重复的技能、缩窄导致回归的技能，只将保留集损失不超过重复评测噪声的技能升级进全局核心。用 efficacy、locality（negative flip）、generality 分开度量。

## 关键实验结果与验证口径（原文）

九个 QA、编码、深搜基准：平均77.11，对最强比较68.35，六项最优；Terminal-Bench 2.0 83.33% 对76.67%，DeepSearchQA 领先16分。冻结源 harness、不再演化的 transfer 评价中，只有该方法所有转移项都超过初始 harness（表1，摘要）。

## 证据质量与局限

基线部分使用既有发表结果并非全部同批重跑；保留集参与巩固门，因此还需最终未见的盲测集。方法为冻结模型的 harness RSI，不能推断模型权重长期收益。

## 最接近的相关工作

GEPA、ACE、ADAS、MetaHarness；生物启发 CLS 和记忆局部性与模型编辑的 efficacy/locality/generality。

## 可复用设计 / 验证下一步（分析建议）

维护已成功保护集，比较修复数、破坏数和重复噪声；候选先局部生效，再通过新场景保留集和冻结终评后升级全局。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
