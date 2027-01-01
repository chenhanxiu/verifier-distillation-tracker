# Before Declaring a Winner in LLM Evaluation: The Power Limits of Two Aggregate Scores

- 作者：Zhang, Hongwei；Wu, Xixin；Meng, Helen
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50984 （arXiv:2612.50984v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

两个聚合分数不足以解释哪个模型真实更好；逐题配对的分歧数能提高统计功效。

## 新增内容与核心方法（原文）

对固定模型对从 benchmark 无放回均匀抽题，推导只看两总分的有限样本功效上界，比较 paired McNemar 和 monotone test；每方向错判风险2.5%。

## 可核实结果（原文报告）

三份公开档案的 exact McNemar 平均功效高于双总分上界；74个非平局 SWE-bench Verified模型对，160题配对 Mono 的平均功效至少需287题的仅总分方案。

## 证据质量与局限

二元结果及预指定模型对假设；多次比较、相关任务、评分随机性需额外校正。

## 最接近的公开相关工作

paired evaluation、McNemar、exact tests。

## 可复用设计或下一步实验（分析建议，非论文结论）

保存每题两组共同成功/失败和单侧翻转数，从配对数据估计方向、CI和效应量，不只报告单独通过率。
