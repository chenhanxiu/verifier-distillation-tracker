# Replay-Consistent Is Not Correct: A Case Study and a Ground-Truth Test for Decision-Certificate Verifiers

- 作者：Akhauri, Shivam
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.48620 （arXiv:2612.48620v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

复放一致并不代表评判器验证了真正业务正确性。

## 新增内容与核心方法（原文）

为随机工具决策证书设计三项元测试：小实例 brute-force oracle、输出分布一致性、破坏记录必须拒绝；在合成树与五种已发布随机 ML 输出 verifier 上验证。

## 可核实实验结果（原文报告）

早期证书通过 replay，但在800个合成树决策中选中真赢家仅1.8%；审计其他五 verifier 未发现违背其所述声明的错误接受，但发现误报和声明边界问题。

## 证据质量与局限

证书和随机 ML 校验是特定域，真值 oracle 只适合小例；不把约束外现象误称为已证实错误。

## 最接近的公开相关方向

replay certification、exact oracle test、负向破坏测试。

## 可复用设计或下一步实验（分析建议，并非论文结论）

对评测基础设施建三层单测：小任务穷举真值、重复运行分布、注入/篡改错误；分别验证 trace replay 与业务 verdict。
