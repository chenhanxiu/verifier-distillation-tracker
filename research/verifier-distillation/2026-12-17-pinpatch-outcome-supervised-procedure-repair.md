# PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis

- 收录方向：递归自我改进
- 作者　Jiaxing Zhao、Hanwen Wang、Qian Zha、Yuzhen Lei、Shuangxue Liu、Hongbin Xie、Shaoteng Liu、Xuan Song
- 首次公开　2026-12-17（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-16 UTC）
- 原始论文　[arXiv:2612.25716](https://arxiv.org/abs/2612.25716)
- 代码与数据　[代码](https://github.com/BaiCubed/PinPatch)

## 一句话结论

冻结模型，仅用整局成败训练的隐状态探针，可以定位值得尝试的程序修订，候选由实际重放验收。

## 方法与新增

从示范归纳可执行程序。运行时，约束探针过滤高风险动作，结果归因探针按步骤为失败分配贡献。按贡献生成局部程序补丁，只有重新执行确认收益才保留。探针选择和调参不使用官方测试集，验收涵盖开发任务、独立留出及四环境官方测试。

## 原文证据与局限

Qwen2.5-7B 在 TextCraft、ALFWorld、ScienceWorld 测试的成功率分别为 99%、95%、59%，WebShop 得分 85.5。较大编辑空间中，按探针排序首试修复 107 个，随机排序为 80。追加重放预算后，两种排序差距可缩小。方法依赖示范、可读隐状态和可重放环境。论文的最强变体还结合手写约束。见表 1、图 4。

## 相关工作与下一步

[AgentGym](https://arxiv.org/abs/2406.04151) 提供交互训练和测试任务。可用同样的修复搜索空间和重放预算，比较文本自诊断、探针归因和随机排序，并用从未参与候选筛选的轨迹检查副作用。
