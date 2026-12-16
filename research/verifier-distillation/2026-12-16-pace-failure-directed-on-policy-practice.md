# PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning

- 收录方向：Agent Evaluation 的递归自我改进（以执行反馈驱动训练）
- 作者　Hongyu Wang、Li Wang、Zhechen He、Haotian Zhou、Haoxuan Ma、Haoran Xu、Huiming Wang、Lei Lv、Feng Hong、Mengyu Zhou、Dexin Wang、Ruihui Li、Xiaoxi Jiang、Guanjun Jiang
- 首次公开　2026-12-16（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-14 UTC）
- 原始论文　[arXiv:2612.23090](https://arxiv.org/abs/2612.23090)
- 代码与数据　未核实到公开下载链接

## 一句话结论

根据完整轨迹中的错误归因安排局部练习，再回到完整任务验证，比只练完整任务或只回放最近失败更有效。

## 新增内容与核心方法

从完整执行中诊断错误，并按任务类型和错误类型建立失败前缀池。局部练习优先分配给近期错误发生率持续下降的类别，再按前缀策略漂移、近期复用频率和预测熵变化选样。当前策略同时产生局部和完整轨迹，以终态优势加上技能条件的在线自蒸馏信号更新参数。完整轨迹继续刷新失败统计。局部配额受限，降低训练只擅长从已知前缀继续的风险。

## 原文结果与证据边界

Qwen3-4B 在 ALFWorld 的 Seen 与 Unseen 合并成功率为 92.15%，同表 Skill-SD 为 84.85%。固定 learner、共享反馈和局部配额的分配实验中，PACE 为 92.70%，只用完整轨迹为 83.94%，只在最新失败上局部练习为 86.86%。作者用固定最终检查点从原任务起点测评，评估不携带训练时辅助，另报告未见 ALFWorld 任务。对照的辅助运算开销不同，误差归因及可重置环境也可能限制迁移。见原文表 1–3。

## 相关工作与可复用设计

[PivotRL](https://arxiv.org/abs/2607.03702) 同样利用关键失败位置做局部重试。PACE 提供的增量是按错误类别进展分配练习配额，并用完整轨迹刷新统计。可在相同训练预算下对比均匀抽样和按失败类型变化率抽样，再用未参与选样的整轨迹保留集逐类验证。对 verifier × OPD 的直接启发是将失败前缀选样作为独立变量，冻结 verifier 与验证集，辨别收益来自选样还是教师信号。
