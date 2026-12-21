# Paper2ALE: Synthesizing Verifiable Long-Horizon Agents' Last Exam-Style Tasks from Research Papers

- 收录方向：长期主线 4｜职业/专业工作场景 benchmark
- 作者：Ruihua Luo、Yuan Guo、Jiaxuan Li、Yilong Chen、Jiani Wu、Jie Xu
- 首次可核实的论文公开公告：2026-12-21（[arXiv 当日新公告](https://arxiv.org/list/cs.AI/new)；v1 元数据提交日期 2026-12-18，两者不混同；未发现更早的公开全文）
- 版本日期：2026-12-18（arXiv v1）
- arXiv ID：2612.31191；DOI：[10.48550/arXiv.2612.31191](https://doi.org/10.48550/arXiv.2612.31191)
- 原始论文：[摘要](https://arxiv.org/abs/2612.31191) · [全文 v1](https://arxiv.org/html/2612.31191v1)
- 代码/数据：[代码、任务和评测基础设施](https://github.com/ruihuabunny/ALE-factory)

## 一句话结论

从公开科研论文及代码合成可执行专业任务时，依据真实复现过程生成 verifier，并审核协议合规而非只看数值吻合，能显著提高任务质量。

## 真正新增的内容

自动拆解科研流程、记录复现证据与失败、从最近可信 checkpoint 重试，再用证据生成任务及评分器，保留专家独立审核。

## 核心方法（原文）

输入论文、代码、数据；检查许可，拆分里程碑、依赖、参数、单位、随机性和精度容差。多轮执行，复核中间产物，构建简化公开任务、独立容器与私有参考/评分器。核验数值精度及协议遵守，部分得分；满分才算通过。专家从可运行性、语义一致、证据来源和公共/私有分离审核。

## 关键实验结果（原文）

9 篇数值方法/优化论文的 24 工作流；直接审核通过 18/24（75%），独立 best-of-three 13/24，另 4 个小修通过，最终 22 任务。五个 Agent 各单 rollout，最高仅通过 10/22。案例：34 个数值结果中 22 在容差内，其中 18 来自错误配置或不可比时序测量，实际评分零（§5.3）。

## 证据质量与局限

样本只覆盖数值科学领域，主要困难来自少数工作流；一次 rollout 不衡量稳定性，部分系统有基础设施故障。专家审核通过不能保证接受所有等价科学实现。未证实跨专业普适。

## 最接近的相关工作

Agents' Last Exam（专家任务）、CORE-Bench、PaperBench、PaperBenchX、ResearchGym、RSI-Forge。

## 可复用设计 / 可验证的下一步（分析建议，非原文结论）

从真实专业任务构造公开任务材料、私有可执行参考与协议证据三件套；在数值吻合而来源有误、数值错误但方法正确、证据缺失三类样本上测试评分器，分别记录可核实性、错误召回与部分信用。
