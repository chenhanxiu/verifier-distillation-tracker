# HARVEST: Harnessing Analogical Rescue from Verified Experience for Self-Training Language Agents

- 收录方向：长期主线｜RSI
- 作者：Ning Wang、Zhengxin Zhang、Maosen Tang、Sainyam Galhotra、Claire Cardie
- 首次可核实公开：2026-12-14（此 arXiv 版本的公开公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-11 02:32:07 UTC
- 原文：[arXiv:2612.17878](https://arxiv.org/abs/2612.17878)
- DOI：10.48550/arXiv.2612.17878
- 代码或数据：未核实作者公开实现。

## 一句话结论

从其他已验证的成功轨迹检索相似步骤来救回难题，可以扩大自训练数据覆盖。

## 新增内容与核心方法

每轮先独立尝试残余训练题。仍失败的任务按题目、上一步动作和工具观察检索其他任务中的已验证动作，在每一步提供类比提示。只保留通过验证的轨迹，训练前去除提示，并与无引导成功轨迹合并。评估使用基准测试口径和无引导解码，三轮收集与训练对照 ReST-EM 等基线，主结果报告三种种子的均值及方差。

## 结果、证据与局限

相对各设置最强基线，ToolQA-D、ToolQA、MATH、FinQA、BIRD 的平均 pass@1 分别多 4.9、3.7、2.3、4.9、0.4 个百分点。作者报告训练计算量下降 88%，不等于在线检索及生成成本同比下降。终态可验真、已验证经验覆盖和动作可类比性限制适用范围，长程真实交互中还需复核过程质量（§4–6，表 1）。

## 最接近的工作与下一步

ReST-EM 从已成功执行中自训练。HARVEST 主动修复剩余训练题。可在固定轨迹预算下比较同题反思和跨题类比，将训练题救回数与封存任务 pass@1 分开报告。
