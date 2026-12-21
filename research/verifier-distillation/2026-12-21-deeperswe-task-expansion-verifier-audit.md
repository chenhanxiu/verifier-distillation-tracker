# DeeperSWE: Same Repository, Deeper Tasks for Coding Agents

- 收录方向：长期主线 4｜职业/专业工作场景 benchmark
- 作者：Sicong Li、Zhaoyang Zhu、Zihan Liao、Luyao Ma、Zhihua Zhang、Lei Liu、Yue Shen、Jian Wang、Jinjie Gu
- 首次可核实的论文公开公告：2026-12-21（[arXiv 当日新公告](https://arxiv.org/list/cs.CL/new)；v1 元数据提交日期 2026-12-18，两者不混同；未发现更早的公开全文）
- 版本日期：2026-12-18（arXiv v1）
- arXiv ID：2612.30583；DOI：[10.48550/arXiv.2612.30583](https://doi.org/10.48550/arXiv.2612.30583)
- 原始论文：[摘要](https://arxiv.org/abs/2612.30583) · [全文 v1](https://arxiv.org/html/2612.30583v1)
- 代码/数据：作者称将公开代码和数据；未核实已发布链接。

## 一句话结论

通过确定性删减真实仓库的依赖函数增加任务难度，同时审计原测试是否仍可从公开需求推得，比生成新规格更能控制验收偏移。

## 真正新增的内容

SWE-Carve 用调用图与真实测试确定必要支持函数；保留 issue、测试补丁及原 Docker 环境，扩展同任务难度而不靠 LLM 改写要求。

## 核心方法（原文）

从通过测试的参考 patch 回溯依赖函数，按比例删除或替换为编译兼容 stub，要求恢复缺失实现与修复原问题。失败断言审核只给 solver-visible 任务、剩余代码、patch 和 traceback，不泄漏参考 patch 或测试源码；剔除不可推知的 false-negative 断言。

## 关键实验结果（原文）

64 个任务、四来源、七语言、至少三个文件及150行删减；评测 12,550 失败断言，89.8% 可由公开需求推得，10.2% 去除，99.2% 的误判来自一个参数化 Go 套件。五模型 Pass@1 下降 17.2–32.8 pp（最终 12.5–35.9%）。训练侧 4,504 种子→20,433 实例；363 种子中非零组内奖励方差实例 108→218。

## 证据质量与局限

删除支持代码并非真实新 issue 的自然分布；测试通过仍可能有隐藏缺陷，断言审核高度聚集于一个 Go 套件；审核校准子集不能证明所有标签真实，RL 信号增加未直接验证最终训练效能。部分划分 seed-disjoint 而非全部 repo-disjoint。

## 最接近的相关工作

DeepSWE、SWE-bench Verified/Pro/Multilingual、SWE-rebench；新意是同仓库确定性任务加深而非新 PR 扩容。

## 可复用设计 / 可验证的下一步（分析建议，非原文结论）

扩展任务复杂度时保留原规格和真值，先验证参考解，再评估每个新增/旧断言是否在公开证据边界内可判；对被判失败的合理解抽样人工复核，分别统计评分假阴性与 Agent 真失败。
