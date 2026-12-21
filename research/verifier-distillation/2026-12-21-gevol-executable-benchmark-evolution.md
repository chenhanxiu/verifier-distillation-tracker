# GEvol: Graph-Guided Benchmark Evolution for Terminal Agents

- 收录方向：长期主线 4｜职业/专业工作场景 benchmark
- 作者：Zhenbang Du、Kejing Xia、Junyu Zhang、Shenglong Yao、Zhiyi Shi、Zhiwei Zheng、Jun Luo、Xiangchi Yuan、Dachuan Shi、Qirui Jin、Wenke Lee
- 首次可核实的论文公开公告：2026-12-21（[arXiv 当日新公告](https://arxiv.org/list/cs.AI/new)；v1 元数据提交日期 2026-12-18，两者不混同；未发现更早的公开全文）
- 版本日期：2026-12-18（arXiv v1）
- arXiv ID：2612.29820；DOI：[10.48550/arXiv.2612.29820](https://doi.org/10.48550/arXiv.2612.29820)
- 原始论文：[摘要](https://arxiv.org/abs/2612.29820) · [全文 v1](https://arxiv.org/html/2612.29820v1)
- 代码/数据：[项目页](https://zhenbangdu.github.io/gevol/)；未确认代码独立开放。

## 一句话结论

基于真实终端任务依赖图组合新增约束，维护指令、环境和 verifier 一致，并用独立试做反馈区分难度与不可执行。

## 真正新增的内容

不是改写 prompt 增加表面要求，而从公开任务材料提取资源、操作、状态与目标依赖图，追踪修改影响，优先共享依赖的可执行变换。

## 核心方法（原文）

抽取并核验图中对象来源，使用变换库生成依赖耦合编辑，编译成任务指令/环境变化/新增可执行 checks；独立 constructor 需同时通过原始和新增检查，另一个反馈 Agent 试做以指导进一步 refinement。原任务目标与 verifier 不变。

## 关键实验结果（原文）

Terminal-Bench 1.0，59/80 有效演进（73.8%），GPT-6 Luna 成功 52.08%→39.58%；Haiku 和 GLM 各降 22.50 pp。2.1 中演进覆盖 85.4%，Haiku 70.04→34.46%，GLM 52.81→20.60%（表1、2，三次运行均值）。比三类任务演进 baseline 更难。

## 证据质量与局限

任务成功下降不单独证明专业代表性或评分完备；只在两版 Terminal-Bench、固定变换库，候选依赖可能提取错误。文章有任务生成闭环，未训练更新被测 Agent，故归于职业任务 benchmark 而非完整 Agent RSI。

## 最接近的相关工作

Terminal-Bench、Evol-Instruct、SETA-Evol、Envs-FORGE。

## 可复用设计 / 可验证的下一步（分析建议，非原文结论）

基于职业工作流依赖图增加多约束任务；要求独立 constructor 找到合法解，并对新增约束、原检查及不合法负控逐个测试；固定未参与改进的 Agent 和原始任务保留集衡量难度和有效性。
