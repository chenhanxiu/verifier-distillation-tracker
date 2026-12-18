# Generative Verification of Evolving Code States for Early Feedback and RL Rewards

- 收录方向：2｜生成式/分布式 Verifier
- 作者：Zihan Ma, Taolin Zhang, Jiahao Wang, Shudong Liu, Jiashuai Liu, Yifei Li, Zhuoyi Lin, Minnan Luo
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 17:52:14 UTC（arXiv submission history）
- arXiv ID：2612.29253；DOI：10.48550/arXiv.2612.29253
- 原始论文：https://arxiv.org/abs/2612.29253（v1：https://arxiv.org/abs/2612.29253v1）
- 代码/数据：未核实公开代码权重链接。
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
利用实际执行与成功修复定位监督，使中间代码状态在最终测试前获得结构化判断。

## 真正新增的内容与核心方法
输入题目、当前代码/仓库视图；输出理由、修复相关行区间、判定（含多类 verdict）。阶段 I 将教师输出区间投影到真实修复差异与执行标签；阶段 II 按判定和区域分别做 field-wise policy gradient，不让不准确理由或区域替代真实判定。训练用执行/修复证据，测试用当前状态。

## 原文实验结果
1,435 个时序保留代码状态上 9B balanced accuracy 84.87%，超过 AceCodeRM-7B 12.41 pp；binary accuracy 87.67% 对 397B 教师 85.37%；LiveCodeBench 前 8 次测试后的残余错解召回 81.25%；TACO 极难子集相同召回的 64 路理想并行执行仍慢 6.5 倍。

## 证据质量与局限
修复区间不是所有可能正确修复的全集，执行测试也不等同完整程序正确性；代码领域、硬测试可验，开放语义轨迹仍待验证。评分不是已验证的概率校准分布。

## 最接近的相关工作
近邻：CodeJudge、AceCodeRM、CodeScaler；差别在生成式区域证据和执行锚定的字段级目标。

## 可验证的下一步（分析建议，不是原文结论）
在保留轨迹上分别度量二元/多类 verdict 混淆矩阵、定位 IoU/证据覆盖、残余错误召回；额外测试概率校准、无证据拒判和长轨迹。
