# NebulaGuard: A Unified Content-Safety and Action-Risk Guardrail for Mobile GUI Agents

- 收录方向：2｜生成式/分布式 Verifier
- 作者：Zhiguo Ding, Zhengyu Wang, Liu Yang, Xiaoyang Zhang, Yang Zhao, Tao Liu, Jin Nie, Xiaolong Wu, Wanpeng Pan
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 04:29:04 UTC（arXiv submission history）
- arXiv ID：2612.27884；DOI：10.48550/arXiv.2612.27884
- 原始论文：https://arxiv.org/abs/2612.27884（v1：https://arxiv.org/abs/2612.27884v1）
- 代码/数据：论文称数据与模型将公开，未核实已公开链接。
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
Mobile GUI 的逐步风险评测可以用分字段的校准概率和不同处置阈值，而不是统一 yes/no。

## 真正新增的内容与核心方法
先检查意图、执行中逐步判断内容安全与动作风险；九类动作风险、十类内容安全标签，自动数据飞轮约 3 万风险轨迹；SFT/GDPO 后按二元 safeLabel 做 Beta calibration、三类 riskLevel 做 Dirichlet calibration，再硬规则、置信分级、阈值处置。证据来自用户指令、GUI 轨迹和风险标签；业务记录按 30/70 校准/测试。

## 原文实验结果
作者报告指令层内容安全平均 F1 0.914；TrajectoryBench 动作风险 F1 0.979、任务完成率 85.3%；测试 riskLevel ECE 0.0036→0.0018，safeLabel ECE 0.0080→0.0010；难例分别 0.3442→0.1115、0.4714→0.0384。

## 证据质量与局限
以 GUI 安全为主，不等价通用任务正确性；随机业务划分可能同分布，罕见高风险和跨域可靠性需独立验真；校准不能提升排序判别能力。数据模型称待发布。

## 最接近的相关工作
近邻：OS-Sentinel、通用内容 guardrails；新增动作和内容联合输出、分级判断与概率校准。

## 可验证的下一步（分析建议，不是原文结论）
构建按风险/错误类型分层的保留集，报告每类 precision/recall、ECE、Brier、risk–coverage 及误拒任务完成损失，校准阈值与最终评测隔离。
