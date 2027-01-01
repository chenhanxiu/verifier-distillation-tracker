# Where Semantic Cache Verifiers Break: Minimal Pairs, Uncertainty, and Calibration Drift

- 作者：Xin, Chengyou；Abouelseoud, Maryam Aly Mohamed Aly
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.49380 （arXiv:2612.49380v1）
- 公开代码/数据/项目页：https://github.com/imxinchengyou/CacheVerifier
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

只压低 false accept 会把语义等价的合法结果一起拒掉，必须成对测误拒。

## 新增内容与核心方法（原文）

对 semantic cache verifier 构造306最小对抗 query pairs及相同大小的正确改写，比较词级diff、NLI cross-encoder、相似度；测 score margin deferral、在线阈值及时间漂移。

## 可核实结果（原文报告）

forced verifier 错受84.0%，词diff可降至12.4%但在8个正确改写对照均损害结果；NLI-targeted AUC 0.82–0.86 vs similarity 0.68，10%误拒下仍错收41–51%对抗对。在线阈值full feedback可近5%每请求目标，但非 accepted-hit 风险保证。

## 证据质量与局限

语义缓存而非完整 Agent 轨迹，合成最小对存在分布差异；阈值结论随实际反馈可得性与成本变化。

## 最接近的公开相关工作

semantic cache、NLI verifier、calibration drift。

## 可复用设计或下一步实验（分析建议，非论文结论）

针对每条疑似过严 rubric 构造最小合法变体及最小错误变体，分报 false reject / false accept 并按时间拆分校准和复测。
