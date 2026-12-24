# NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents

- 收录方向：职业／专业工作 Benchmark
- 作者：NextDuplex Team；Chen, Zheqian；Hong, Jiaqiang；Huang, Zhicheng；Jiang, Xinghua；Jin, Yuanyang；Liu, Dongsen；Sun, Qing；Tan, Sitao；Wang, Chenye；Wang, Zetian；Wu, Xi；Yin, Luyao；Yuan, Yue；Zhang, Zheyu；Zhu, Wangda
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.39541
- DOI：https://doi.org/10.48550/arXiv.2612.39541
- 项目、代码或数据：https://github.com/zhivita/NextDuplex

## 一句话结论

固定音频前缀对照定位了交互决策，动态座席沙箱提供端到端验收。

## 核心方法与新增内容

模块层覆盖九项能力，中间层用 300 个同前缀双声道探针，端到端层用五域 120 个多轮会话和状态、安全、流式、语音四道验收。

## 原文实证

论文报告 3,240 次 P2/P3 实时试验，固定前缀探针统一使用 1.5 秒电话时延预算。

## 证据质量与局限

结果受中文电话信道、客户仿真和预算约束；模拟会话不能穷尽真实来电。

## 相关工作

τ²-Bench 采用交互客户与工具沙箱，本文增加双工电话链路及可配对的中间层。

## 可验证的下一步

把检索前的音频前缀与证据冻结用于复测，再用动态用户检验是否能完成真实工作流。
