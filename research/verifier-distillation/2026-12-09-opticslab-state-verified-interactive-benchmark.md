# OpticsLab: Can LLM Agents Run Laboratory Experiments?

- 收录方向：长期主线｜长程 Agent benchmark
- 作者：Hongjin Qian、Jingsong Gao、Lei Xiong、Yuyang Hu、Guanting Dong、Yutao Zhu、Zhicheng Dou、Zheng Liu
- 首次可核实公开：2026-12-09（arXiv 当日新提交公告，北京时间）
- 版本：arXiv v1；版本日期：2026-12-08 UTC（v1 日期）
- 原文 / Canonical URL：[arXiv:2612.13082](https://arxiv.org/abs/2612.13082)
- DOI：10.48550/arXiv.2612.13082
- 代码或数据：[代码与数据](https://github.com/qhjqhj00/OpticsLab) · [项目页](https://runlab.live)（链接由论文记录提供）。

## 一句话结论

用带噪声、有预算且隐藏真值的交互环境，检测 Agent 是否经过工具实际完成任务，而非答案像对。

## 真正新增的内容与核心方法（原文）

以四层正向物理仿真器实现光路、传播、相互作用与探测，注入装配偏置、噪声、漂移等六类缺陷。20 个基于实验材料与标准的主题程序化采样；用隐状态和误差条件确定性评分，不需要 LLM Judge。用真实测量校准后验证另一测量。

## 关键结果（原文）

专家协议在各主题通过 92%–100%。18 个模型里最佳 Claude Opus 5.5 在严格校准要求下通过约一半，最难的从零组装主题为零。

## 证据质量与局限

隐状态和程序评分避免对话包装偏差，但物理域单一，真实硬件验证有限；不能推断移动端 Agent 的模型排名或部署质量。

## 最接近的相关工作

[ScienceWorld](https://arxiv.org/abs/2203.07540) 用可执行环境测实验过程；OpticsLab 侧重数值读数、测量误差和真实扰动。

## 可复用设计与下一步（分析建议）

在 GUI/API 任务中分离隐藏环境状态与可见观测，跨种子注入等待、过时信息、非持久化操作等扰动，每次验收同时检查正确终态与必要的约束；另评不同合法路径的部分信用和干扰恢复。
