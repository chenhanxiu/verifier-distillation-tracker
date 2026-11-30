# A Preregistered Replication of TreeOPSD on Qwen3-4B

- **作者**：Stephen J. Ronan MD
- **首次公开日期**：2026-11-25
- **版本日期**：2026-11-25（v1）
- **原始论文**：https://arxiv.org/abs/2611.35156
- **代码、预注册与结果包**：https://github.com/sjronan/treeopsd-replication

## 一句话结论

**论文原文结论**：TreeOPSD 相对未裁剪 TreePO 的预注册复现实验达到效果门槛，但相对普通 ratio clipping 的优势几乎消失，因此没有通过机制性复现。

## 真正新增的内容

论文不是再报一个 TreeOPSD 正结果，而是预先固定指标、阈值和对照，在 Qwen3-4B-Thinking-2507 上训练 HotpotQA 搜索 Agent，并在 BrowseComp-Plus 上测迁移；它把“有限 posterior target 是否真的带来增益”和“控制组是否因未裁剪而失稳”分开检验。

## 核心方法

复现 TreeOPSD 的树式 on-policy self-distillation，并同时比较未裁剪 TreePO 与普通 ratio-clipped TreePO。作者报告 pooled question bootstrap、3 个随机种子、posterior 项对每次更新 target 的实际改变量、4 倍剂量压力测试，以及生成 token 与训练 token 成本。

## 关键实验结果

- 相对未裁剪 TreePO，多跳 QA 平均 EM 差为 **+3.76 [2.81, 4.76]**，BC+ 为 **+3.45 [2.17, 4.78]**，达到预注册效果门槛。
- posterior 项对 target 的中位改变量仅 **1.05%**，低于预注册的 2% 非活跃线；3 个种子的区间均含 0，最大贡献来自一个开始失稳的控制种子。
- 相对普通 ratio clipping，BC+ 为 **+0.08 [-1.24, 1.41]**，QA 为 **+1.98 [1.03, 2.94]**，且逐种子优势递减。
- 4 倍剂量下未裁剪控制组两次均训练失败；树采样生成 token 为 GRPO 的 1.03 倍，但训练 token 为 1.48 倍。最佳 checkpoint 选择会把差距压向 0。

## 证据质量与局限

**论文原文**：证据强项是预注册、公开代码与结果包、增加合理对照、报告区间和成本；局限是单一 4B 模型、n=3 种子、一个训练域与一个迁移集，且实现未使用原论文的 unique-turn reconstruction。该结果只否定本设置中有限 posterior target 相对普通 clipping 的额外收益，不等于否定所有有界比率或 TreeOPSD 变体。

## 最接近的相关工作

TreeOPSD（arXiv:2610.23181）、TreePO、GSPO、GRPO，以及面向搜索轨迹的 on-policy self-distillation。

## 如何复用或推进 LLM-as-a-Verifier

把 verifier 蒸馏的“名义损失”改为可测的更新剂量：记录每次更新中 verifier/posterior 项实际改变 target 的比例，并设置非活跃阈值；同时把普通 clipping、未裁剪控制和相同树 backup 纳入最小对照集。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—score-level OPD**：主实验应以 ratio-clipped TreePO/OPD 为基线，而不能只和容易失稳的未裁剪控制比较。
- **分析推断—A/B/T 与序数分布**：若蒸馏项对 target 的实际改变量低于预注册阈值，应标记为 T/机制未激活，而不是把小幅胜率差解释成 verifier 成功。
- **分析推断—高熵分叉**：同时报告生成 token、训练 token 和分支利用率，防止“树搜索成本近似 GRPO”的结论只覆盖采样成本。
- **分析推断—sealed eval**：锁定 checkpoint 规则、迁移集与置信区间；最佳 checkpoint 选择应只作敏感性分析，避免 evaluator/选择规则共适应。
