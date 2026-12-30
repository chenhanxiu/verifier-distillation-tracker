# LiveTrainBench: Evaluating AI Agents as Online Training Supervisors

- 作者：Wu, Xinbo; Zhang, Yueheng; Cai, Hongyi; Xi, Alex
- arXiv ID：2612.44999
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.44999>
- DOI：<https://doi.org/10.48550/arXiv.2612.44999>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

把在线训练监督设计为可回放的专业工作任务，确保干预效果可做反事实。

## 真正新增的内容与核心方法（原文）

OS sandbox 的 8 类训练 workload、6 控制维；agent 只看训练/验证 telemetry、任务/model/data 身份匿名，隔离 held-out test。固定单 run 计算预算，确定性 replay 任意决策点。

## 实验结果（原文报告）

12 model families、6780+ 轨迹；监督随规模/推理投入扩展，最强单 run agent 多 workload 胜多 trial 搜索、离线超参数搜索和文献基线。

## 证据质量与局限（分析）

训练环境和故障类型为选定集合；匿名化可能与真实工程运维信息不同，结果不证明全领域监督能力。

## 最接近的相关工作或比较基线

MLAgentBench、自动训练优化、在线 HPO。

## 可复用设计 / 可验证下一步（分析建议）

为可恢复工作在每个检查点保存状态与随机种子，成对回放干预和 no-op，评价下游效果。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
