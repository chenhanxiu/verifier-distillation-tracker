# Recursive Autonomous Science through Self-Improving Agent Harnessing

- 作者：Yibo Wen, Maojiang Su, Jiale Chen, Ali ElSheikh, Weimin Wu, Chenwei Wu, Mohit Bansal, Han Liu
- 首次公开日期（arXiv 公告日）：2026-12-22；此前一次检查时该批公告页尚未可读，本次补核。未另行证实此前独立公开版本。
- arXiv 投稿/版本日期：20 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.33746](https://arxiv.org/abs/2612.33746) · [全文](https://arxiv.org/html/2612.33746v1) · [DOI](https://doi.org/10.48550/arXiv.2612.33746)
- 代码/数据：https://ras.open-ssi.org/
- 收录方向：主线 1 — Agent Evaluation 的 RSI（评测驱动闭环）

## 一句话结论

把科学工作中发现和学习两种失效拆开，让闭环针对弱项改规划或建模 harness，独立重跑验证提升。

## 真正新增的内容与核心方法（原文）

RAS 每轮以 discovery 和 learning 双门对实验 campaign 评分，根据弱项修改规划或建模部分。回放、模拟或新运行筛选编辑；由独立重复运行确认保留；固定同一实验测量比较预测模型，通过 answer guard 防止记住设计答案。

## 关键实验结果与验证口径（原文）

Autonomous Science Bench 表1：GPT-5.6 Luna resolution 19%→67%、Sonnet5.5 19%→86%，同轮次仅修改基础 harness 的平坦对照33%/64%。每 campaign 六次新运行，两门均合格才通过；未见生物 campaign 两执行器从0提升至2/6。

## 证据质量与局限

科学实验模拟环境和少量 campaign，迁移仅一个未见场景，成本优势取决于比较对象；独立运行不是所有问题的独立分布，无法证实持续自主科学突破。

## 最接近的相关工作

Autonomous Science Bench、自动 harness 搜索、AI Scientist；新增昂贵且有噪声反馈条件下的分层编辑与双门确认。

## 可复用设计 / 验证下一步（分析建议）

将 Agent 失败分为信息获取和推断/决策两阶段，固定既有证据只更换后一阶段实现，再用新轨迹双门盲测，防止用结论记忆替代过程。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
