# Cekura Bench: Benchmarking Realtime Voice Agents Under Cue-Anchored Perturbations

- 收录方向：长期主线｜长程 Agent benchmark
- 作者：Cekura Team（Dileep Chagam、Luis Ojeda Aguiar、Shashij Gupta）
- 首次可核实公开：2026-12-09（arXiv 当日新提交公告，北京时间）
- 版本：arXiv v1；版本日期：2026-12-07 21:49:13 UTC
- 原文 / Canonical URL：[arXiv:2612.12131](https://arxiv.org/abs/2612.12131)
- DOI：10.48550/arXiv.2612.12131
- 代码或数据：[发布页、测试用例、Agent 定义、录音、转录与分数](https://benchmarks.cekura.ai)

## 一句话结论

语音 Agent 能把对话说圆却写错工具字段；对话验收和可执行工具验真应共同决定成功。

## 真正新增的内容与核心方法（原文）

82 个门诊预约和 Medicare 受理场景，脚本用户执行实时音频多轮，对模拟后端工具调用作参数检查。干扰绑定到话术触发点而非绝对时间；同场景三次都经过会话 Judge、规则工具检查与基础设施校验才计 pass³；共有 2,952 通。

## 关键结果（原文）

三个配置预约 pass³ 为 80%–92%，在 Medicare 为 4%–9%。Medicare 实时配置的失败通话中，86% 被对话 Judge 接受而被工具检查拒绝；含脚本干扰的 468 通中 460 通实际触发。

## 证据质量与局限

固定脚本和 mock 后端使比较可复核，但只有两类流程；部分对话 Judge 使用生产反馈迭代，真实用户、噪声、API 与设备变化无法完整外推。

## 最接近的相关工作

[τ²-bench](https://arxiv.org/abs/2506.07982) 的共享状态与交互用户；Cekura 将同一原则扩到语音中断和可核对的字段写入。

## 可复用设计与下一步（分析建议）

将干扰绑定到语义节点（读回号码、修改目的地、确认提交），而非第 N 秒；一次统计 pass@1、pass³、Judge 通过但后端错写、恢复成功，抽真人复核分歧样本。
