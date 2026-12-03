# HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?

- **收录方向**：短线
- **作者**：Yuxin Chen, Zhengzhou Cai, Yi Zhang, Ziang Ye, Yaorui Shi, Mayongyi Jin, Yaqi Huo, Fan Wu, An Wang, Hansi Yang, Xi Su, Yueqing Sun, Xierui Song, Xiang Wang, An Zhang, Tat-Seng Chua
- **arXiv v1 提交日期**：2026-12-01
- **简报收录日期**：2026-12-02
- **原始论文**：[arXiv:2612.01122](https://arxiv.org/abs/2612.01122)
- **DOI**：10.48550/arXiv.2612.01122
- **公开材料**：[论文全文与评分示例](https://arxiv.org/html/2612.01122v1)

## 核心方法

把 32 个日常项目转成带依赖的可执行任务，放在含 70 个 Web 应用和 194 个有状态服务的模拟环境中运行。评分结合终态检查与基于 Rubric 的产物验证，平均每个项目 195 项评分标准。作者对部分子任务采用同一评分标准，比较独立执行与嵌入完整项目执行。

## 原文结果

论文报告，两个设置下表现最好的配置分别完整完成 31.5%（最小脚手架）和 38.5%（有 Harness）的子任务。所有配置均未完整完成一个项目。相同子任务嵌入完整项目后表现下降。

## 证据局限

结果基于 32 个项目和模拟环境。对子任务的配对对照能减少评分标准变化的干扰，但不能将全部差距归因于单一因素，因为前序失败、上下文积累和动态事件在整链中可能同时出现。

## 可复用的评测实验

在同一组有依赖的任务上分别从预置正确状态运行单步、从初始状态运行整链。两组复用终态检查器，分别报告子任务完成率、项目完成率和首次失效依赖的位置。
