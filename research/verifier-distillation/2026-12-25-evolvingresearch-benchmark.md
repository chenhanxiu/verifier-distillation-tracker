# EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?

- 作者：Hu, Xiangjin；Yang, Shaoxiong；Fan, Yibo；Xu, Jun；Sun, Mengshu；Lu, Xingyu；Zhang, Wen；Chen, Huajun；Zhou, Jun
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.41016](https://arxiv.org/abs/2612.41016)
- 代码/项目/数据：[https://github.com/zjukg/EvolvingResearch](https://github.com/zjukg/EvolvingResearch)
- 收录方向：主线 4｜职业及专业工作 Agent benchmark

## 一句话结论

将研究任务后续需求表示成活跃约束图，衡量深入、撤销和转向后的交付质量及旧需求保持。

## 新增内容与核心方法

源于 DRACO 的任务与评分准则映射到活跃需求图，150 个多轮研究任务、543 轮；在相同预定用户消息序列与共同 ReAct 框架下测试五个模型，区分不同需求演化类型并逐轮评分。

## 原文实验结果

论文显示研究 Agent 对范围转向响应偏弱，且持续满足需求的程度可能随往后轮次降低；各类型表现不一。

## 证据质量与局限

模拟用户消息固定，不涵盖真实用户随机修正或长期自发行为；报告式交付物评分也无法完全验证事实调查过程。

## 最接近的相关工作

DRACO 与多轮需求遵循评测；将当前有效需求的图结构作为持续验收对象。

## 可验证的下一步（分析建议，非论文原文结论）

存储每轮当前有效的要求及应取消的旧要求；用之前已满足的条款仍满足率、新要求满足率、撤销条款误保留率分解变化。
