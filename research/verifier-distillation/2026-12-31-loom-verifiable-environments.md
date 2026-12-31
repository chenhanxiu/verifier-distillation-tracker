# LOOM: A General-Purpose Data System Design for Pushing Verifiable Environments to the Capability Frontier

- 作者：Zeng, Weijun；Li, Jiani
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.48987 （arXiv:2612.48987v1）
- 公开代码/数据：https://github.com/newmoon-ai/loom；https://github.com/newmoon-ai/repo2env
- 收录方向：主线 4：职业 benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

把可复用软件环境和能力专用验收规则解耦，支持跨职业工程任务生成。

## 新增内容与核心方法（原文）

Repo2Env 生成跨 revision 的 Super Docker 镜像，离线构建验证；版本化 evaluation adapter 定义交付物、验证条件和质量要求，同一 synthesis 过程生成十种工程任务；LoomBench 留出 repo families。

## 可核实实验结果（原文报告）

1000配对仓库24个月连续离线构建覆盖32.0→82.1%；358仓库九语言交付1284可验证任务；估算模型调用每 repo recipe $0.067、每任务 $1.51（含 solver $1.57）。

## 证据质量与局限

成本不含计算与存储；生成数据并非真实员工任务的代表样本，训练成效需独立检验。

## 最接近的公开相关方向

SWE-bench、SWE-rebench V2、SWE-smith；区别为多 revision 复用和 versioned adapter。

## 可复用设计或下一步实验（分析建议，并非论文结论）

先建可 reset 的统一工作环境，再编写可替换能力验收 adapter；按环境 family 隔离训练和评测，测任务可执行/检出 mutation 和等价解接受率。
