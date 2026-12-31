# Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation

- 作者：Singh, Anikait；Finn, Chelsea；Kumar, Aviral；Munos, Rémi
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.49083 （arXiv:2612.49083v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：主线 2：生成式 Verifier
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

开放任务可以在部署时从少量反馈推断 rubric，并验证其对未见候选的排序性。

## 新增内容与核心方法（原文）

rubric generator 根据 support set 生成评价条件，LLM judge 输出标量及逐条件反馈；在 branched rollouts 上联合 RL 训练，使新 rubric 对 held-out trajectories 的排序与 oracle reward 一致；候选扩增减轻分布偏差。

## 可核实实验结果（原文报告）

Human-LM Amazon Reviews 与 data curation 两域；分数和 oracle 的 Spearman 0.42、0.67，review 扩增后 0.63。k=32 分别获得 oracle headroom 的30%、75%，扩增后 review 42%。

## 证据质量与局限

两个域和特殊 oracle，非通用开放任务；policy 优化可离开 support 分布导致 reward 失真；headroom 是归一化差距而非通过率。

## 最接近的公开相关方向

Human-LM、parametric reward model、self-refine、evolutionary search；独特处为测试期目标发现而非假定已知 reward。

## 可复用设计或下一步实验（分析建议，并非论文结论）

对同一未见任务给少量环境反馈，独立留出多条不同合法路径和失败轨迹，比较专家 rubric、生成 rubric 的排序、一致性和拒判。
