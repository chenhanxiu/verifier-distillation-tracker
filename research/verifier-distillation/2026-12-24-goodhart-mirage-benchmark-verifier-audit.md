# The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains

- 收录方向：短线
- 作者：Fidian Team；Beirami, Ahmad；Cemri, Mert；Chen, Hubert；Lin, I-Ju；Parandeh, Ali；Pourabolghasem, Reza；Watts, Mike
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.39507
- DOI：https://doi.org/10.48550/arXiv.2612.39507

## 一句话结论

难度和通过率变动需要用独立参考评分核对，评分器偏差可能改变排名和实验结论。

## 核心方法与新增内容

20 个基准、17 个模型和约 5 万条轨迹。以可访问产物、轨迹和规则的 Agent 验证流程配合专家复核，审计官方通过与失败。

## 原文实证

作者报告汇总召回率 69%、精确率 80%，存在 39 个显著的模型两两排名反转。DeepSWE 1.1 一组扩大采样的实验中，官方 68%→97%，参考评分 12%→15%。

## 证据质量与局限

参考 Oracle 估计准确率约 94%，有残余误差；具体失真程度依赖所选基准、模型和采样条件。

## 可验证的下一步

对同一批提交盲评调难前后的题与 rubric，报告双方的误放、误拒及模型分项通过率。
