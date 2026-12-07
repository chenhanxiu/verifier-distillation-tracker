# Where Sight Ends, Silence Begins: CLEG, an Evidence-Sufficiency Discriminator for Vision-Language Models

- 收录方向：长期主线
- 作者：Yuxuan Hu、Haojian Liang、Hao Wang、Xinyi Liu、Zijun Zhou、Shaohua Wang
- 首次可核实公开：2026-12-07（arXiv 首次公告，北京时间）
- 版本：arXiv v1；版本提交日期：2026-12-04 UTC
- 原始论文 / Canonical URL：[arXiv:2612.07039](https://arxiv.org/abs/2612.07039)
- DOI：10.48550/arXiv.2612.07039
- 代码：未核实到作者公开代码链接。

## 一句话结论

先判断证据是否足以支持结论，再由固定回答模型作答；可以把看得更多的 teacher 蒸馏为受限输入下的证据充分性门，而不把它当通用正确性评分。

## 真正新增的内容（原文）

把证据可见性单列，不让 verifier 用“证据不足”覆盖为相反事实；以单向门将原 YES/NO 降为 UNKNOWN，不凭空提升 UNKNOWN。

## 核心方法（原文）

通过主张局部区域及周边多环可见性建模；有前后观测和地图等额外证据的 teacher 指导只见事件后数据的 student，固定回答器只接收门控决定。

## 关键实验结果（原文）

原文 SpaceNet-8 Germany：清晰情形保留 99.13%，证据不足提交比例 3.95%。xBD-SoCal 在 80% 覆盖时，已回答样本错误率 7.74%→4.39%；balanced accuracy，teacher 95.75%、student 95.24%。指标对应论文规定的图像任务。

## 证据质量与局限

有特权 teacher 与固定上游模型的对照；数据是灾害遥感，判定依赖可见性和数据构造。不能视为复杂工具轨迹中的证据可达性或真实可回答性证明。

## 最接近的相关工作

EVICT 的反事实证据移除、HALP、[Seen but Overruled](https://arxiv.org/abs/2612.03224)；本工作可迁移的是证据充分性变量及单向门，而非图像空间表征。

## 如何复用或推进 LLM-as-a-Verifier（分析建议）

以真实工具返回和可追溯的证据跨度独立标注“足够/不足”；隐藏或缺失关键工具观测，检查 verifier 是否降为不可判、不改判为对手赢。

## 对 Agent verifier × OPD 实验路线的具体影响（分析建议）

score-level 蒸馏用独立 sufficiency head；将 evidence-unknown 与 A/B/T 真平局拆开，序数评分在真值可核实时才作强监督。Student critique 同时记录所引用证据和缺口；高熵缺证据分叉优先保留查证动作。sealed eval 封存工具故障机制和未见任务，报告覆盖—风险、已回答错误率，以及不必要拒判。
