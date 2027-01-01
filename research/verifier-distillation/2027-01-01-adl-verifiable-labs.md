# Verifiable autonomous experimentation across virtual and physical laboratories

- 作者：Lin, Weiyi；Sun, Kewei；Meng, Zenan；Chen, Qingteng；Pan, Ding；Li, Jiaxin；Chen, Ruodan；Wu, Yun；Guan, Jian；Tu, Jianhong；Huo, Chengfu；Wei, Hu
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50691 （arXiv:2612.50691v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：主线4：职业 benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

共享的模拟/实物实验接口可把科学任务验收基于仪器原始测量，而非自报完成。

## 新增内容与核心方法（原文）

Agent-Driven Lab 统一 ULP 仪器交互、LabKernel及隔离环境；隐真值和评分 rubric 位于 evaluator，完整记录仪器 readings/action logs。60题覆盖生化材料物理，分 predefined workflow、迭代探索、跨设备等层级；另模拟—实物—校准—实物案例。

## 可核实结果（原文报告）

6模型在5个长程跨设备题均无得分；Qwen3.8-27B在64模拟任务训练后16留出单仪器题平均分+35.9%（相对），11个未训练仪器类别任务中7个提升。蛋白测定第一次实物失败，重新校准 simulator 后第二次成功。

## 证据质量与局限

实际实验仅两类工作流，有人协助转移和检查；L4主要物理仿真，多仪器 RL 泛化未证实。

## 最接近的公开相关工作

LAB-Bench、ChemBench、Terminal-Bench Science；新增共享协议、原始测量和双域校准。

## 可复用设计或下一步实验（分析建议，非论文结论）

把模拟环境和真实系统工具共享一套验收协议；独立记录误差来源并用真实结果校准，保留未见设备任务。
