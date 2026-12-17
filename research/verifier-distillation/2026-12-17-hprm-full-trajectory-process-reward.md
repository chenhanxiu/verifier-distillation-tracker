# Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents

- 收录方向：生成式或概率 Verifier（轨迹过程验证）
- 作者　Woogyeol Jin、Juyong Lee、Zhiyuan He、Yuqing Yang、Kimin Lee
- 首次公开　2026-12-17（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-15 UTC）
- 原始论文　[arXiv:2612.25436](https://arxiv.org/abs/2612.25436)
- 代码与数据　未核实到独立公开下载入口

## 一句话结论

当步级标签由完整轨迹标注时，让验证器同时读到动作前后证据，可以减少训练和标注的信息错配。

## 方法与新增

用修改的注意力掩码在一次前向中计算每个步骤的前缀和后续信息，再融合成三类过程标签的预测。标签由事后看到整条轨迹的标注器生成。比较因果 PRM、双向 BiPRM 和不同掩码消融，并将过程奖励接入多轮 Agent 强化学习。

## 原文证据与局限

三种评分骨干平均后，相对因果 PRM 的 macro-F1 在 ALFWorld、ScienceWorld、Endless-Terminal 分别提升 7.0、4.1、5.1 个百分点。Qwen3-1.7B 的单轨迹前向成本为 10.44 TFLOPs，BiPRM 为 19.69。作者另报告训练收益及过度优化下的鲁棒性。这里度量的是参考标签一致性与下游奖励作用，上述分数并不度量概率校准。后视证据天然延迟到轨迹结束。

## 相关工作与下一步

[BiPRM](https://arxiv.org/abs/2508.01682) 使用双向信息。本工作直接对齐后视标签，并把全轨迹步级评分合进一次前向。对 verifier × OPD，可固定同一批学生轨迹和标签，比较完整轨迹教师、仅前缀教师的逐类误差，再独立测在线前缀学生的拒判与终态收益。
