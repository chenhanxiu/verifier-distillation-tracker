# BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests

- 作者：Tang, Yixuan；Yang, Yi
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.40707](https://arxiv.org/abs/2612.40707)
- 代码/项目/数据：[https://github.com/yixuantt/BenchSage](https://github.com/yixuantt/BenchSage)
- 收录方向：主线 4｜职业及专业工作 Agent benchmark

## 一句话结论

将自然语言需求转成可执行的 Agent benchmark，并用任务区分度和可靠性检查题目是否过易。

## 新增内容与核心方法

从 1167 篇论文或仓库提取跨 15 个领域的 269 项技能；四类角色负责规划、构建、检查和执行；在编码及科学发现两个专业领域进行 benchmark 生成和模型比较。

## 原文实验结果

评估 30 个生成基准和 14 个模型；对照基准超过 81% 饱和且排序可靠性接近零；生成基准具更高区分度及 split-half 排序可靠性，效度部分由模型评判。

## 证据质量与局限

实际实验只覆盖两个领域；来源与生成技能不一定代表真实职业分布；模型判定的效度不是专业专家真值。

## 最接近的相关工作

AutoBencher、Benchmark-Agent、EvalBuilder；结合技能库与可执行的 benchmark 构建审查链。

## 可验证的下一步（分析建议，非论文原文结论）

增加题目难度时除了总通过率，跟踪模型间区分度与分半排名稳定性；独立专家抽样确认任务难点不是评分器瑕疵。
