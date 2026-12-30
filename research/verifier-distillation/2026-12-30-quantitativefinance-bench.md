# QuantitativeFinance-Bench: Benchmarking AI Agents on Real-World Quantitative Finance Tasks

- 作者：Cao, Zeyu; Zhao, Jessica; Bai, Ke; Dong, Zhikang; Huang, Shaosai; Lin, Xiangning; He, Yizhuo; Zhang, Yunfei; Jia, Jingyi; Polak, Pawel; Douady, Raphael; Yuan, Boqin; Xing, Hanwen; Yu, Julien; Hu, Minxuan; Lan, Xin; Wang, Youting; Chen, Ziheng; Liu, Guanming; Zhao, Yang; Gao, Wentao; Pang, Jacqueline J.; Liu, Peixuan; Lu, Rui; Xu, Shenbo; Sun, Mingjun; Wu, Yinchen; Li, Xiangyi; Ouyang, Zhihao
- arXiv ID：2612.44333
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.44333>
- DOI：<https://doi.org/10.48550/arXiv.2612.44333>
- 代码 / 数据 / 项目：原文未核实到公开项目链接。
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

金融专业任务必须同时通过领域真值、产物和约定检查，而不仅是代码运行。

## 真正新增的内容与核心方法（原文）

86 道从业者题，覆盖衍生品、固收、信用、风险、因子、回测、微观结构和 NLP；隔离 Docker 真金融数据；3300+ 层级断言（无套利、put-call parity、收敛等）；Finance-Zero 非 agent 基线及计算/约定/错标签归因。

## 实验结果（原文报告）

38 单调用 base 配置、9 CLI-agent 配置；最佳端到端 61.7% pass@1，单调用最佳 42.6%。

## 证据质量与局限（分析）

专家样本规模有限，不能代表金融岗位所有职责；严格全断言门槛仍需审计等价解及容差。

## 最接近的相关工作或比较基线

FinBench、BigFinanceBench、Harbor。

## 可复用设计 / 可验证下一步（分析建议）

为专业任务分别设置交付文件、业务数学不变量、容差和可复现真值验收，并独立检查测试是否误拒正确输出。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
