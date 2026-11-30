# REE-BoN: Efficient Best-of-N Scoring via Depth-wise Retrieve-Rerank

- **作者**：Tianyi Li；Aditya A. Ramesh；Nacime Bouziani；Jens Lehmann；Stefanos Laskaridis
- **首次公开日期**：2026-11-27
- **版本日期**：2026-11-27（v1）
- **原始论文**：https://arxiv.org/abs/2611.37705
- **代码链接**：论文元数据未提供公开代码链接
- **发表信息**：EACL 2027 Findings

## 一句话结论

**论文原文结论**：REE-BoN 让 Reward Model 的浅层先筛候选、深层再重排，平均减少 41% 评分 FLOPs；20 个配置中 17 个的选择质量距全深度不超过 1%。

## 真正新增的内容

它不是蒸馏一个更小 RM，而是沿同一冻结 RM 的深度轴建立 retrieve-rerank：早退头承担高召回筛选，完整深度只处理短名单，并同时提供校准集优化与零校准版本。

## 核心方法

在冻结 backbone 的多个中间层训练轻量 exit head，使用 margin-weighted multi-response Bradley–Terry loss；在小校准集上联合选择过滤层和各层保留的候选数。统一默认配置跨 5 个 RM、2 个偏好集、2 个生成策略共 20 种组合测试。

## 关键实验结果

- 默认配置平均减少 **41% Reward Model 评分 FLOPs**。
- 20 个配置中 **17 个**的选择质量相对全深度损失不超过 **1%**；质量按 random 与 oracle 之间归一化。
- 把节省预算用于增加候选数时，matched-budget 选择质量反而提高。
- **论文原文**：同时给出无需校准集的替代方案，但公开摘要未量化其单独差距。

## 证据质量与局限

跨 RM、偏好数据与策略的 20 配置覆盖较好，且报告统一默认设置，降低逐配置调参嫌疑。局限是目标为 Best-of-N 静态选择；浅层过滤的 rare-but-good 丢失率、分布外校准、长轨迹步骤相关误差和 adversarial gaming 仍需单独测试。

## 最接近的相关工作

Best-of-N、Bradley–Terry Reward Model、early exit、cascade/routing、轻量 verifier、selective prediction。

## 如何复用或推进 LLM-as-a-Verifier

把浅层头视为低成本“召回 verifier”，只淘汰有强证据的明显失败；深层 generative verifier 处理边界样本并产出 critique。保留每层分数分布和淘汰原因，可进一步蒸馏为分层 student verifier。

## 对 Agent verifier × OPD 实验路线的具体影响

- **分析推断—score-level OPD**：浅层分数只用于路由和权重上限，深层/环境真值才允许决定更新方向。
- **分析推断—A/B/T 与序数分布**：浅层 margin 小或层间排序翻转时输出 T 并升级深层；不要强制早退 A/B。
- **分析推断—高熵探索**：为低频、高不确定分支设置保留配额，审计 shallow filter 的 rare-but-good false negative。
- **分析推断—程序真值门控**：硬失败可在最前级直接剔除，硬成功不得因浅层风格偏置被淘汰。
- **分析推断—sealed eval**：用冻结校准外任务报告全深度一致率、终局成功率和按轨迹深度分层的漏选率，防止 cascade 与训练策略共适应。
