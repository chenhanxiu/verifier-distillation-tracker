# LifeArcBench: Benchmarking Personal Agents on Long-Horizon Everyday Life Delegation

- 收录方向：Personal Agent 与 Mobile Agent 长程任务评测
- 作者　Ruichao Mao、Teng Guo、Zhihao Liao、Hanxiu Chen、Zhou Fang、Hao Wang、Binghui Dong、Kui Liu、Zhubin Gu、Xingmin Zhu
- 首次公开　2026-12-17（arXiv 新论文公告，北京时间）
- 版本　v1（2026-12-17 新论文公告）
- 原始论文　[arXiv:2612.26010](https://arxiv.org/abs/2612.26010)
- 代码与数据　未核实到独立公开下载入口

## 一句话结论

跨日记忆、交易回执和权限状态可以一起验收。给出决定性源记录后，大幅恢复的成功率暴露了主动找证据的瓶颈。

## 方法与新增

模拟八座城市、十个虚构人物，构造跨 825 天的 600 个连续任务，含单轮、多轮和异步主动任务。Agent 通过交易台账、七个只读连接器及家庭长期记忆交互。后端约束权限并核验实际结果，冻结的 4B 选项 Judge 检查其余语义。可通过固定时钟、场景快照和工具回执重放验证。

## 原文证据与局限

12 个模型 7,200 条轨迹中，最高成功率为 78.00%。60 个未提示的长跨度任务上，直接提供 1–2 条源记录后，四个代表模型由 13.3%–35.0% 升到 61.7%–86.7%。Judge 在 300 条双人标注轨迹上的准确率为 86.33%，κ 为 0.647。样本采用虚构用户和模拟服务，榜单每模型单次运行。论文称计划公开环境与评测资产，本轮未核实下载入口。见 §4–6。

## 相关工作与下一步

[MyPCBench](https://arxiv.org/abs/2606.16748) 在可运行的个人桌面上评估跨应用任务。可复用的证据干预是固定 Agent 及目标，分组提供原始历史、检索工具和最小充分记录，同时验算金额并核验交易状态。
