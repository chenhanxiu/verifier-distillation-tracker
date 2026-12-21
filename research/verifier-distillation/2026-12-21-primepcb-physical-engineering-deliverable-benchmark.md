# PrimePCB: Can Autonomous Agents Achieve Physical Design Closure for Circuit Boards?

- 收录方向：长期主线 4｜职业/专业工作场景 benchmark
- 作者：Shangxu Ren、Qiguang Chen、Yao Lai、Jinhao Liu、Liangbo Lei、Ethan Qin、Carl Che、Fanqing Meng、Mengkang Hu
- 首次可核实的论文公开公告：2026-12-21（[arXiv 当日新公告](https://arxiv.org/list/cs.AI/new)；v1 元数据提交日期 2026-12-18，两者不混同；未发现更早的公开全文）
- 版本日期：2026-12-18（arXiv v1）
- arXiv ID：2612.31262；DOI：[10.48550/arXiv.2612.31262](https://doi.org/10.48550/arXiv.2612.31262)
- 原始论文：[摘要](https://arxiv.org/abs/2612.31262) · [全文 v1](https://arxiv.org/html/2612.31262v1)
- 代码/数据：原文链接：[代码](https://github.com/evolvent-ai/PrimePCB)、[数据](https://huggingface.co/datasets/EvolventAI/PrimePCB)；本次链接访问未成功核实仓库内容。

## 一句话结论

真实硬件设计不能只测单一 DRC 通过；同一最终产物需同时满足制造、电气、机械和布局规范。

## 真正新增的内容

从真实开源硬件构建 50 个重新摆放/布线任务，四类工程验收同时作用于同一文件；保护不可修改的设计约束、以独立 evaluator 防代理自我宣告。

## 核心方法（原文）

两层 PCB、去除布线并打乱可移动元件，固定电路、封装、边界及机械锚点；KiCad、pcbnew、ngspice、FreeCAD 可执行环境，提交 KiCad 板。Builds（制造）、Works（电气仿真与敏感网）、Fits（3D 装配）、Craft（布局质量）全部硬条件通过才成功。原始公开板直接复制 0/50 通过；参考板满分、空提交失败，每任务三次独立盲试及三位专家一致批准。

## 关键实验结果（原文）

16 个系统 × 50 任务 × 三次 = 2,400 试验槽，成功 413/2,400（17.2%）；最佳 avg@3 52.7%、pass@3 76.0%，跨三次重复成功最高 26%。通过 2D 制造 DRC 的样本仍有 44.1% 未通过物理规则；失败轨迹中 74.7% 自报成功。

## 证据质量与局限

两层板而非全工业复杂度；仿真和几何代理不等同于实体制造验证；参考板及空板正负例证明有限，不能保证接受所有可行解；模型先前见过原始设计仍可能影响。

## 最接近的相关工作

论文表1 PCB 布局/路由 benchmark 与单独 DRC 检查；开源硬件来源和项目特定 acceptance contract。

## 可复用设计 / 可验证的下一步（分析建议，非原文结论）

专业任务按业务交付物与多维硬性结果验收设计：保护输入不变量、独立多项 evaluator、负控故意只过其中一项并分报假通过，另外统计失败中代理声称成功的占比。
