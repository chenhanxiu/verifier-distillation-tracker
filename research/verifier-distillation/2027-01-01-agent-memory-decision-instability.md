# Decision instability beyond retrieval metrics in consolidated agent memory

- 作者：Ray, Unmesa；Park, JeeWoong
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.49782 （arXiv:2612.49782v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：短线
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

即使检索命中和平均准确率相同，记忆合并也会导致个体决策不稳定。

## 新增内容与核心方法（原文）

同经验、query 与真值固定，操纵 original/consolidated memory，五次重复建立自然波动基线；交叉控制 retrieved identity 和文本表示，再替换 retriever 与 consumer。

## 可核实结果（原文报告）

Hit@3两组均87.06%，下游总体近似；跨条件分歧比同记忆重复多5.24 pp（合计5.40 pp），脆弱案例在换 consumer/retriever 时重复出现，为类别校正期望的3.88/5.48倍。

## 证据质量与局限

受控记忆任务且未证明真实长周期执行的全部因果链；不同标注任务和合并器尚需进一步独立检验。

## 最接近的公开相关工作

memory consolidation、retrieval evaluation；突出重复控制下的 decision stability。

## 可复用设计或下一步实验（分析建议，非论文结论）

固定原始历史与检索 budget，重复运行原始/压缩/同组控制，报告非随机 flip 及受影响实例，而不是只看 Hit@k。
