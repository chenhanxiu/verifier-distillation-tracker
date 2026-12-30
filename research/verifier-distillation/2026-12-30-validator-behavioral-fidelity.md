# Validator Acceptance Alone Does Not Establish Behavioral Fidelity: Auditing Synthetic Benchmarks for LLM Agents

- 作者：Razavi, Hamed
- arXiv ID：2612.44534
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.44534>
- DOI：<https://doi.org/10.48550/arXiv.2612.44534>
- 代码 / 数据 / 项目：<https://github.com/Hamed-Razavi/benchmark-fidelity-audit>；<https://doi.org/10.5281/zenodo.25707334>
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

合成评测样本的 validator 接受率不能证明测得的 agent 行为接近真实任务。

## 真正新增的内容与核心方法（原文）

7776 attempts 中形成 6641 对，2 generator×3 prompt，3 validator；匹配 accepted/rejected 对与 480-pair 参考比较 unsafe action rate RMSD，预注册 ±5pp 等价，另外考察 agent 与权重。

## 实验结果（原文报告）

三 validator 匹配差 +0.8[-1.2,2.7]、-2.0[-4.3,0.4]、+0.3[-1.3,1.9]pp；提示明确规则接受率 +12.6–26.6pp 但 distance 仅变 1.1pp；前参考与新参考距离 25.6pp。

## 证据质量与局限（分析）

等价的是距参考的距离，不是行为本身；匹配只覆盖 46–68% 被拒对，选择权重影响结果。

## 最接近的相关工作或比较基线

合成 tool-use benchmark 过滤与 equivalence testing。

## 可复用设计 / 可验证下一步（分析建议）

对合成题独立抽样通过/拒绝样本，检查任务难度与真实行为分布而不是仅看 validator 通过率。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
