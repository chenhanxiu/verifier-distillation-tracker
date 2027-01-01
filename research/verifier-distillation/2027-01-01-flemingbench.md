# FlemingBench: How Many Scientific Discoveries Are Our AI Agents Missing?

- 作者：Dong, Yiru；Dai, ChengLin；Shang, Jihuan；Zhou, Leijun；Yu, Yanke；Liu, Zhihao；Xiang, Qu；Wu, Xuejun；Qian, Buyue；Chen, Xi；Zheng, Yaowei；Hu, Junhao
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50532 （arXiv:2612.50532v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：主线4：职业 benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

科学研究 Agent 不仅要完成原任务，也要评估能否发现任务之外的可证实异常。

## 新增内容与核心方法（原文）

10类可交互科学环境种植可发现的隐藏机制，200个共享 handoff；按最终解释与已知机制评 ExDiscovery，重放动作测信号暴露、统一证据和预算对比判断与继续探索，人工标注 reference。

## 可核实结果（原文报告）

8 agents 无提示时平均 ExDiscovery 14.0%；GPT-6 Astra 与6.3 Astra 同样常建议继续调查，但相同证据/余预算下实际发现33.0% vs 66.1%。

## 证据质量与局限

隐藏机制和虚拟环境构造，开放真实科研不存在完整发现清单；分数不能等价真实发现率。

## 最接近的公开相关工作

AI Scientist、Agent Laboratory、科学发现 benchmark；区别在于对原始目标之外发现和错过的诊断。

## 可复用设计或下一步实验（分析建议，非论文结论）

在可验证职场工作环境植入独立可检测异常，区分是否遇见、是否意识到、是否调查、是否产出正确结论。
