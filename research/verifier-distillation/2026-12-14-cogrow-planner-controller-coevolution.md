# CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks

- 收录方向：长期主线｜RSI
- 作者：Kaichen He、Siyuan Cao、Zihao Wang、Yitao Liang、Zilong Zheng、Yiwu Zhong
- 首次可核实公开：2026-12-14（arXiv 公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-11 09:10:49 UTC
- 原文：[arXiv:2612.18192](https://arxiv.org/abs/2612.18192)
- DOI：10.48550/arXiv.2612.18192
- 代码：[作者项目仓库](https://github.com/PKU-VaLuE-Lab/CoGrow)

## 一句话结论

执行反馈先定位技能瓶颈，控制器学习停滞后再改动规划层拆解，可以减少把难点误归因给单一层的风险。

## 新增内容与核心方法

规划器把长任务组织成可执行的技能结构，控制器按子技能执行。用运行反馈识别失败集中阶段，优先训练相应控制器；若局部学习趋于饱和仍然失败，再重组技能并训练受影响的控制器。Full Craftax 用每个种子 256 个新起点开发回合选检查点，再用 1,024 个独立回合测成功率，汇总三个种子。

## 原文结果、证据与局限

Full Craftax 四个目标的平均成功率为 40.13%，较最强总体基线 PPO-RNN 的 22.68% 相对提升 76.9%。Minecraft 中只演化脚手架结果为 52.8%，加控制器更新后为 58.6%。Full Craftax 滤除了选点时见过的回合，仍在相同目标族评估。RoboCasa 报告训练曲线末端结果，证据口径和 Craftax 独立测试不同（表 1–3、附录 D）。

## 最接近的工作与下一步

Minecraft 上的 MineEvolve 与 XENON 使用固定领域结构或演化规划。CoGrow 对比规划调整与控制器学习联合更新。可保留「只改规划」「只改执行」「联合更新」三组，按瓶颈类型报告变化，再用封存起点和陌生任务验收。
