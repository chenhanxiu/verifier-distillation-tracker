# Local-First RSI: Deterministic-Verifier Self-Improvement Loops for LLM Agents on Apple Silicon

- **作者**：Xihai Wang；Weibu Kong
- **首次公开日期**：2026-11-30
- **版本日期**：2026-11-30（v1）
- **原始论文**：https://arxiv.org/abs/2611.40944
- **代码链接**：论文称已发布纯标准库实现，但元数据未给出独立仓库链接

## 一句话结论

**论文原文结论**：冻结的确定性 verifier 通过配对置换检验可稳定拒绝 grader-hack；本地 32B LLM Judge 接纳了 8/11 个诱饵且从未选中真实改进。

## 真正新增的内容

论文将本地 proposer、executor 和 keep/rollback gate 分离：候选可以持续改进 compaction prompt，但 gate 是输出与固定 fixture 的纯函数，不与被优化对象共享损失面；同时把失败证据、配对统计检验和跨轮记忆分别消融。

## 核心方法

8B 本地 proposer 修改 prompt，4B 模型执行；冻结确定性 verifier 对同一 fixture 的基线与候选输出配对评分，再用 sign-flip permutation test 决定保留或回滚。跨轮唯一状态是 verdict-gated、SIM 结构的 evolution memory。

## 关键实验结果

- 9 次循环（3 种子×3 信息组）中，gate 接纳至少 2 个候选的运行相对基线提升 **2.5–3.1 倍**，得分由 **0.650 提升至 1.6–2.0**，oracle 上限为 2.0。
- 每次保留改进约耗时 **21 分钟**；gate 本身不消耗模型 token。
- 非配对 pooled gate 在异质任务上过于保守，容易停滞；配对检验修复该问题。
- 3 次 gate 实验共植入 11 个 grader-hack 诱饵：本地 32B Judge 接纳 **8/11** 且从未选择真实改进；确定性 gate 接纳 **0/11**，每次都保留真实候选。
- 仅 evolution-memory 摘要未显示超出逐字失败证据的增益，组间均值落在约 0.3–0.4 的重评分噪声内。

## 证据质量与局限

配对设计、植入攻击和明确负结果使因果解释较强；但任务只是 prompt compaction、规模仅 9 次循环，硬 verifier 依赖可执行 fixture，不能覆盖开放式质量。Apple Silicon 运行成本结论也不等同于云端扩展性。

## 最接近的相关工作

recursive self-improvement、test-driven agent improvement、proof-carrying cognition、deterministic release gate、paired randomization/sign-flip tests、LLM Judge reward hacking。

## 如何复用或推进 LLM-as-a-Verifier

采用双层 gate：确定性环境 verifier 决定是否提交更新，LLM verifier 只负责失败归因和候选排序。所有候选在相同 fixture 上做配对比较，并把诱饵/攻击样本长期保留为 soundness 回归集。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—程序真值门控**：硬 verifier 必须拥有最终否决权；软 teacher 分数不能覆盖环境失败。
- **分析推断—score-level OPD**：在同一状态/fixture 上比较 student 更新前后分数，用配对差而非非配对均值决定是否继续蒸馏。
- **分析推断—student-generated critique states**：优先保存逐字失败证据；摘要化 memory 只有在独立消融证实增益后才写回。
- **分析推断—sealed eval**：gate、fixture 和攻击集冻结；被优化的 proposer/executor 不得读取 verifier 实现或评分细节。
