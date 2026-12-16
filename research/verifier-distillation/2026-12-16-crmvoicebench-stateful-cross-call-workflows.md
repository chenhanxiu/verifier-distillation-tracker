# CRMVoiceBench: Evaluating Dynamic Voice Agents for Stateful CRM Workflows

- 收录方向：Personal Agent 与 Mobile Agent 等长程任务评测（跨通话事务）
- 作者　Jielin Qiu、Zhepeng Cen、Wenting Zhao、Liangwei Yang、Flora Lan、Defu Cao、Guangchen Lan、Akshara Prabhakar、Roshan Ram、Cheng Qian、Heng Wang、Weizhi Zhang、Kaixuan Ji、Junming Yin、Honglu Zhou、Shelby Heinecke、Silvio Savarese、Huan Wang
- 首次公开　2026-12-16（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-15 UTC）
- 原始论文　[arXiv:2612.23753](https://arxiv.org/abs/2612.23753)
- 代码与数据　未核实到公开下载链接

## 一句话结论

把整段通话、实际写入的状态和事务回执合在一起评分，可以揭示口头答对但事务失败、事务成功但报错信息等不同缺陷。

## 新增内容与核心方法

160 个可执行的销售、服务和跨通话场景运行在有持久状态的合成 CRM 中。受约束的动态来电者根据系统回话即时生成下一句，系统共享工具契约。案例级验收读取通话、最终状态与审计记录，并加确定性检查，分开报告全任务成功、业务部分完成、规则、沟通、跨通话连续性、关键语音项。

## 原文结果与证据边界

11 种配置的严格任务成功率为 15.62%–75.00%。最高配置 120/160，业务子目标部分得分 88.07%，跨通话连续性 45/48。评分版本、ASR 及证据投影在历史结果间并非完全统一，横向只适合描述比较。每案例单次成功不能估计重复可靠性。作者说明档案与可执行描述未构成公开数据发布。见 §4–6、表 3。

## 相关工作与可复用设计

[τ-Voice](https://arxiv.org/abs/2603.13686) 关注真实语音条件和可验真的多轮事务。CRMVoiceBench 新增跨通话持久状态和回执证据。可将用户原话、各轮承诺、工具回执和最终状态逐项对齐，分别计漏执行、错误回报和关键值冲突。
