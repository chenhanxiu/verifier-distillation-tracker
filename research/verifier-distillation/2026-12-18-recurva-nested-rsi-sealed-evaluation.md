# Recurva: Explicit Recursive Self-Improvement via Nested Loops

- 收录方向：1｜RSI 评测闭环
- 作者：Yilong Xu, Zilin Wang, Hangyu Ran, Shuangjie Fan, Zhuang Yu, Minrui Xu, Jiaqi Yuan, Haochen Tan, Zhong-Zhi Li, Chang Shu, Zihao Zhou, Xiao Liang, Shiyu Ni, Jingzhe Zhu, Shijie Zhang, Qingqing Sun, Yinhong Liu, Zhijiang Guo
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 16:56:37 UTC（arXiv submission history）
- arXiv ID：2612.29132；DOI：10.48550/arXiv.2612.29132
- 原始论文：https://arxiv.org/abs/2612.29132（v1：https://arxiv.org/abs/2612.29132v1）
- 代码/数据：未见可核验的公开代码（论文称将开源）。
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
Recurva 将优化系统与优化其更新机制分层，并让校准反馈与封存评测严格隔离；负结果本身也是核心贡献。

## 真正新增的内容与核心方法
每层定义可修改目标、更新方法、评测器、预算和反馈策略；X 可见、Y 封存，外层只能经明确嵌套接口调整内层方法。不可变快照、层级预算和事件日志支持重放与归因。Harness² 为双层实例，WorkBuddy Bench 通过单一门控策略 A/B 定位噪声和过拟合。

## 原文实验结果
论文报告 CyberGym 复现率 28.47%→42.87%；Harvey LAB 无显著收益。WorkBuddy 的保留阈值落在测量噪声内，内层可见反馈收益未转移到 Y 层。

## 证据质量与局限
不同任务的反馈质量和起点不同；没有证明任意层数的收益，门控本身也可能因多次候选选择过拟合，最终仍需独立盲测。作者称未来开源，尚未核实公开实现。

## 最接近的相关工作
近邻：Harness²、普通迭代式 harness 优化；差别是显式递归控制和跨层封存接口。

## 可验证的下一步（分析建议，不是原文结论）
固定相同初始版本、预算和任务，比较单层与双层；用开发集 X 产生候选、Y 门控、独立 Z 最终盲测，并记录每次接受/回滚及置信区间。
