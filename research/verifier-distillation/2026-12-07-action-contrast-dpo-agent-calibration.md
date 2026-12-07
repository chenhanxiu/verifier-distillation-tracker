# Action-Contrast DPO: Agent Calibration with Competing Actions

- 收录方向：长期主线
- 作者：Yanlong Song、Xiaofei Zhou、Jizheng Ma、Yu Wang、Geyuan Zhang、Gaopeng Gou、Gang Xiong
- 首次可核实公开：2026-12-07（arXiv 首次公告，北京时间）
- 版本：arXiv v1；版本提交日期：2026-12-04 UTC
- 原始论文 / Canonical URL：[arXiv:2612.06988](https://arxiv.org/abs/2612.06988)
- DOI：10.48550/arXiv.2612.06988
- 代码：未核实到作者公开代码链接。

## 一句话结论

用模型自己实际遇到的相近竞争动作构造成对监督，能从固定决策状态迁移到 Agent 自己生成推理的端到端测试。

## 真正新增的内容（原文）

打分和训练单位是同一推理状态下的动作 JSON，并非整条轨迹；同时从难分叉和稳定锚点采样，避免只学极端犹豫状态。

## 核心方法（原文）

现有策略 rollout 上按 logprob 差、熵、置信分歧及分支/修复等信号挖掘候选。离线 teacher 看到答案等标注后评估具体动作 payload 与相对效用。对比仅到动作发出，随后以加权 step DPO 和 chosen NLL 锚定训练，低差距对权重较低。

## 关键实验结果（原文）

原文表 3 六数据集端到端整体 EM：AC-DPO .59、SFT .56、ReAct .54；EU 分别 .19、.14、.13。工具生产率 1.13，低于 ReAct 的 1.19。人工审核 300 对、282 对方向通过，13 对有 teacher 缺陷；缺陷可与通过并存。

## 证据质量与局限

离线 teacher 没有执行工具，语义奖金与动作成本有设计先验；主要比较局部路由及后续求解，不等价于可反复交互的超长轨迹，也未实测在轨持续刷新。

## 最接近的相关工作

DPO/Step-DPO、Toolformer、SMART；相对于固定工具使用模仿，本工作只对真正竞争动作局部学习。

## 如何复用或推进 LLM-as-a-Verifier（分析建议）

将同状态的两种工具调用、澄清或直接作答用等预算结算；学习独立 A/B/T 与序数效用头，保留无证据和真实等效两种情况，不强排。

## 对 Agent verifier × OPD 实验路线的具体影响（分析建议）

在固定 student rollout 和每轮刷新采样两组间比较 score-level 蒸馏。按动作对均衡负样本和高熵分叉，另设稳定锚点。对有可执行 oracle 的动作先双轨结算，单独保留 student critique 字段以审计错误理由。封存新工具与新任务；分别报告 EM、工具开销、澄清、拒答、胜率校准及副作用。
