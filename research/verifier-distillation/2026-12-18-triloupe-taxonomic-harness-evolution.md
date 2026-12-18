# TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery

- 收录方向：1｜RSI 评测闭环
- 作者：Jiawei Wang, Shenghao Wang, Zexin Huang, Peijie Ye, Chuanqi Wang, Qiwei Ma, Quanlin Chen, Zheqi Lv, Xueqi Li, Da Cao, Tat-Seng Chua
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 17:28:45 UTC（arXiv submission history）
- arXiv ID：2612.29210；DOI：10.48550/arXiv.2612.29210
- 原始论文：https://arxiv.org/abs/2612.29210（v1：https://arxiv.org/abs/2612.29210v1）
- 代码/数据：未核实可用项目代码。
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
领域 Agent 的工具和技能可通过记录失败及双目标得分迭代，避免单一成功率掩盖另一类失误。

## 真正新增的内容与核心方法
冻结多模态基座，按需查图像、DNA、分类文本；将 harness 版本、推理轨迹、识别和发现得分写入演化历史图；从历史选择父版本，诊断常见错误、修改工具/技能、重新评估。BIOSCAN-Nova 以 2010 年后描述物种模拟未知物种；优化用各 2,000 个识别、发现训练查询，测试有 seen/unseen/discovery 各 500 项。

## 原文实验结果
论文报告图像+DNA 联合指标 J=94.05，并称联合识别和发现表现最高；独立测试查询与迭代所用训练查询分离，测试参考库含新增物种。

## 证据质量与局限
聚焦昆虫等分类及参考库约束；时间截断模拟未知物种并非真实新种发现，不能将领域成绩直接外推到其他 agent；未独立复现。

## 最接近的相关工作
近邻：DeepTaxon、BIOSCAN-5M、固定阈值未知类别拒判；新增动态证据与评测驱动 harness 修订。

## 可验证的下一步（分析建议，不是原文结论）
将成功率与未知拒判/错误承诺分别作为门控；在固定未见类别保留集对每轮工具变更做独立回归，并记录父版本。
