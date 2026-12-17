# ProSeek-Bench: Do Mobile Agents Know What to Seek and When to Proact?

- 收录方向：Personal Agent 与 Mobile Agent 长程任务评测
- 作者　Jie Yin、Mu Qiao、Sitong Gong、Zhiyi Gong、Chengyi Wang、Lu Zhang、Huchuan Lu、Yunzhi Zhuge
- 首次公开　2026-12-17（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-16 UTC）
- 原始论文　[arXiv:2612.26541](https://arxiv.org/abs/2612.26541)
- 代码与数据　未核实到独立公开下载入口

## 一句话结论

对移动 Agent 同时核对需求、干预时机和已读证据，可以判出碰巧说对但尚无依据的行动。

## 方法与新增

构造 GUI-only、主动查询和长程三类共 373 个可重放场景。手机截图和结构化状态随外部事件推进，Agent 可查、等、提交。事后评测以人工裁定的需求、多个可接受方案、各自有效时间窗和决定性事实为真值，同时读取提交前查询凭据。固定时间前缀支持无模拟器回放。

## 原文证据与局限

13 模型共用 harness，最强模型需求 F1 为 61.0，证据 F1 为 42.6。移除持续状态后，四个模型的长程证据 F1 相对下降 63.9%–78.2%。固定回放不执行提交导致的现实后果，开发未独立留出用户与场景，长程测的是单集内交错需求。作者描述计划公开截图、状态和标注，未核实下载地址。见表 3、附录 G。

## 相关工作与下一步

[PersonalAlign](https://arxiv.org/abs/2601.09636) 使用长期个人记录评测隐含意图对齐。可独立标注关键事实开始可得时刻和首次被 Agent 获取时刻，将遗漏需求、迟到和证据不足分开计数。
