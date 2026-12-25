# Code Migration Benchmark: Evaluating AI Models' Autonomous Code Migration Performance

- 作者：Salgado, Dilhan；Tran, Hung；Nashold, Langston；Krishnan, Rayan
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-23（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.40054](https://arxiv.org/abs/2612.40054)
- 代码/数据：未核实独立公开地址。
- 收录方向：主线 4｜职业及专业工作 Agent benchmark

## 一句话结论

以可执行功能等价而非代码外观衡量大规模自主代码迁移。

## 新增内容与核心方法

30 个开源 CLI 工具分别迁往四个目标语言，并有 10 个 COBOL 至 Java 任务；隔离式 Agent 长程执行，使用隐藏行为测试和防作弊规则验收。

## 原文实验结果

23 个模型中最好平均测试准确率 55.1%，表明迁移需要超越局部编码。

## 证据质量与局限

有限测试通过不证明完整行为等价；两类迁移任务分布、依赖与运行环境影响难度。

## 最接近的相关工作

SWE-bench 与行为型代码评测；要求跨语言维护端到端功能。

## 可验证的下一步（分析建议，非论文原文结论）

构造历史行为一致性、目标环境构建与新增要求的分层隐蔽测试；记录测试覆盖、部分完成及具体不兼容行为。
