# DogmaBench: Evaluating AI Agents on Cross-Modal Biomolecular Research Across the Central Dogma

- 作者：Wen, Xiangyu；Chen, Ruizhe；Gu, Hengrui；Xu, Haowen；Li, Xuchen；Bian, Yujing；Li, Kun；Hu, Xia；Zhang, Wenlong；Zhou, Kaixiong
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.40388](https://arxiv.org/abs/2612.40388)
- 代码/项目/数据：[https://github.com/SEEK-Bio/DogmaBench](https://github.com/SEEK-Bio/DogmaBench)
- 收录方向：主线 4｜职业及专业工作 Agent benchmark

## 一句话结论

复现公开科学研究中的多步骤跨模态分析工作，并独立区分计算流程完成和科学交付质量。

## 新增内容与核心方法

从已发表研究构造 46 项长程任务，提供隔离容器和离线验收；在 15 种 Agent 配置、8 个组织上测试，分别评价步骤与最终科学完成情况。

## 原文实验结果

最好配置综合成绩为 67.4%；Scientific Completion 评分揭示完成流程并不总意味着达成科学结论。

## 证据质量与局限

任务规模有限、来源偏向可计算复现的研究；没有独立湿实验验证，不能由计算分数推断真实实验能力。

## 最接近的相关工作

LABBench、BixBench；以环境复现、多步骤交付及科学质量为核心。

## 可验证的下一步（分析建议，非论文原文结论）

专业分析任务评分可区分工具链是否运行、证据是否支持结论和交付物是否完整，并隔离执行型判据与专家判断。
