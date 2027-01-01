# Newtonometry: Benchmarking AI Agents on Applied Science

- 作者：Garre, Suhaas；Mehta, Sushant；Chen, Edwin
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.49532 （arXiv:2612.49532v1）
- 公开代码/数据/项目页：https://surgehq.ai/benchmarks/newtonometry；https://huggingface.co/datasets/surgeai/Newtonometry
- 收录方向：主线4：职业 benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

专家真实工作材料中的矛盾与不可信证据，是专业 Agent 评测的重要维度。

## 新增内容与核心方法（原文）

41个应用科学任务由工程师/科学家写作并同行复审，目标为专家数日工作；提供数据、图纸、代码、邮件等文件夹，多含具误导性素材；Agentic Judge 按作者 rubric 验最终工作，至少95%标准才 pass。仅2题完整公开，39保留。

## 可核实结果（原文报告）

36模型配置中最佳40.7%通过，中位5.3%；10题无通过记录。公开题中领先模型常识别数据问题但仍继续用错数据。

## 证据质量与局限

多数题封闭以防污染，外部审计与可复现受限；严格95%阈值、LLM judge 与任务选样可能影响排名。

## 最接近的公开相关工作

专业科学 Agent benchmark、HLE 类专家难题；重点在真实工作材料、矛盾证据和交付物。

## 可复用设计或下一步实验（分析建议，非论文结论）

以专家真实工作交付为单位采样，增加故意矛盾和数据清洁对照；同时评分证据核验、结论和可用性，抽样独立专家审查。
