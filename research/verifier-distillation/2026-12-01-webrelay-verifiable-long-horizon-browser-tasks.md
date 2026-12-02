# WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents

- **作者**：Chenting Xu、Chuang Peng、Zilin Guo、Qiang Lin、Yichen Liu、Tiankuo Yao、Mingqian Li、Zheng Ma、Zehuan Wu、Lewei Lu、Dan Xu
- **首次公开日期**：2026-12-01
- **版本日期**：2026-12-01（v1）
- **原始论文**：https://arxiv.org/abs/2612.02298
- **DOI**：https://doi.org/10.48550/arXiv.2612.02298
- **代码**：截至本次检查未发现公开代码链接

## 一句话结论

WebRelay 先冻结跨站路线、交付物和可从轨迹检查的要求，再生成表述；在 100 个 live-web 长任务上，answer-only grading 高估 18–33 个百分点，而 733 条经 grounding gate 验证的轨迹可把 27B 模型严格成功率从 14.7% 提到 57.3%。

## 真正新增的内容

**论文原文结论**：任务生成先定可验证计划、后填实体和语言，可避免看似自然但无法可靠验真的长任务；BrowseHarness 同时服务执行、训练和多层评价，并过滤 teacher 轨迹中的隐蔽捷径。

**分析推断**：这是 Agent verifier × OPD 的端到端数据工程模板：先定义 hard obligations，再让 soft verifier 评价过程，最后只蒸馏通过 grounding gate 的轨迹。

## 核心方法

1. 在 517 个站点的 typed information-flow graph 上锁定跨站路线、交付物和 trajectory-checkable requirements。
2. 之后才由 LLM 选择实体并生成自然语言目标，共得到 3,549 个任务。
3. LH-LiveWeb 选取 100 个经人工审计、覆盖 100 个 host 的 live-web 任务，答案键对页面漂移具有容忍度。
4. 从截图和轨迹同时评价 artifact、process、answer；grounding gate 排除依赖参数知识或隐蔽执行捷径的 teacher 轨迹。

## 关键实验结果

**论文原文**：7 个 frontier model 的 strict success 为 45.0%–70.0%，均值 56.7%；answer-only grading 高估 18–33 点。5 个模型跨 4 种 harness 的表现相差近 20 点。仅用 733 条 verified trajectories 微调 Qwen3.5-9B/27B，strict success 从 10.3%/14.7% 提至 35.0%/57.3%，并迁移到 3 个外部 web benchmark。

## 证据质量与局限

证据包含真实网页、多模型/多 harness、人工审计、多层评分和外部迁移，较强。局限是仅 100 个主评测任务，live-web 漂移增加复现难度；截图/轨迹 gate 仍可能漏掉语义层作弊，且微调收益不能分离数据质量与任务相似性。

## 最接近的相关工作

与可执行 Agent benchmark、ground-truth-as-code、trajectory verifier、verified trajectory SFT 和 browser-agent harness 研究接近。其独特处是 plan-first 任务合成、grounding gate 与训练/评价统一。

## 如何复用或推进 LLM-as-a-Verifier

把 artifact/process/answer 三层变成 verifier 的联合输出，并附可重放证据；hard checks 判定义务与状态，generative verifier 解释失败链，score head 只在 evidence coverage 合格时给序数分布。

## 对 Agent verifier × OPD 实验路线的具体影响

- **score-level OPD**：只在 verified on-policy 轨迹上蒸馏，并分别预测 artifact/process/answer 分数。
- **A/B/T 与序数分布**：同一分叉比较最终交付、过程证据和答案三维；缺证据时输出 T。
- **真值门控**：页面状态、截图、工具返回和交付物 schema 组成 hard gate，软 Judge 不得覆盖。
- **critique states**：让 student critique 指向具体截图/动作/未完成义务，修复后重放验证。
- **高熵探索**：在多条合法跨站路线间保留候选，仅剪掉违反硬约束或使用 covert shortcut 的分支。
- **sealed eval**：冻结隐藏站点、路线和 gate；分离模型、harness 与 evaluator，防止三者共同适配同一公开任务。