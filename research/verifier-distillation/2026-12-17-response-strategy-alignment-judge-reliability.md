# Knowing How to Respond: Response-Strategy Alignment and LLM-as-a-Judge Reliability

- 收录方向：短线
- 作者　David van Kuijk、Albert Gatt、Pinar Yolum
- 首次公开　2026-12-17（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-16 UTC）
- 原始论文　[arXiv:2612.26537](https://arxiv.org/abs/2612.26537)
- 代码与数据　[论文列出的代码与数据](https://github.com/dvankuijk/knowing-how-to-respond)

## 核心方法

用多个 LLM Judge 标注 536 条 Chatbot Arena 对话，其中 112 条有人类复核。区分直接回答、给条件答案、追问等策略，并对照请求完整性。文章还将标签合并为继续回答与追问，检查粒度对一致性的影响。

## 原文结果与局限

人评认为 46.8% 的回复属于非直接回答，单个 Judge 只标出 5%–8%，主要差异是条件式回答。合并标签后，人机观测策略一致率由 62.3% 升至 96.6%。细类人评本身一致性较低，且人评子集先经 Judge 一致筛选，不能直接代表实际对话中的漏判率。

## 可验证的下一步

在保留完整上下文的同批会话上同时评估两级标签。先判这轮是否回答当前问题或需要追问，再核对条件式答复有无覆盖当前约束，按类型计漏答召回和误报。
