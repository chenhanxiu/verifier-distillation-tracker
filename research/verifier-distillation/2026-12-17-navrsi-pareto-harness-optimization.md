# NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses

- 收录方向：递归自我改进
- 作者　Chengzhi Liu、Zhuo Liu、Yichen Guo、Yanqing Liu、Yuxiang Lai、Zhen Zhang、Xin Yu、Yuzhe Yang、Xin Eric Wang
- 首次公开　2026-12-17（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-16 UTC）
- 原始论文　[arXiv:2612.25663](https://arxiv.org/abs/2612.25663)
- 代码与数据　[代码](https://github.com/UCSB-AI/NavRSI) · [项目](https://navrsi.github.io/)

## 一句话结论

用当前 Pareto 前沿决定下一轮修哪类问题，并保留按目标归类的修复经验，可以在固定模型下改善任务成功与运行开销之间的折衷。

## 方法与新增

每轮从候选前沿选择落后指标和覆盖不足的区域。提出器读取执行失败、成功轨迹及 NavSkill 的按目标记录，更新运行时 hook，再以多指标反馈重算前沿。训练搜索、校验重排和最终测试分别使用不同集合。验证集用于重评候选，测试集只评估最终前沿。

## 原文证据与局限

四个评测、五种骨干模型在匹配优化 token 预算下比较。Terminal-Bench 2.0 上 Qwen3.5-9B 的综合分从基础 0.96 升至 1.16，Meta-Harness 为 0.98。AgentDyn 消融显示缺少 Pareto 引导时，Gemini-3.8-Flash 的工具调用增加 34%。综合分和超体积依赖归一化、参考点以及所选目标。研究支持评测内折衷的改善，对实际部署的门槛仍要单独验证。见表 1–5。

## 相关工作与下一步

[Meta-Harness](https://arxiv.org/abs/2603.28052) 同样从执行反馈修订 harness。可复用的设计是为每类错误维护独立指标，在相同调用预算下比较综合分选优和 Pareto 选优，并用冻结保留集逐项验证回退。
