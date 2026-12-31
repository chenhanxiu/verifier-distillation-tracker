# LLM Agents Recover from Silent Tool Failures When Told or When They Know Better

- 作者：Panthi, Sugam；Yeamin, Muhaiminul；Luo, Siyan；Abdelfattah, Rabab
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.47719 （arXiv:2612.47719v1）
- 公开代码/数据：https://github.com/aimsresearchlab/fictional-toolhop
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

模型先验会让无感工具错误的恢复看起来比真正能力强。

## 新增内容与核心方法（原文）

ToolHop 及虚构实体副本注入格式正常的错误值，让后续工具可接受错值；比较原题/虚构题、无标记/错误提示、备用工具和显式后续拒绝。

## 可核实实验结果（原文报告）

指定备用工具无提醒时三个模型真实任务45%成功、虚构6%；无故障88%/82%。提供具体结果错误标记恢复多数虚构任务成功；ALFWorld、HotpotQA有效，ToolMaze重试无效时收益小。

## 证据质量与局限

故障合成和虚构化改变任务分布，行为结论限于所测工具与模型；不代表真实数据恢复比例。

## 最接近的公开相关方向

ToolHop、ALFWorld、HotpotQA、ToolMaze；反事实故障注入。

## 可复用设计或下一步实验（分析建议，并非论文结论）

构造事实不可背诵的任务，在一个已知前序结果注入错误，对比原始、显式错误、恢复 oracle 三条件后任务成功与首错定位。
