# MLLM-as-an-Annotator: Online Video Annotation for On-Policy Self Distillation

- **作者**：Jiwook Kim；Jinwoo Lee；Byunghyun Jeon；Hyunjung Shim
- **首次公开日期**：2026-11-30
- **版本日期**：2026-11-30（v1）
- **原始论文**：https://arxiv.org/abs/2611.40814
- **项目页**：https://tom919654.github.io/MLLM_as_an_Annotator
- **代码链接**：https://github.com/kaist-cvml/MLLM_as_an_Annotator

## 一句话结论

**论文原文结论**：在线 MLLM annotator 每步生成问题、伪答案和 privileged information，使 Qwen3-VL-4B 在 10 个视频基准上平均提升 3.7 点，并超过依赖人工标注的 OPSD。

## 真正新增的内容

既有 OPSD 需要预先固定的人类标注为 teacher 提供 privileged information，导致成本高且 student 仍反复训练已掌握问题。本文把标注器也纳入在线闭环：它根据当前 student 反馈持续改写训练问题和特权信息。

## 核心方法

MLLM annotator 在每个训练步骤从原始视频生成 questions、pseudo-answers 与 privileged information，替代人工注释；student 在这些在线样本上接受 token-level OPSD。student 与 annotator 构成闭环，annotator 再利用当前 student 的反馈更新数据生成策略。

## 关键实验结果

- 无人工视频标注时，Qwen3-VL-4B 在 **10 个视频基准平均提升 3.7 点**。
- **论文原文**：在全部 10 个基准上取得所比较方法中的最佳结果。
- 在线标注版本超过使用人工标注 privileged information 的 OPSD。

## 证据质量与局限

跨 10 个基准的结果支持在线数据生成有效；公开代码便于复核。关键局限是 annotator 与 student 共训练，容易形成 evaluator/data-generator 共适应；摘要未说明伪答案错误率、独立人工审计规模及是否保留困难问题。视频域结果不能直接外推到工具 Agent。

## 最接近的相关工作

OPSD、privileged-information self-distillation、online data generation、self-training/curriculum learning、student-generated critique states。

## 如何复用或推进 LLM-as-a-Verifier

将 annotator 改造成 Agent 轨迹课程生成器：依据当前 student 的失败簇生成高价值任务、反事实分支和 critique states；伪标签必须通过工具执行、程序断言或环境回放门控，并保留来源和置信度。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—score-level OPD**：teacher 监督可随 student 薄弱状态在线更新，但分数方向必须由环境真值锁定。
- **分析推断—student-generated critique states**：critique/问题生成器应按当前失败自适应，而不是使用静态题库；仅接纳能改善可验证状态的生成内容。
- **分析推断—高熵探索**：课程生成不能只覆盖当前高频错误，要为罕见分支设置探索和回放配额。
- **分析推断—sealed eval**：独立冻结一套从未反馈给 annotator 的视频/Agent 任务，并监控伪标签精度，防止闭环“自问自答”。
