# ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?

- 作者：Deyao Hong, Yixuan Shi, Yuchun Chen, Jiayi Jiang, Chengxing Xie, Wenyi Li, Zheng Jiang, Erle Zhu, Junxiao Yang, Bo Zhang, Mingyu Su, Mingju Gao, Yizhe Chi, Xiangyang Wang, Youjie Zheng, Kaicheng Yang, Tianwei Luo, Xinyu Liu, Hengchang Liu, Junhao Wang, Yuchen Fan, Bingxiang He, Cheng Qian, Shulin Tian, Sitian Tu, Haonian Ji, Huichi Zhou, Mengyue Yang, Lingrui Mei, Huaxiu Yao, Kaisen Yang, Calvin Xiao, Huan-ang Gao
- 首次公开日期（arXiv 公告日）：2026-12-22；未另行证实更早的独立公开版本。
- arXiv 投稿/版本日期：21 Dec 2026；本次核对 v1。
- 原文：[arXiv:2612.33947](https://arxiv.org/abs/2612.33947) · [全文](https://arxiv.org/html/2612.33947v1) · [DOI](https://doi.org/10.48550/arXiv.2612.33947)
- 代码/数据：https://github.com/Einsia/ProgramBench-Pro ；项目：https://lab.einsia.ai/programbench-pro/
- 收录方向：主线 4 — 职业/专业工作场景 benchmark

## 一句话结论

真实 GUI 复刻研发任务需要从用户操作反推规格，再以多次检查点独立验收而非只看页面。

## 真正新增的内容与核心方法（原文）

37 个应用、五类（全栈/前端 Web、桌面文档/媒体、TUI），以黑盒探索原应用替代读规格、源码及隐藏测试；八小时预算。按照用户交互 episode 的多个检查点验收，用 Agent 前端验证器和确定性后端检查。

## 关键实验结果与验证口径（原文）

21 个配置、11 个模型，最佳 69.1，七个最佳配置不足 35（原文指标）；模型常漏掉功能变体。开放源码/轨迹未必完整覆盖所有可行操作。

## 证据质量与局限

应用复刻是特定软件职业任务，不代表所有研发；前端 Judge 本身可能误判，固定检查点会漏未覆盖路径；资源/预算需对齐。

## 最接近的相关工作

ProgramBench、SWE-bench、GUI agent 评测；增量是黑盒规格发现+交互/后端多检查点。

## 可复用设计 / 验证下一步（分析建议）

借鉴并行探索、重建、差分验证；对同类操作的参数变体及多条合法路径独立采样，报告界面、状态及业务功能的一致性。

本文为对公开论文的阅读笔记；建议未由作者直接验证，不等同于论文结论。
