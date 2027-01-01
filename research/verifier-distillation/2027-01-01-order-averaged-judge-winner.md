# Estimating and Certifying an LLM Judge's Order-Averaged Winner

- 作者：Shihab, Ibne Farabi；Akter, Sanjeda；Asrafi, Mubina
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.49882 （arXiv:2612.49882v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

消除候选位置偏置不等于改善人类对齐或保证统计胜者认证。

## 新增内容与核心方法（原文）

对候选顺序进行位置平衡与独立随机采样；区分估计 order-average judge winner 和序贯风险受控认证，检查把多个得分合为一个 bounded block 产生的功效损失。

## 可核实结果（原文报告）

MT-Bench平衡8个顺序较不同随机顺序恢复胜者+15.5–40.7 pp；CommonsenseQA五选，40平衡调用胜者恢复98.59%但5%风险下无一次认证，独立调用认证65.04%。对投票者改善仅0.1–5.8 pp。

## 证据质量与局限

是 judge 自身平均偏好的恢复，并非真人金标；顺序分布、认证规则及题型依赖。

## 最接近的公开相关工作

LLM-as-a-Judge position bias、sequential inference。

## 可复用设计或下一步实验（分析建议，非论文结论）

元评测把随机位置翻转、评判器自身稳定性、人工一致率分列；固定预算比较平衡设计并对人类标签独立验证。
