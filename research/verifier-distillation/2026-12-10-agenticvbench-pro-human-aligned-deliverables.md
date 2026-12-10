# AgenticVBench Pro: Can AI Agents Deliver Real Post-Production Jobs in Professional Apps?

- 收录方向：长期主线｜长程 Agent benchmark
- 作者：Zongheng Cao、Xiatao Sun、Jiaxuan Luo、Chong Peng、Su Wang、Chang Shi、Pengcheng Xu、Pin Qian、Yiqing Yang、Kuan Zhang、Shengjun Zhang、Xin Luo、Yingjie Zhao、Yuan Gao、Yufei Zhao、Yingshuo Wang、Michelle Wang、Yiming Si、Xinyu Hu
- 首次可核实公开：2026-12-10（论文 arXiv 新提交公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-09 05:01:43 UTC
- 原文：[arXiv:2612.14340](https://arxiv.org/abs/2612.14340)
- DOI：10.48550/arXiv.2612.14340
- 代码或数据：[基准项目页](https://agenticvbench.com)。素材受基准用途授权，尚未确认完整环境和素材可独立复跑。

## 一句话结论

真实交付件、技能级部分分和编辑盲评结合，可把专业软件任务的操作完成与实际交付质量分开测量。

## 新增内容与核心方法

53 个任务源于真实制作，应用任务使用 CapCut、DaVinci Resolve、Premiere Pro 或 Kdenlive，可通过 GUI 和命令行操作。任务提供客户简报、起始工程和素材，要求提交渲染成品与可打开的工程。以客户发布版本和未修改工程校准评分两端，并用有意引入缺陷的版本校验评分梯度。硬要求直接查验，时序和编辑质量按维度给部分分。另设无应用任务比较产品内置视频 Agent 和编码 Agent。

## 结果与证据局限

创作者和品牌视频最佳均分为 0.39，发布版本为 1.0。七位专业编辑参与盲评，15 种系统配置在聚合排名上与 grader 的 Spearman 相关为 0.97。单一客户发布版本无法覆盖所有合法创意解；部分电影或 CLI 任务用参与比较的 VLM 评分，受测 harness 也缺少成品音视频回放（§2、§4、§6、§7）。

## 最接近的工作与下一步

此前的 AgenticVBench 侧重 CLI 视频任务，VideoGUI 侧重教程动作与流程。可用两个独立专家产出的合格交付件，加上几档可控缺陷样本，检验评分是否奖励等价交付并区分轻重错误。
