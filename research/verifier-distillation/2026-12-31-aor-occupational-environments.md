# AoR: Always-on Real-world Environments from Everyday Occupational Workflows

- 作者：Wang, Xukai；Li, Xueyi；Miao, Changtao；Zhang, Zitian；Chen, Ke；Song, Tianle；Pang, Yang；Li, Wenjie；Cai, Jiansheng；Sun, Yang；Wu, Yin；Li, Zeyun；Zhai, Xiaoxue；Wang, Lihong；Gu, Yinbo；Deng, Zun；Zhang, Bo；Li, Zhe；Yan, Ying
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.47814 （arXiv:2612.47814v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：主线 4：职业 benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

用真实跨岗位交接、共享状态和实际验收信号重建可复位工作环境。

## 新增内容与核心方法（原文）

AoR-Badge/AoR-Probe 双通道采集经授权的语言协作和软件操作，脱敏后 WEG 串联角色交接；AoR-Sim 重建共享业务状态；Tri-source rubric 融合系统约束、专业规范、已接受/退回交付物。

## 可核实实验结果（原文报告）

AoR-MedEval 医疗任务评估：五参考模型得分49.16–81.17，严格端到端成功5.26–42.11%。Qwen3.6-27B 经 AoR 轨迹 SFT 得分51.43→64.21、严格通过10.53→57.89%；表3检索、判断、系统操作、交付分阶段展示后段流失。

## 证据质量与局限

初步实证集中医疗流程；其他职业示例不等于大规模验证，真实环境的隐私许可、模拟保真与外部复现需要单独核实。

## 最接近的公开相关方向

OpenCUA、CoreCraft、EnvScaler、AWM、WorkForge；新增从前线岗位活动/跨角色验收反推环境与 rubric。

## 可复用设计或下一步实验（分析建议，并非论文结论）

按角色交接图采样真实工作流，将阶段状态和交付验收明确区分；同一前序事件进行重置/反事实对照，分别记录条件成功和整体完成。
