# Did My Change Break the Agent? How Often Single-Run Testing Gets It Wrong

- 作者：Kansal, Tanu
- arXiv ID：2612.45641
- 首次公开（核实的 arXiv 公告批次）：2026-12-30；初次提交日期：2026-12-28（UTC）
- 版本：v1，2026-12-28（UTC）
- 原文：<https://arxiv.org/abs/2612.45641>
- DOI：<https://doi.org/10.48550/arXiv.2612.45641>
- 代码 / 数据 / 项目：<https://github.com/tanukansalgit/tau2-change-eval>；<https://doi.org/10.5281/zenodo.25724290>
- 来源类型：公开论文/技术预印本
- 收录方向：短线

## 一句话结论

单次 before/after 评测易把随机波动当回归；总分也会掩盖局部回归。

## 真正新增的内容与核心方法（原文）

τ-bench 2.0 retail 上原 agent、原样 copy、13 修改各 10 次，两 backbone 28500 graded conversations；用任务类别的序贯门控及按历史运行校准的模拟比较。

## 实验结果（原文报告）

2pp 阈值下 no-op 52–73% 被判有增减；只测总分的局部回归检出约 5%（其假阳性率），按类别门控在较大类检出大 planted 回归 96–100%。

## 证据质量与局限（分析）

局部回归检出率来自校准模拟而非全部真实故障；小类别检验效能不足，不能照搬阈值。

## 最接近的相关工作或比较基线

On Randomness in Agentic Evals、配对序贯回归门控。

## 可复用设计 / 可验证下一步（分析建议）

把同配置 no-op 重复运行作为零效应基线，每任务/类别估方差并做配对门控，预注册显著性与最低有效样本。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
