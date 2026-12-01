# RoboGrade: Measuring Robotic Execution Quality Beyond Binary Success

- **作者**：Zaruhi Navasardyan；Tatul Danielyan；Mark Hamazaspyan；Hrant Davtyan
- **首次公开日期**：2026-11-30
- **版本日期**：2026-11-30（v1）
- **原始论文**：https://arxiv.org/abs/2611.40931
- **代码与数据**：论文称公开 benchmark、标注和评分框架，但元数据未给出独立链接

## 一句话结论

**论文原文结论**：RoboGrade 将机器人轨迹从二元成功扩展为完成度、进展、伤害、重试和可恢复性等维度；0–5 分 REQS 与独立人类 pairwise 偏好达到 80% 一致。

## 真正新增的内容

论文统一来自 23 个来源的异质机器人执行结果，建立任务条件化的多维标注协议和标准化序数总分，专门评价“终局相同但过程质量不同”的轨迹，而非只做 success recognition。

## 核心方法

约 2,300 条 manipulation episodes，覆盖 15 种机器人形态和 729 个任务组。标注维度包括任务完成、阶段进展、有害事件及严重性、重试次数和可恢复性；再聚合为 0–5 的 Robotic Execution Quality Score（REQS），并用独立人类 pairwise 偏好验证。

## 关键实验结果

- REQS 与独立人类 pairwise 偏好的一致率为 **80%**，接近人类间一致性。
- REQS 用于训练数据选择时具有下游效用，尤其在小数据规模下。
- **论文原文**：开放与闭源 VLM 虽能较好识别任务成功，但难以稳定评价更广泛的执行质量维度。

## 证据质量与局限

跨来源、跨 embodiment、跨任务组覆盖广，人类 pairwise 验证提升了构念可信度。局限是总样本仅约 2,300，REQS 的维度聚合可能掩盖不同风险；视频观察不能保证看见隐藏环境状态，80% 一致也不等同于程序真值。机器人结果外推到软件/移动 Agent 需重新定义事件严重性和可恢复性。

## 最接近的相关工作

RoboRewardBench、BLINDSPOT 五类执行结果、REVERSAL-BENCH recoverability oracle、阶段式 trajectory evaluation、ordinal reward model 与多维 rubric Judge。

## 如何复用或推进 LLM-as-a-Verifier

让 verifier 输出完整序数分布，而非单点总分；先分别预测完成度、进展、伤害、重试、可恢复性，再由可审计规则聚合。环境可读状态用于硬维度，VLM/LLM 只补充不可程序化的过程判断。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—序数评分分布**：采用 0–5 分布和多维边际分布，报告期望、熵及尾部风险，不把不同失败压成一个 reward。
- **分析推断—pairwise A/B/T**：同终局轨迹仍可按伤害和可恢复性比较；观察不足时输出 T。
- **分析推断—score-level OPD**：分维度蒸馏，硬成功仅约束完成度，不能覆盖安全与过程质量。
- **分析推断—sealed eval**：用环境日志独立重算完成和伤害，保留人类 pairwise 小样本校准 VLM Judge。
