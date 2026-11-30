# Backtracking with Linear-in-Depth Search-Space Growth: Width-Limited Tree Search for Large Language Models

- **作者**：Jiacheng Xu；Fuxiang Zhang；Chaojie Wang；Bo An
- **首次公开日期**：2026-11-26
- **版本日期**：2026-11-26（v1）
- **原始论文**：https://arxiv.org/abs/2611.36539
- **代码链接**：论文元数据未提供公开代码链接
- **发表信息**：NeurIPS 2026 Spotlight

## 一句话结论

**论文原文结论**：WLTS 用逐层宽度上限保留回溯能力，使搜索树随深度线性增长，并在分类式与生成式 verifier 下提升准确率和推理预算效率。

## 真正新增的内容

既有 sequence search 线性但无法纠正早期错误，完整 tree search 可回溯却随深度爆炸；WLTS 用动态可扩展性判据在两者之间给出严格的逐层宽度控制，并把 verifier 监督保持到长推理的后段。

## 核心方法

每一深度层只允许有限数量节点继续扩展，动态判定节点的 expandability；可选 prefix deletion 提升分支多样性，可选 agreement-based early stopping 在答案可规范化时提前结束。作者同时测试 classifier verifier 与 generative verifier。

## 关键实验结果

**论文原文**：在数学、代码和逻辑推理基准上，WLTS 相对常用序列搜索与树搜索基线取得更高准确率和更好的推理预算效率。公开摘要未给出逐基准数值，因此此处不补造数字。

## 证据质量与局限

NeurIPS Spotlight 与跨任务、跨 verifier 类型实验提供一定外部可信度；但公开摘要未暴露种子、置信区间、失败分支覆盖率和 verifier 校准，且结果仍是推理时搜索，不是 verifier 蒸馏本身。对开放式 Agent 环境，agreement early stopping 还可能把相关错误误当共识。

## 最接近的相关工作

beam/sequence search、Monte Carlo Tree Search、TreePO/TreeOPSD、verifier-guided search、self-consistency 与 prefix pruning。

## 如何复用或推进 LLM-as-a-Verifier

将 WLTS 作为生成 on-policy verifier 训练状态的采样器：在每层保留有限但异质的分支，为同一状态构造 A/B/T、序数回报分布与 generative critique；再用环境真值结算分支，而非把在线 verifier 排名当作最终标签。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—高熵分叉**：宽度约束应结合最小熵/多样性配额，防止 verifier 过早挤掉少数但高价值的探索分支；prefix deletion 可作为对照。
- **分析推断—score-level OPD**：只在 student 实际访问的 WLTS 状态上蒸馏 teacher 分数，并记录深度条件化的校准误差。
- **分析推断—A/B/T**：同层候选天然形成 pairwise A/B；证据不足或分数接近的节点保留为 T，而不是强制排序。
- **分析推断—sealed eval**：agreement 只用于预算控制，最终评测仍由冻结环境 oracle/独立 verifier 完成，避免搜索器与评估器共适应。
