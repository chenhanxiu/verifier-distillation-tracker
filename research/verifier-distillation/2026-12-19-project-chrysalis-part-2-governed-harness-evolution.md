# Self evolving AI in practice: Six emerging enterprise patterns

- **收录方向**：长期主线 1 — Agent Evaluation / RSI（评测驱动的 Agent harness 递归迭代）
- **作者**：Anant Nawalgaria、Sri Gourisetti、Douglas Gebert、Ashish Chauhan、George Rooney、David Stone、Juan Bustos、Ivan Nardini（Google）。
- **首次公开日期 / 可见版本日期**：2026-12-18（Google Developers Blog 标注日期；技术报告网页，无独立版本号或修订日期，未核实到精确发布时刻）。12 月 18 日 19:07 UTC 已有[公开报道](https://tpsreport.news/news/google-self-evolving-ai-six-enterprise-patterns)；12 月 19 日检索发现。该报道时间不是原报告的发布时刻。
- **原文（canonical URL）**：[Google Developers Blog](https://developers.googleblog.com/en/self-evolving-ai-in-practice-six-emerging-enterprise-patterns/)；未见 arXiv ID 或 DOI。
- **代码**：[Project Chrysalis 参考架构](https://github.com/GoogleCloudPlatform/generative-ai/tree/main/agents/self-evolving-ai)（原文链接，属于系列参考实现；并非本文银行卡业务原型的完整实验复现包）。

## 一句话结论

固定模型权重、隔离优化器与运行 Agent，利用轨迹诊断提出受限 harness 修改，并用配对评测、独立新样本复验及封存集风险硬门控决定是否晋级；作者的原型表明，即使总体得分显著上涨，关键规则漏执行也足以否决更新。

## 真正新增的内容

这是 Project Chrysalis 的第二篇技术报告。相对于 10 月发布的 SRE 参考架构及 11 月 AlphaEvolve + Harbor 技能优化教程，新增了面向企业工作流的归纳、重复测量噪声实例，以及虚构银行争议处理 Agent 在封存集上的候选晋级失败案例。后者比单纯展示平均性能上升更有价值，同时不是生产业务成效证据。报告还描述营销规则更新、销售流程和个人知识图谱等模式，但这些描述并非都有可量化对照实验。以下聚焦 Agent 评测闭环。

## 核心方法（原文 §1、图 1）

1. **可修改边界**：固定基础模型；优化器仅能修改团队显式许可的指令、技能、工具实现/说明及设置。运行时与离线候选搜索分开，保护评测与约束不随候选改写。
2. **采集与归因**：标准化逐步轨迹（如 OpenTelemetry、ATIF），记录工具调用、顺序与规则检查；对重复失败聚类，用过程诊断驱动下一轮修改，而不能仅依赖末端通过率。保留被拒绝修改的原因，避免循环重复试错（参考 WikiSkill）。
3. **候选验证**：在隔离环境内运行，业务数据与工具模拟，用户由不同模型家族扮演，代码检查任务结束状态；将准确性与时延、超时、步数、成本及违规等目标分别记录。
4. **三级晋级**：候选与当前版本在同一组案例上配对比较；在新案例上重复确认增益；最后在对搜索封存的案例上检验效果，且必须满足事前定义的各项风险上限。无法确认增益或违反关键约束则不晋级。防过拟合依靠未见案例、不可修改的评分规则及严格的最终测试，而不是无限重跑同一开发集。

## 关键实验结果（作者报告）

- **测量噪声**：Terminal-Bench 2.0 的 89 个任务上，同一个未改变的 skill 经 20 次测量，通过率约在 47% 至 68% 之间。单次得分的波动大到不足以可靠决定哪个候选更优（§1）。
- **晋级否决实例**：2026 年 10 月，虚构银行的卡争议处理 Agent，在 100 个封存案例上有候选相对 64% 基线提高 23 个百分点，部分来自恢复原 harness 缺少的规则；但 30 个相关案例中有 1 个漏掉强制升级流程，超出预设容忍阈值，最终被拒绝（§1）。
- **先前实验、非本篇新增**：AlphaEvolve + Harbor 对手工 skill 的优化约提升 5% 的 Terminal-Bench 2.0 通过率（原文表述为约 5%，未在本篇另行定义百分点或相对增幅；该结果已在 11 月 5 日教程中报道）。
- **其他应用的旁证**：§2 的光学跟踪及货运优化以锁定保留集、约束检查及重复验证筛选候选；这属于系统优化而非直接的对话 Agent 评测结果，不应合并为 Agent 总体提升。

## 证据质量与局限

- 证据来源为团队自报的工程技术报告，不是独立同行评审或生产随机对照实验。虚构银行实验为模拟任务，并且文本只列举一个被拒绝候选；不能据此推断长期持续改进的成功率。
- 20 次重复给出范围，未给出完整逐样本观测、配对效应置信区间或预先确定充分统计功效的过程；该范围不能单独作为性能差异的显著性门槛。
- 业务任务构造分布、模拟用户可靠性、测试集具体生成方式、违规阈值选择、人工一致性和完整运行记录未完整公开；未验证真实业务泛化。公开参考架构不等同于实验代码与原始数据公开。
- 封存集若被反复用于调参也会泄漏，报告没有说明长期多轮搜索中如何控制封存集使用次数。各领域模式的量化证据强弱不同。

## 最接近的相关工作

- [Project Chrysalis Part 1: Architecting Governed, Self-Evolving AI Agents on Google Cloud](https://developers.googleblog.com/en/architecting-governed-self-evolving-ai-agents-on-gemini-agent-platform/)（2026-10-22）：SRE 场景的治理架构；本篇更明确将受保护评分、对照复验和阻断晋级用于企业 Agent harness。
- [Building an agent skill optimizer with AlphaEvolve, Harbor and Gemini 4 Argon](https://cloud.google.com/blog/topics/developers-practitioners/how-to-build-an-agent-skill-optimizer-with-alphaevolve-and-harbor)（2026-11-05）：已有 skill 变异、同批配对与未见任务验证，并预告小规模模拟银行试验；本篇补充封存集数量、总体分数及风险否决事例。
- [AutoHarness (arXiv:2603.03329)](https://arxiv.org/abs/2603.03329)：基于环境反馈搜索可执行 harness；[WikiSkill (arXiv:2608.27454)](https://arxiv.org/abs/2608.27454)：将执行经验、失败类型和拒绝理由沉淀为可持久复用的知识。

## 可复用设计与可验证下一步（分析建议，并非原文结论）

对任意有确定性约束及人工标注的 Agent 评测，先把变更单元、不可变评分器、独立用例库、晋级条件分别版本化。固定案例、模型及环境，以重复配对试验比较候选和当前版本；分别报告总体得分变化、错误类别的召回与误报、关键约束违规率及不确定性。开发集用于失败归因和修复，新抽取集用于确认，最终封存集只允许预设的有限次评测；关键约束不达标时，即使平均分提高也不晋级。可用人工复核或可执行真值检验分类错误，再根据配对置信区间与预先规定的风险上界决定是否发布。此方案需独立实验验证，不能从报告直接推断任何特定 Judge 的改进幅度。
