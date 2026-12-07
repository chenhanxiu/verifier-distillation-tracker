# Confidently Wrong: Auditing Plausibility Bias in GUI Grounding Verifiers

- 收录方向：长期主线
- 作者：Muhammad Rashid、Ilkin Masimov、Bin Kang
- 首次可核实公开：2026-12-07（arXiv 首次公告，北京时间）
- 版本：arXiv v1；版本提交日期：2026-12-04 UTC
- 原始论文 / Canonical URL：[arXiv:2612.07265](https://arxiv.org/abs/2612.07265)
- DOI：10.48550/arXiv.2612.07265
- 代码：[作者代码](https://github.com/Rashid0002/confidently-wrong)

## 一句话结论

GUI verifier 很容易批准看起来合理、实际点错的候选；在同一底模上针对靠近决策边界的负例训练，比继续只做正反常规判别更有用。

## 真正新增的内容（原文）

核心不是通用 GUI 提分，而是用真实 grounding 候选中的近似错误量化 plausibility bias，考察了 verifier 自身以及其用于闭环纠错的效用。

## 核心方法（原文）

对真实候选构造多个难度的正负对，在匹配控制下用难负样本训练同一 2B 模型；独立比较可区分性、置信度与纠错，检查文字与图标的差异。

## 关键实验结果（原文）

原文：ScreenSpot-Pro 上通用 verifier 接受 64.7% 的合理却错误候选；正确与第二候选的接受差在文字场景为 15.2 个百分点、图标仅 0.9。重训使 AUROC 在 GUI-AIMA .770→.801，五集合并 .870→.904；纠错在 ScreenSpot-Pro 提升 1.83 个百分点。

## 证据质量与局限

匹配底模提高了归因可信度；点击 ground truth、候选生成器和单步截图限制外推，未证明长轨迹任务成功或跨候选策略的校准。

## 最接近的相关工作

ScreenSpot-Pro、GUI-AIMA 及 GUI 区域复核；这里验证的是“相似候选之间的可辨性”，不是图像裁切后 verifier 的自洽性。

## 如何复用或推进 LLM-as-a-Verifier（分析建议）

按当前 Agent 的真实候选生成难负例，使用标注元素或可执行状态变化核验；图标、相邻同名元素和禁用控件分层测试。

## 对 Agent verifier × OPD 实验路线的具体影响（分析建议）

在 GUI 分叉保留真实并列 T 和不可判，学习 A/B/T 与序数风险；用已核验难负例训练 score-level verifier，再分别测仅打分、打分辅助修复和无 verifier 策略。对 student critique 检查指代元素是否正确，并为高熵保留第二选择。独立封存应用、候选生成器与测试标签，避免难负生成和评估同源。
