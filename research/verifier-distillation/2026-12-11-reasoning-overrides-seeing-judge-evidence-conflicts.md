# When Reasoning Overrides Seeing: Diagnosing Conflicts Between Visual Evidence and Reasoning Chains in Multimodal Judges

- 收录方向：短线
- 作者：Yaying Chen、Kelu Yao、Junxiao Xue、Zenan Chen、Shanji Liu、Yekai Huang、Chenghui Lv、Xiangyang Miao、Wen Shen、Chao Li
- 首次可核实公开：2026-12-11（arXiv 新提交公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-10 13:11:43 UTC
- 原文：[arXiv:2612.16726](https://arxiv.org/abs/2612.16726)
- DOI：10.48550/arXiv.2612.16726
- 代码或数据：论文含补充材料，未核实独立代码或数据仓库。

## 核心方法

固定图片、问题和错误答案，仅改变是否向 Judge 提供有误的推理链。实验包含自然模型错误、配对图片生成的错链，以及分别在视觉观察和后续推断阶段注入错误的对照。以错误答案拒绝率和拒绝转为接受的变化衡量漏判。

## 原文结果与局限

六个 VLM Judge 均表现出错链导致的错误放行。阶段对照里，错误观察的误导效应较错误推断更大，六个 Judge 的阶段差异置信区间均不跨零（表 2）。试验聚焦视觉计数和实体存在问题，未测真实业务账单或完整长对话。结果针对错误推理链干扰，不能用于估算补充可信原始证据必然带来的收益。

## 评测实验建议

可在同一批人工确认的错误会话中做三种输入对照：原有输入、附原始证据、附原始证据及可能错误的摘要。固定 Judge 和输出协议，区分原始证据未提供、看错证据和推断错误，按错误类型报告召回与误报。
