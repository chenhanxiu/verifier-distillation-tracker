# Can We Catch Silent Handoff Failures in Agent Teams Before Code Exists? A Metamorphic Testing Approach

- 作者：Huang, Ruiyang；Wang, Chenxi；Wei, Lei；Liu, Fengrui；Wang, Haoyu；Wu, Junxiang；Zhang, Tinghe；Wu, Yifan；Li, Ying
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.51150 （arXiv:2612.51150v1）
- 公开代码/数据/项目页：https://github.com/NoWall-572/GraphMeta；https://huggingface.co/datasets/NoWall-572/graphmeta-bench
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

对语义等价的中间交接做变形测试，能在下游代码生成前识别静默错误。

## 新增内容与核心方法（原文）

GraphMeta 固定 producer 决策，对 handoff 交换声明顺序、内部别名重命名等不改变公开语义的变换；consumer fresh session 重复，比较公共输出可达来源/模块图的一致性，定位分歧并优先人工复核或安全修复。

## 可核实结果（原文报告）

MaDI-Bench 152后续SQL失败预测51例（简单重复8例）；10%检查预算修复数39.90→142.75；Python图依赖测试较直接链接查找多46错误模块。

## 证据质量与局限

等价变换不保证所有真实语义一致；同错不会被检出，预测失败不等于已修复，限于结构化交接。

## 最接近的公开相关工作

Metamorphic testing、GraphMetaBench；利用共享来源不变量避免别名误判。

## 可复用设计或下一步实验（分析建议，非论文结论）

给一份任务交付或 tool schema 生成保持语义的重命名/排序变体，报告评分 flip 和下游状态错误，对变体均合法的轨迹进行独立验收。
