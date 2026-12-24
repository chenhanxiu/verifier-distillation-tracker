# Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate

- 收录方向：评测驱动的 Agent 递归自我改进
- 作者：Chen, Guanxu；Lin, Qihao；Yang, Jingyi；Lu, Xiaoya；Hu, Xuhao；Zhang, Bo；Hu, Xia；Shi, Zhuan；Shao, Jing
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.39353
- DOI：https://doi.org/10.48550/arXiv.2612.39353
- 项目、代码或数据：https://github.com/biuboomc/Multivac-RSI

## 一句话结论

统一的循环与环境接口允许 Agent 修改改进策略本身，并用隔离测试衡量部分场景中的真实收益。

## 核心方法与新增内容

Unified Loop 支持嵌套改写搜索流程，Unified Gate 把环境访问和评测入口独立出来。将求解器和评测器放在互相交接冻结工件的子运行中，可在相同优化预算下比较共同演进与静态评分。

## 原文实证

论文 §3–4 的共同演进案例中，同为 12 次尝试，未见实例上的归一化分数为 0.93，静态对照为 0.86。RoboCasa365 用与训练隔离的验证和保留测试集。

## 证据质量与局限

不同实验同时涉及不同模型、环境和策略。OSWorld 的 0% 到 20% 来自开发子集。共演进案例的留出增益需在更多任务上复现。

## 相关工作

CoEvoBench、HarnessDev 分别考察求解与评测共演进、脚手架迭代。

## 可验证的下一步

给每次修复保留固定预算的静态评分对照，冻结候选后在独立任务族做最终验收。
