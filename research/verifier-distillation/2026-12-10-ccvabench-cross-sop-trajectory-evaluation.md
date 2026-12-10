# CCVABench: Evaluating Virtual Agents in Telecom Contact Centers under Standard Operating Procedures

- 收录方向：长期主线｜长程 Agent benchmark
- 作者：Zhijian Chen、Rui Huang、Antonio De Domenico、Jingxuan Li、Mohamed Sana、Xudong He、Judith Zhang、Fengkai Liu、Nicola Piovesan、Weiguo Tan、Xiaoqian Chai、Zhimeng Zhong
- 首次可核实公开：2026-12-10（论文 arXiv 新提交公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-09 16:20:10 UTC
- 原文：[arXiv:2612.15236](https://arxiv.org/abs/2612.15236)
- DOI：10.48550/arXiv.2612.15236
- 代码或数据：[论文标注的 SOP 技能与任务](https://anonymous.4open.science/r/CCVA-70CF/)。本次未独立验证运行。

## 一句话结论

从同一张 SOP 图生成用户仿真、工具响应和验收条件，可以分别评估客服 Agent 的任务完成与流程合规。

## 新增内容与核心方法

从 31 项专家编制的电信 SOP 中抽取一项或多项，结合客户画像生成流程剧情，并用同一目标路径实例化用户模拟器、确定性工具和评分要求。独立专家检查 124 个最终任务实例，包括单 SOP 和跨 SOP，提供中英版本。规则判定工具及参数和流程条件，LLM Judge 判定对话子目标。两类子项有各自的部分分，全数满足才计严格成功。

## 结果与证据局限

表 1 中 GLM-5.2 SkillAgent 的严格成功率从单 SOP 的 92.6% 降到跨 SOP 的 76.6%。各基线的跨 SOP 分数也下降。证据来自文本仿真，主要评估同类 SkillAgent；作者指出硬匹配可能错杀功能等价路径，生成式子目标 Judge 也可能引入偏差（§3、§4、Limitations）。

## 最接近的工作与下一步

τ²-Bench 强调电信交互和双边工具，CCVABench 把组合 SOP 与流程条件做成可检查的任务材料。可给一组案例编写两条人工确认合法的轨迹，检查是否能保留必要前置条件，同时对等价路径给出相同评分。
