# When Teachers Follow Student Errors: Restoring Action-Level Self-Distillation

- 收录方向：长期主线
- 作者：Lei Ye、Hao Chen、Yichen Zhang、Yonggang Qi
- 首次可核实公开：2026-12-07（arXiv 首次公告，北京时间）
- 版本：arXiv v1；版本提交日期：2026-12-04 UTC
- 原始论文 / Canonical URL：[arXiv:2612.07712](https://arxiv.org/abs/2612.07712)
- DOI：10.48550/arXiv.2612.07712
- 代码：[项目页](https://leiye302.github.io/ReActOPSD-Project-Page/)；未核实独立代码仓库。

## 一句话结论

在 Agent 自蒸馏中，拥有事后信息的 teacher 仍会被错误推理前缀带偏；先教模型显式重审，再在重审点引入事后监督，改善了动作学习。

## 真正新增的内容（原文）

贡献是把“teacher 跟随 student 的错误”落到同环境、同动作位置的配对前缀对照；相比解释推理，事后 teacher 对动作输出的纠偏更弱。

## 核心方法（原文）

ReActOPSD 先用 SFT 建立重审标记及参考动作行为；随后在 student 实际 rollout 上，只在出现重审标记的位置把局部事后信息交给自蒸馏 teacher。student 推理时不享有该特权。

## 关键实验结果（原文）

原文 ALFWorld：Qwen2.5-1.5B 达 90.71%，比 GRPO+OPSD 高 20.71 个百分点；3B 为 84.29%，高 12.14 个百分点。作者还报告 WebShop 71.43% 和 SearchQA 35.89% 平均 EM；是分别适配的设置，不是一个跨域通用 checkpoint。

## 证据质量与局限

Agent 环境提供了可检验的任务指标，配对前缀也比纯观察相关更强；但没有证明重审文本本身可靠、动作概率可校准，或长期独立评测下仍无共适应。

## 最接近的相关工作

[AHEAD](https://arxiv.org/abs/2608.24114) 和 [Trajectory-refined distillation](https://arxiv.org/abs/2606.08432) 处理特权信息或轨迹监督；这里的独特点是动作层的错误前缀锚定和局部重新决策。

## 如何复用或推进 LLM-as-a-Verifier（分析建议）

对同一环境快照构造原始错误推理、去掉错误断言及原始正确推理三种前缀，比较 teacher/student 的动作分布和 verifier 判断。重审标记只决定调用时机，不能充当真值。

## 对 Agent verifier × OPD 实验路线的具体影响（分析建议）

在同预算下比较直接 on-policy 打分与重审后打分。在重审前后均采 A/B 分支，保留真实等效的 T 和证据不足的拒判；门控仅用执行或规则结算。记录 student 生成 critique 的准确性及是否实际改变动作；高熵位点至少保留未重审对照分支。封存未见任务、环境变体和 verifier 快照，最终以任务完成与错误恢复率验证增益。
