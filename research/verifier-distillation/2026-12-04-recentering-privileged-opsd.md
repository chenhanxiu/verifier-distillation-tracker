# Shifted in Training, Recovered at Inference: Recentering Thinking Models in Privileged On-Policy Self-Distillation

- 收录方向：长期主线
- 作者：Ruijie Wang、Bowen Fan、Tarcisio Mendes de Farias、Ana-Claudia Sima、Michael Krauthammer
- 首次可核实公开：2026-12-04（arXiv 首次公告）
- 版本：arXiv v1；版本提交日期：2026-12-03 UTC
- 原始论文 / Canonical URL：[arXiv:2612.04920](https://arxiv.org/abs/2612.04920)
- DOI 检索标识：10.48550/arXiv.2612.04920
- 代码或数据：未核实到作者代码链接。

## 一句话结论
对有长思考链的模型，带参考解的 OPSD 可能压低长预算表现并抑制自我核验；论文发现减去训练后共有的残差流偏移能挽回部分行为和性能。

## 真正新增的内容
原文将问题从 teacher token 信号转到 student 内部表征：共同前缀下，每层的偏移在不同问题间相近、在相同训练设定的不同运行间可复见，而且随深度增大。改善不要求再训练。不是把参考答案加到推理提示，也不是修改 teacher 的蒸馏损失。

## 核心方法
让 base 和 OPSD student teacher-forcing 读取共享的保留题目及预写答案；固定 token 窗口，计算每层平均残差差向量。推理时在选定层减去该向量；Qwen3 用一遍估计，OLMo 3 需逐层估计。用随机方向、编辑幅度和层范围做对照。

## 关键实验结果
原文在 120 道 AIME/HMMT 题、Qwen3 三个规模及 OLMo 3 上评估。在 38,912 token 全预算下，6 个训练设置有 5 个 OPSD 模型低于 base 0.8–4.7 个百分点；重定中心令这 5 个模型回升 1.2–7.0 点。8,192 token 短预算保留原 OPSD 增益的 58%–95%。Qwen3 的虚构参考来源现象减少 56%–75%，受抑制的重新审视行为恢复 35%–63%（作者度量，不等于执行校验成功率）。[全文 §4](https://arxiv.org/html/2612.04920v1)

## 证据质量与局限
同一 checkpoint 干预前后的比较及随机方向对照支持机制线索；样本集中于竞赛数学、两个模型家族，行为指标含 Judge 或词汇代理。OLMo 3 的一次估计曾生成异常文本，表明层和偏移估计不可无条件迁移。没有验证长时程工具 Agent 或 score-level verifier。

## 最接近的相关工作
[Self-Distilled Reasoner](https://arxiv.org/abs/2601.18734) 代表有特权信息的 OPSD；[Purified OPSD](https://arxiv.org/abs/2607.02234) 在训练时筛净 token 监督；[Understanding Reasoning via Steering Vectors](https://arxiv.org/abs/2506.18167) 研究推理的表征干预。本论文考察蒸馏所诱发的 student 偏移，并在推理时校正。

## LLM-as-a-Verifier 复用建议（分析）
在开放权重 verifier 上，用匹配的证据前缀对比 base 和蒸馏后模型；把重定中心作为诊断对照。按短/长预算分别测可执行复核成功率、虚构证据率，而不只看模型写了多少“检查”字样。

## 对 Agent verifier × OPD 的实验影响（分析）
- **score-level OPD**：冻结同一批 on-policy 状态，对比 base、普通蒸馏、带校正蒸馏；只有隐藏真值表现提高才考虑部署校正。
- **A/B/T 与序数**：同时看排序、平局与分数校准。证据不足应显式弃权，不能将校正后分数变化解释成正确率提升。
- **环境真值门控**：把真实工具重跑与模型自称复核分开；教师看过的参考解不得作为部署证据。
- **student-generated critique**：分别审计 critique 是否引用不可见参考，以及能否指向可重放证据。
- **高熵分叉**：记录重新审视率、分支覆盖及最终成功率；拒绝仅通过提前承诺换取的短预算提升。
- **sealed eval**：用于估计偏移的题与部署测试隔离，冻结层、强度、阈值，再在未见环境验收。
