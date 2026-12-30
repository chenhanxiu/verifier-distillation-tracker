# Agent as a Bench: What Do AI-Generated Tests Contribute to Evaluation?

- 作者：Liu, Fengshuo; Wang, Zeyuan; Wang, Jing; Luo, Lie; Liu, Ying; Sun, Ruize; Song, Zhenghan; Li, Yanran
- arXiv ID：2612.41635
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-25（UTC）
- 版本：v1，2026-12-25（UTC）
- 原文：<https://arxiv.org/abs/2612.41635>
- DOI：<https://doi.org/10.48550/arXiv.2612.41635>
- 代码 / 数据 / 项目：<https://github.com/Adkid-Zephyr/agent-as-a-bench>
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

评测 Agent 生成的测试是否真正增量捕捉错误，需要冻结测试并在未参与生成的程序上复验。

## 真正新增的内容与核心方法（原文）

Agent 在少量代码上根据反馈生成测试，冻结输入再对其他解决方案，比较完整测试、短子集和生成测试；从 task description 人工核实新增错判。

## 实验结果（原文报告）

HumanEval 确认一条全套遗漏错误，预定 120 程序无更多；MBPP+ 一题 104 现有输入皆整数，负分数暴露遗漏，另归档 6 通过程序同错误；8 生成输入捕获 5/6 已知失败，随机 3、按开发失败选 4。

## 证据质量与局限（分析）

新增发现数量少、集中于特定任务；测试对不同程序的判定能力不是普遍保证。

## 最接近的相关工作或比较基线

EvalPlus、SWE-bench oracle auditing。

## 可复用设计 / 可验证下一步（分析建议）

构造一批经独立核验的合法/错误产物，冻结新评分规则后测增量召回、误拒和漏测行为。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
