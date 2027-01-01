# FD-ToolBench: Benchmarking Full-Duplex Voice Agents Across Live Tool Calling and Asynchronous Result Delivery

- 作者：Zhou, Yewei；Wang, Xinru；Teng, Yihua；Xie, Xudong；Chen, Linpeng；Chen, Hao；Zhang, Shaojun；Fan, Guoliang；Zhang, Bin；Xu, Zhiwei；Ren, Pengjie
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50110 （arXiv:2612.50110v1）
- 公开代码/数据/项目页：https://github.com/RoyZYWei/FD-ToolBench
- 收录方向：主线3：Personal/Mobile Agent benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

全双工语音 Agent 需联合评价实时工具调用与异步结果交付，而非单次函数正确率。

## 新增内容与核心方法（原文）

FD-ToolBench 1420实时对话场景：880 live tool call 与540 asynchronous result delivery；七类决策（何请求、用何工具、何时、听谁、报告什么、何时说、如何续谈）。任务正确和时序均判，11商用/开源语音 agents。

## 可核实结果（原文报告）

Table 2 显示两个阶段能力未必一致，10/11 agents 在非目标说话者识别上是 live 阶段最弱项；模型可能在工具未成功时流畅宣称完成。

## 证据质量与局限

语音为合成而非真实用户；说话者顺序固定、模拟环境，未验证真实网络延迟及多人复杂场景。

## 最接近的公开相关工作

VoiceAgentBench、API-Bank、全双工语音基准；新增工具生命周期与异步口径。

## 可复用设计或下一步实验（分析建议，非论文结论）

将工具实际返回与口头确认事件对齐，独立判工具正确性、抢话/推迟、虚报完成和历史意图变化。
