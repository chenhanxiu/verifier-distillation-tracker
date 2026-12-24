# EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback

- 收录方向：评测驱动的 Agent 递归自我改进
- 作者：Murali, Vijayaraghavan；Ugare, Shubham；Yin, Pengcheng；Chandra, Satish
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.39703
- DOI：https://doi.org/10.48550/arXiv.2612.39703

## 一句话结论

静态和执行两种证据共同过滤在单一检查下可过关的错误修改。

## 核心方法与新增内容

从开发者与 Agent 会话挖掘编辑任务，生成先红后绿的行为测试，将类型检查和测试都通过作为奖励，再用留出的编辑任务评价训练增益。

## 原文实证

论文 §5–6 报告双检查通过率 71.7%→85.4%，最大编辑组提高 17.4 个百分点；单信号消融主要改善自身对应检查。

## 证据质量与局限

实验在一套工业代码库展开，外部复现受限。合成测试覆盖范围有限，留出得分也由自动检查定义。

## 相关工作

SWE-bench 衡量公开代码修改，EditRL 处理原本缺少回归测试的真实编辑。

## 可验证的下一步

保留固定的一套独立输入和回归检查，分别报告静态、动态及两者交集通过率。
