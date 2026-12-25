# Scalable Benchmarking of Large Language Model Errors of Omission in Longitudinal Electronic Health Records

- 作者：Fleming, Scott；Beniwal, Arjun；Bhave, Shreyas；Phan, Minh；Le, Nam；Lam, Carson；Fries, Jason Alan
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.40628](https://arxiv.org/abs/2612.40628)
- 代码/项目/数据：[https://github.com/frieslab-stanford/blindspot](https://github.com/frieslab-stanford/blindspot)
- 收录方向：短线

## 一句话结论

以跨时间证据清单定位纵向记录中的遗漏，区分实际作答覆盖与引用覆盖。

## 核心方法

137 个记录、640 条指令；在其中 37 个样本用医师 rubric 验证，按应涵盖信息和证据引用检查遗漏，评估模型排序一致性。

## 原文实验结果

18 模型排序 Spearman 相关 0.95，共同子集 0.92；74% 的遗漏同时未出现在作答文本或引用中；需要综合不同时间点的项目遗漏优势比 1.43。

## 证据质量与局限

静态临床问答而非真实多步 Agent；排序一致性不能代替单条裁决真值。医师子样本有限。

## 可验证的下一步（分析建议，非论文原文结论）

建立必需证据清单，将单时间点事实与跨时间综合事实分层；分别看证据未检索、已检索未写、写入却误判，人工复核每类召回。
