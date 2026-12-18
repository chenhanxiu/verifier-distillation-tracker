# Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling

- 收录方向：4｜职业/专业工作场景 benchmark
- 作者：Shihao Xu, Mingcong Zuo, Xinying Zhang, Zhenlin Zhang, Jiani Cheng, Wenbo Wang, Weiling Chen, Yuqi Zhang, Yuting Yan, Jingwen Jin, Haiyang Geng, Dongjie Tao, Minghao Wang
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 15:38:24 UTC（arXiv submission history）
- arXiv ID：2612.28948；DOI：10.48550/arXiv.2612.28948
- 原始论文：https://arxiv.org/abs/2612.28948（v1：https://arxiv.org/abs/2612.28948v1）
- 代码/数据：https://github.com/Lingxi-mental-health/Omni-PsyBench（论文给出；本次网页未能打开）
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
多会话专业咨询不能只测当轮答复；分阶段门控和持续用户状态可检查长期目标与专业技巧。

## 真正新增的内容与核心方法
中文 CBT 模拟来访者 500 个 profile（400 训练、100 评测，临床来源与工作女性主诉均衡），跨会话保留记忆和情绪/认知状态；三阶段监督门控，最多 12 次 session，单次 counselor 45 轮预算。以临床量表、目标/来访者状态、安全性多维评测，比较多自动 judge 与专家校准。文本及语音两轨。

## 原文实验结果
论文评估 22 个文本模型、11 个语音系统：前沿模型共情高但 CBT 技巧相对低，原生语音端到端不及级联；不同 judge 分开报告。

## 证据质量与局限
模拟人并非真实患者，评价量表原本为人工观察使用，judge 人工校准不完整；语音对比同时改变交互协议，不证明具体治疗能力或真实疗效。

## 最接近的相关工作
近邻：PsychEval、TherapyGym、MindEval2；改进为阶段监督、跨 session 隐状态和原生语音轨。

## 可验证的下一步（分析建议，不是原文结论）
非医疗的长程客服/顾问评测中借鉴持久用户状态、阶段完成与双 judge；人工校准关键失败类，并单列流程目标是否真正完成。
