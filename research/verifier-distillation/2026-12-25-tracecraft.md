# TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments

- 作者：Zeng, Xingshan；Xue, Haiwei；Fu, Jinbin；Li, Dingsheng；Feng, Lideng；Xiao, Peng；Lin, Zisen；Duan, Yanjie；Jiang, Xin
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.40269](https://arxiv.org/abs/2612.40269)
- 代码/项目/数据：[https://gitcode.com/Ascend-SACT/Agentic-PostTraining/tree/main/DataEngineering/DataGen_Framework](https://gitcode.com/Ascend-SACT/Agentic-PostTraining/tree/main/DataEngineering/DataGen_Framework)
- 补充资源：[https://huggingface.co/datasets/XXHStudyHard/EnvScaler-SFT-Traj-9K](https://huggingface.co/datasets/XXHStudyHard/EnvScaler-SFT-Traj-9K)
- 补充资源：[https://huggingface.co/datasets/LARK-Lab/EnvFactory-SFT-DeepSeekV4Flash-OpenAI](https://huggingface.co/datasets/LARK-Lab/EnvFactory-SFT-DeepSeekV4Flash-OpenAI)
- 收录方向：主线 3｜长程 Personal / Mobile / Web Agent benchmark

## 一句话结论

提供从可执行环境、任务规格到自适应用户与多层验真的轨迹生成管线，可借鉴于交互 benchmark 构建。

## 新增内容与核心方法

接入 EnvScaler、EnvFactory、τ 类 airline/retail 与 banking 等环境；初始状态、任务和通过条件可复现，可交换求解 Agent 与用户模拟器；规则、模型判分和状态不变量共同筛验有效轨迹。

## 原文实验结果

报告保留 8763/9619 条轨迹及 94556/113983 个轮次，后训练在四个基准上显示增益。

## 证据质量与局限

重点是训练数据而非独立 benchmark；各数据源不平衡，部分银行任务上下文超 16k，评测重复次数较少。保留率不等价于 verifier 的精确率。

## 最接近的相关工作

τ²-bench、AppWorld；贡献是统一可执行状态与轨迹验证组件。

## 可验证的下一步（分析建议，非论文原文结论）

生成任务时保存状态初始化、可检查通过条件和用户模拟脚本；人工抽审被接受与拒绝的轨迹，并用与生成器独立的保留任务测试。
