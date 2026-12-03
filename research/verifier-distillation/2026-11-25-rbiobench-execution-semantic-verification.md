# RBioBench: an execution-based benchmark for biomedical R code generation

- **收录方向**：短线
- **作者**：Xihao Piao, Dong Wang, Ziwei Yang, Zhenyu He, Zhao Tian, Yilong Zhang, Erick Scott, Jiacheng Lin, Lingwei Zhu, Junjie Chen, Zheng Chen, Jimeng Sun
- **arXiv v1 提交日期**：2026-11-25
- **简报收录日期**：2026-12-03
- **原始论文**：[arXiv:2612.02482](https://arxiv.org/abs/2612.02482)
- **DOI**：10.48550/arXiv.2612.02482
- **公开材料**：[任务、输入与结果包](https://huggingface.co/datasets/xihaopark/RBioBench)

## 核心方法

296 项 Bioconductor 和 Pharmaverse 的 R 代码任务配有隐藏参考输出。诊断把阻止执行的接口错误和成功运行后仍产生错误结果的静默错误分别统计。论文比较直接生成与允许执行反馈后修订的 Agent。

## 原文结果

直接生成时，表现最好的模型通过率为 55.4%。允许执行和修订时最高达到 82.4%，主要改善接口错误。论文同时报告，无执行报错的运行中仍有 25% 生成了错误输出。

## 证据局限

观察范围是生物医学 R 工作流与预设参考输出，其中的错误构成和执行反馈收益需要在其他工具生态独立验证。

## 可复用的评测实验

为可执行工具任务记录两层判定，一层验证调用和执行状态，一层将产物与隐藏参考输出比较。把两层结果交叉统计，在执行成功的样本上单独报告语义错误率。
