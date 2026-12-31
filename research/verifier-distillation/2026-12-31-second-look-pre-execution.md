# When a Second Look Helps Tool-Using Agents: Timing and Information in Pre-Execution Checks

- 作者：Liu, Yiming；Zhang, Ziyue；Zhou, Kepeng；Yu, Xin；Pan, Chongle；Cao, Jie
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.48948 （arXiv:2612.48948v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

前置复核要在首错前且展示可用于纠正的信息，单纯发现错误不足以修复。

## 新增内容与核心方法（原文）

5个开源模型，在 BFCL、τ-bench 随机化复核时机、比较匹配错误状态下不同提示；区分会被环境拒绝与错误但可执行调用，构造可在线使用的复核策略。

## 可核实实验结果（原文报告）

BFCL 错调用处只复看 +3 pp，替换正确调用 +39 pp；提前显示拒绝原因有益，错误但可执行的调用没有跨模型稳定有效 cue。Qwen3-8B 18.1→39.3%，迁移 ToolSandbox 和 τ²-bench 两域改善。

## 证据质量与局限

正确替换是 oracle 对照，不可部署；零售域收益不可靠，模型及 tool API 分布有限。

## 最接近的公开相关方向

tool validation、pre-execution checks、错误定位。

## 可复用设计或下一步实验（分析建议，并非论文结论）

随机将独立复核放首错前与后，控制相同信息量；对已知首错做 oracle 替换，比较后任务的条件成功和剩余独立错误。
