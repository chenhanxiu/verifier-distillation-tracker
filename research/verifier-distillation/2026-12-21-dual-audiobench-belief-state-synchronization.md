# DUAL-AudioBench: Closed-Loop Evaluation of Belief-State Synchronization in Audio-Conditioned Voice Agents

- 收录方向：长期主线 3｜Personal/Mobile 等长程 Agent benchmark
- 作者：Seungho Lee、Aayush Singh、Arjun Bahuguna
- 首次可核实的论文公开公告：2026-12-21（[arXiv 当日新公告](https://arxiv.org/list/cs.AI/new)；v1 元数据提交日期 2026-12-16，两者不混同；未发现更早的公开全文）
- 版本日期：2026-12-16（arXiv v1）
- arXiv ID：2612.30797；DOI：[10.48550/arXiv.2612.30797](https://doi.org/10.48550/arXiv.2612.30797)
- 原始论文：[摘要](https://arxiv.org/abs/2612.30797) · [全文 v1](https://arxiv.org/html/2612.30797v1)
- 代码/数据：[基准、轨迹、生成和评分代码](https://github.com/seun829/DUAL-AudioBench)

## 一句话结论

对同一对话改变早期关键事实、保持后续文字一致，能够隔离长对话 Agent 的状态推断错误与行动选择错误。

## 真正新增的内容

从只评分最终动作转为同时评分隐藏状态概率、跨间隔信念更新和最终动作；设计成反事实配对、oracle state 对照。

## 核心方法（原文）

14 个领域模板 × 三种线索距离 × 两种因果分支，84 场景/42 对；早期事实改变隐藏状态，后续音频和选项匹配。turn-based 音频 replay，状态转移器依据实际动作和时延更新环境；三个概率 checkpoint，评分动作、真实状态概率变动和 stale mass；使用基于实际轨迹的常数动作/位置 baseline。eSpeak-NG 本地可重现音频。

## 关键实验结果（原文）

3 个音频模型、4,368 条轨迹。正常 audio replay：不一致线索分支动作准确率 39.3–60.7%，一致线索分支 4.8–33.3%；明确提供已经实现的真实状态后，一致分支 44.0–78.6%。部分模型即使拿到状态仍不强于常数策略。

## 证据质量与局限

合成场景、固定菜单和 TTS replay，非开放互聊/实时真实用户；三模型且不同能力与条件，不能直接外推真实通话。scenario 模板由模型起草并筛选。

## 最接近的相关工作

现有 spoken dialogue/voice agent 端点 benchmark、状态追踪评测；本研究区别在匹配因果分支和显式 oracle。

## 可复用设计 / 可验证的下一步（分析建议，非原文结论）

构建仅改变早轮关键事实的同任务成对会话，分别给末轮、完整对话、显式真值状态；报告状态恢复与最终判断的分类召回及双分支均判断对的比例。
