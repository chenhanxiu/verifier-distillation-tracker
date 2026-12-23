# DuplexCUA-Bench: Benchmarking Full-Duplex Voice Agents for Computer Use

- 作者：Jingduo Pan, Kaidi Yang, Junfang Wang, Xinxin Song, Yinan Shi, Xiangyu Wang, Yawei Jueluo, Yuxiao Cheng, Zhao Yang
- 首次公开日期（arXiv 公告日）：2026-12-22；未另行证实更早的独立公开版本。
- arXiv 投稿/版本日期：19 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.32416](https://arxiv.org/abs/2612.32416) · [全文](https://arxiv.org/html/2612.32416v1) · [DOI](https://doi.org/10.48550/arXiv.2612.32416)
- 代码/数据：项目：https://lab.cybopal.com/full-duplex-cua-bench
- 收录方向：主线 3 — Personal/Mobile/长程交互 Agent benchmark

## 一句话结论

计算机使用 Agent 的语音停止与真实操作停止是不同的能力，因此应同时检查交互反应与环境状态。

## 真正新增的内容与核心方法（原文）

以 15 个 Web 应用及 14 个 macOS 原生应用构造任务；Web 每种语言（中英）421 项，Mac 英文 274 项。录制/合成用户语音，按 UI 操作或时序播放，覆盖基线、口语犹豫、目标变化、同目标补充、旁人对话/背景声音、停止等六类 14 种扰动；程序化检查终态和任务成功、调整、响应、选择性、自主性。

## 关键实验结果与验证口径（原文）

GPT-Realtime2.1 与 GPT-Live1.1 停止说话的中位延迟 .61/.63 秒，但真实停止执行率 86.7% 对 13.3%。旁人对话时继续执行在实例子集中可只有 1/20，而 Gemini4Live 为 10/19；专用 Skydive 子集为 462/589（78.4%），不直接横比。

## 证据质量与局限

语音与环境脚本提高了复现性，但不同接口、子集的可比性有限；真人实际交互复杂度更高，停止延迟也不等于用户总体满意度。

## 最接近的相关工作

OSWorld、WebArena、VoiceBench；增量是将中途动态话语与 GUI 执行、独立状态评估相连。

## 可复用设计 / 验证下一步（分析建议）

构建变更意图/闲话/停止的成对轨迹，分别验收语音响应、下一工具动作、最终状态和误中断率；独立于全局完成率。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
