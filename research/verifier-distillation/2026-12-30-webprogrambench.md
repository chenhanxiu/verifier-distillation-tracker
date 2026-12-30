# webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction?

- 作者：Zhang, Xuanwang; Han, Yuteng; Liu, Xinyu; Zhu, Junze; Peng, Kaiyuan; Zhang, Yumeng; Meng, Kunze; Chen, Yanquan; Pei, Mingyu; Ma, Zheng; Lu, Lewei; Wu, Zhen; Dai, Xinyu
- arXiv ID：2612.44359
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-28（UTC）
- 版本：v2，2026-12-29（UTC）
- 原文：<https://arxiv.org/abs/2612.44359>
- DOI：<https://doi.org/10.48550/arXiv.2612.44359>
- 代码 / 数据 / 项目：<https://github.com/NJUNLP/webProgramBench>；<https://webprogrambench.com/>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

黑盒交互复刻真实 app 的验收应覆盖界面、服务与持久化，避免前端假实现通过。

## 真正新增的内容与核心方法（原文）

40 真实 app、6 领域，agent 只能主动探索参考应用，输出可部署实现；自动生成 14302 executable tests、526229 断言，跨层核对 interface/service/persistence。

## 实验结果（原文报告）

5 个 leading LLM 无一在任何一个 app 达到 95% 测试通过阈值。

## 证据质量与局限（分析）

测试覆盖的行为并非应用全部语义，参考实现可访问性与生成 test 的等价解需独立审计；v2 仍为预印本。

## 最接近的相关工作或比较基线

SWE-bench、WebArena、黑盒软件复建。

## 可复用设计 / 可验证下一步（分析建议）

业务状态验收与 GUI 表面检查解耦，增加更新后持久化/权限/跨工作流的测试。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
