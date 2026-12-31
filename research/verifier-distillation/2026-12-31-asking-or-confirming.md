# Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions

- 作者：Chen, Zihan；Zhu, Di；Li, Zixuan；Zheng, Lei Nico
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.49042 （arXiv:2612.49042v1）
- 公开代码/数据：https://github.com/ZihanChen1995/asking-or-confirming
- 收录方向：主线 3：用户仿真 benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

模拟用户偏向 Agent 的首选答案，主要因为模型几乎不退出候选菜单。

## 新增内容与核心方法（原文）

观察 SWE-chat 与 Agent Arena 两类公开交互日志中的澄清问题，区分选菜单、自由输入、无回复及首项；比较同题真人与三种 Claude 模拟用户，并评估概率预测。

## 可核实实验结果（原文报告）

逾3000人、21289问题；开发者首项59%，一般用户33%；采样中的真实菜单退出率17%/34%，模拟≤4%。按不同答案概率跳过最低四分之一的问题仍保留开发者91%、一般用户85%的非同答案。

## 证据质量与局限

公开日志有选择偏差，样本不是所有用户；三个模拟模型，同题观察不能证明界面干预因果；多问题的联动需独立验证。

## 最接近的公开相关方向

SWE-chat、Agent Arena、LLM user simulation；补足菜单外行为和无响应。

## 可复用设计或下一步实验（分析建议，并非论文结论）

用户仿真拆为先判断是否接受菜单、再选项/自由答，按角色标定；同时报首项规则、固定答率两个无模型 baseline。
