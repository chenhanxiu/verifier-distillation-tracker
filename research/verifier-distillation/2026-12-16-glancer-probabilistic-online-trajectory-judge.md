# Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents

- 收录方向：生成式或概率 Verifier（轨迹过程验证）
- 作者　Xudong Li、Wenqi Guo、Yingxiang Xu、Xueyuan Wei、Kaiwen Song、Xijie Yang、Junting Dong、Haoyu Guo、Chunhua Shen、Mulin Yu、Tao Lu
- 首次公开　2026-12-16（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-15 UTC）
- 原始论文　[arXiv:2612.24607](https://arxiv.org/abs/2612.24607)
- 代码与数据　[项目页](https://jackie-li-0228.github.io/glancer-page/) · [论文列出的代码与模型](https://github.com/Jackie-Li-0228/Glancer)

## 一句话结论

同一个轻量概率 Judge 可以从短视觉轨迹判定子任务完成和执行异常，并以较低时延触发闭环复核。

## 新增内容与核心方法

Glancer 接收截至当前的短 RGB 帧窗和子任务信息，经一次前向取选项概率，分别支持二元完成或异常判定。完成样本配对使用同段轨迹的中点和终点。异常负样本取同策略、同任务与相近时间的成功执行窗，强化时序差异并降低画面捷径。训练混入通用视觉及文本判断数据。验证跨未见机器人／任务、真实机器人轨迹和实际闭环控制。

## 原文结果与证据边界

单 GPU 每次检查 29.0 ms。173 条真实机器人轨迹中，以固定 0.95 阈值命中 24/27 个严重失败。论文还报告动态操作闭环任务的成功率为 82%，周期性调用前沿模型的对照为 0%。观察来自指定设备、动作任务和采样设置。概率阈值具有该试验条件下的可核实结果，不能由此推出全域概率已校准。见 §2、§4 及附录。

## 相关工作与可复用设计

[Robotic Reward-R1](https://arxiv.org/abs/2612.19314) 从视频轨迹产生五档进展。Glancer 面向在线二元决策，并用匹配时间窗作为困难负样本。可对固定轨迹按失败出现前后配对，同时测 Brier 分数、固定阈值的召回与误报，以及决定提前量。
