# Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution

- 收录方向：长期主线｜RSI
- 作者：Jiaxi Li、Huaqin Zhao、Zhisheng Qi、Haowen Xu、Bing He、Zhongzhi Li、Ninghao Liu、Yu Wang、Jin Lu
- 首次可核实公开：2026-12-09（arXiv 当日新提交公告，北京时间）
- 版本：arXiv v1；版本日期：2026-12-08 UTC（v1 日期）
- 原文 / Canonical URL：[arXiv:2612.12383](https://arxiv.org/abs/2612.12383)
- DOI：10.48550/arXiv.2612.12383
- 代码或数据：[论文标注的代码](https://github.com/plusnli/Forth-and-Back)；本次未独立核实运行。

## 一句话结论

把失败反馈沿执行步骤往回定位，再区分修技能与提炼经验，减少轨迹级复盘的笼统归因。

## 真正新增的内容与核心方法（原文）

由成功轨迹提取可复用技能，失败轨迹从失败结局沿步骤回溯；将归因用于修订缺陷技能，或为技能调用和原子工具动作保留经验。以独立任务完成结果比较基线与逐步回溯。

## 关键结果（原文）

公告报告相对最强基线上限：WebArena-Verified 任务成功 +10.3 个百分点，AppWorld 任务完成 +12.0、场景完成 +7.9；逐步归因的下游完成表现更好。

## 证据质量与局限

本次核实到官方公告与公开摘要；各基模型条件、方差和独立隔离的细节未确认。未证明回溯解释给出的根因一定有反事实因果效力。

## 最接近的相关工作

[Reflexion](https://arxiv.org/abs/2303.11366) 保存自然语言反思；[EvoFoundry](https://arxiv.org/abs/2612.06629) 从失败重试与巩固经验；此文侧重步骤级归因与分别修订。

## 可复用设计与下一步（分析建议）

对同一失败库比较整轨总结与步骤回溯，单独验证证据定位和执行结果；候选修订在隔离任务族、未见场景和已掌握任务的回归集上通过后才晋级。
