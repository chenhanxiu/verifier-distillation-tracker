# Bringing Expert Judgment into AI Grading: Meta-Rubrics for Evaluating and Hill-Climbing Spreadsheet Agents

- 作者：Martin, Erica；Hasanbeig, Hosein；Henley, Austin Z.
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-23（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.40017](https://arxiv.org/abs/2612.40017)
- 代码/数据：未核实独立公开地址。
- 收录方向：主线 4｜职业及专业工作 Agent benchmark

## 一句话结论

财务表格 Agent 的专家审计将隐含的交付物质量要求变成可复用 rubric 元标准，展示旧评分的优化漏洞。

## 新增内容与核心方法

五位财务专家审计三类情境、75 个判断，将证据可见性和交付物可用性等分歧提炼为九项程序型 meta-rubric 及整体质量要求，再检查和改写任务 rubric，并做 hill-climb 实验。

## 原文实验结果

明确证据可见性的条目有 24/25 获认可；不可读表格有 4/5 判通过但信任度中位数仅 1/5。修订 23 个 rubric 时发现 22 个遗漏质量检查；复现裁决 6/7 对 4/7。按原 rubric 优化时不可读输出从 8 增至 21。

## 证据质量与局限

专家数、情境、复核样本少，不能认为修订 rubric 已能完全替代专家；低质量输出可能仍随代理目标优化增加。

## 最接近的相关工作

EvalGen 与专业交付物 rubric 评测；特色是专家分歧驱动的元评分质量标准。

## 可验证的下一步（分析建议，非论文原文结论）

将证据定位、可读性、业务完成、数值正确性作为独立条款；对原/新 rubric 用锁定的专家盲审样本分型测漏判，并检查优化后是否出现新漏洞。
