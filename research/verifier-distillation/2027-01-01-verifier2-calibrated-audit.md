# Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks

- 作者：Song, Dingjie；Qian, Yaoyao；Sun, Lichao；Shi, Tianyu；Yang, Eric
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50941 （arXiv:2612.50941v1）
- 公开代码/数据/项目页：https://github.com/bbsngg/verifier2；https://bbsngg.github.io/blogs/hackable-agent-benchmarks/
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

评测审计器自身要先用已确认缺陷校准，再解释新 benchmark 的可疑错误。

## 新增内容与核心方法（原文）

Verifier² audit agent 对任务声明、验收程序、参考解、运行轨迹做六轮结构化检查，另一个模型复核报告；使用已有已确认缺陷划分测试集，比较简短提示。对官方环境实际复现部分错误，分析排行榜反事实及移除任务检验的统计功效。

## 可核实结果（原文报告）

已知测试缺陷召回70% vs 单句提示51%。15基准中模型复核确认的严重缺陷比例17%–96%，但不是人工确认缺陷率；8榜假定误判纠正后平均分变化-5.0至+9.7 pp，3榜真实重评分仅0.7%–4.4%结果翻转，未证实前述分数变化。

## 证据质量与局限

第二模型复核不是独立金标；已知缺陷选择偏差、覆盖率不等于精度；删除标记任务的排名稳健性检验功效低。

## 最接近的公开相关工作

BenchGuard 等 benchmark auditor；显式审计器 recall 校准与真实重评分分开。

## 可复用设计或下一步实验（分析建议，非论文结论）

建立审计器金标缺陷池和正常题，按错误类型汇报 precision/recall；对可疑误判做盲标和原环境重评分，并单独报告确认与推测。
