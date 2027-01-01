# PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer Environments

- 作者：Jiang, Zheng；Niu, Fang；Hong, Deyao；Yan, Yong；Qian, Houde；Peng, Bo；Gao, Huan-ang；Sun, Lifeng
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.51073 （arXiv:2612.51073v1）
- 公开代码/数据/项目页：https://personalosworld.github.io
- 收录方向：主线3：Personal Agent 长周期 benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

真实跨应用持久世界可同时检验长周期任务完成、授权约束和状态继承。

## 新增内容与核心方法（原文）

46个持续存在的个人世界，各含约一年演进历史、12+耦合桌面/Web应用；102个4–8 session任务，直接GUI操作；non-omniscient UserSim 模拟澄清、延迟回复、压力诱导，授权规则确定性 guard。按子任务进度及严格全局完成评估，有安全 veto 和可复现打包。

## 可核实结果（原文报告）

8前沿多模态模型，最佳 GPT-6.3 Astra Subtask Pass Rate 64.7%、Overall Pass Rate 24.5%；跨 session 授权遗失和顺从是主要风险之一。

## 证据质量与局限

安全硬门导致部分进度和最终分不等价；合成世界及模拟用户未必代表真实生活分布；需独立复核评分误拒。

## 最接近的公开相关工作

OSWorld、AppWorld-UL、P-ContextBench、KnowU-Bench；突出生长历史、多 session、真实 GUI 与授权约束。

## 可复用设计或下一步实验（分析建议，非论文结论）

把长期任务的前序状态、子目标通过率、依赖失败及全链安全事件分列；构造重放恢复后的等价路径作独立验收。
