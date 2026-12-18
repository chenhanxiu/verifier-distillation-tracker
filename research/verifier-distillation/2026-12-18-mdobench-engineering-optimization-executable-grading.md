# MDOBench: A Coding Benchmark for Multidisciplinary Design Optimization

- 收录方向：4｜职业/专业工作场景 benchmark
- 作者：Tianyang Huang (UC San Diego), Michael A.P. Warner (UC San Diego), John T. Hwang (UC San Diego)
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Wed, 16 Dec 2026 22:52:12 UTC（arXiv submission history）
- arXiv ID：2612.27619；DOI：10.48550/arXiv.2612.27619
- 原始论文：https://arxiv.org/abs/2612.27619（v1：https://arxiv.org/abs/2612.27619v1）
- 代码/数据：https://mdobench.pages.dev（项目与发布入口）
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
设计优化职业任务可以通过独立数学/数值条件评分非唯一的专业交付物，而不用模型 judge 或唯一最终解。

## 真正新增的内容与核心方法
以开源 MDO 技术代码和工程文献构建 98 个人工验证组件、50 个模型、66 个优化问题；分 T1 正向物理模型、T2 导数、T3 求解器，独立执行避免错误传递。前两者与独立参考实现对比，T3 以参考梯度检验一阶必要条件与可行性，另测运行效率及 Dolan–Moré profile。

## 原文实验结果
论文报告优化任务最高排行榜得分 64.7/100；提供 harness、问题集及审阅网站。

## 证据质量与局限
满足一阶必要条件不足以保证全局或严格局部最优，受参考实现与容差制约；工程模型样本不能替代真实团队交付体验；未独立运行。

## 最接近的相关工作
近邻：SWE-bench、工程优化任务集；差别是原始数值模型/导数/求解流程和无 LLM 可执行评分。

## 可验证的下一步（分析建议，不是原文结论）
将专业任务输出分成复算、约束、结果、效率模块；用多个可行解/边界错误的变异测试验证评分器，显式容差和误差归因。
