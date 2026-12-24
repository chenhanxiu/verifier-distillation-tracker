# SMASH: Structured Memory from Agent Session Hypergraphs

- 收录方向：短线
- 作者：Lin, Yi；Li, Guanye；Zhu, Hanyuan；Fang, Kuai
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-22（UTC）
- 原文：https://arxiv.org/abs/2612.38062
- DOI：https://doi.org/10.48550/arXiv.2612.38062
- 项目、代码或数据：https://github.com/buildsense-ai/SMASH

## 一句话结论

用跨会话依赖记录区分遗漏历史信息和沿用已经失效的状态。

## 核心方法与新增内容

从原始执行日志构造会话内超边及会话间依赖，按依赖溯源恢复历史观察，并阻止依赖已失效过程的写入。

## 原文实证

有标准依赖时，受控重规划的不安全写入由 25/48 降为 0/48，自动提取依赖仍有 11–14/48。

## 证据质量与局限

关键实验包含模拟、固定依赖和已知调用归属；自动依赖抽取是明显瓶颈。

## 可验证的下一步

在少量跨会话样本上人工标注任务依赖，比较标准依赖与自动抽取组的证据命中和终态完成率。
