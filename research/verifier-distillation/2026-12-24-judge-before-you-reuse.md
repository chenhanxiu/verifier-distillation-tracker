# Judge Before You Reuse: Experience Management with Decision Models for LLM Agents

- 收录方向：生成式／概率型 Verifier
- 作者：Zhang, Haoting；Xu, Te；Lee, Heng-Yu；Xiao, Jun；Naresh, Niranjan Uma；Lin, Yunduan
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.38590
- DOI：https://doi.org/10.48550/arXiv.2612.38590

## 一句话结论

把历史轨迹是否适用、是否有证据支持做成显式判断。

## 核心方法与新增内容

生成模型输出带出处的任务专用建议；概率型决策模型回答适用性与证据支持问题。历史含原始执行步骤及验证器反馈，AppWorld 通过环境状态单测验收。

## 原文实证

正文表 I–II 对比 SkillFlow 的 10 至 1,000 条嵌套历史及 AppWorld 168 个顺序任务。作用集中在历史已有同场景变体的任务，首个变体上广谱经验方法 ACE 更强。

## 证据质量与局限

AppWorld 把同场景变体排在相邻位置；效果可能依赖重复结构与高质量历史反馈。

## 相关工作

ACE 用共享手册总结经验，ReasoningBank 和 AWM 也以历史经验指导行动。

## 可验证的下一步

按历史是否含同场景样本分层，比较相似度检索、带来源的适用性门控和无历史对照。
