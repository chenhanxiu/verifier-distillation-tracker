# BlenderWorks: Can Multimodal Agents Do Real Work in Blender?

- 作者：Ren, Tianfei; Jing, Minhao; Li, Haodong; Zhu, Yiran; Fang, Zhen; Zhao, Bo; Wu, Xiuyang; Sun, Chenxi; Huang, Hai; Feng, Yan; Wang, Hengyi; Peng, Xinge; Lv, Yongxuan; Wang, Ruibing; Wang, Yuzhu; Zhang, Yao; Chen, Lin; Chen, Zehui; Huang, Jie; Zhao, Feng
- arXiv ID：2612.43824
- 首次公开（核实的 arXiv 公告批次）：2026-12-29；初次提交日期：2026-12-27（UTC）
- 版本：v1，2026-12-27（UTC）
- 原文：<https://arxiv.org/abs/2612.43824>
- DOI：<https://doi.org/10.48550/arXiv.2612.43824>
- 代码 / 数据 / 项目：<https://github.com/nopnor/BlenderWorks>；<https://huggingface.co/datasets/rentianfei122/BlenderWorks>；<https://nopnor.github.io/BlenderWorks/>
- 来源类型：公开论文/技术预印本
- 收录方向：长期主线 4 — 职业与专业工作 Agent Benchmark

## 一句话结论

开放命名、开放方法的专业 3D 产物可先语义绑定，再执行几何验收，避免路径锁定。

## 真正新增的内容与核心方法（原文）

67 题源自测量图纸、手册、专利，Build/Animate/Revise；Bind 映射自定义对象及层级到语义部件，Probe 执行 505 个几何、运动学、基线保留、正投影检查。

## 实验结果（原文报告）

8 frontier 模型，最高 GPT-6.2 Sol 81.4% 检查分；最强任务级完整完成仅 49.3%，难点为跨视图一致、刚体运动、非破坏编辑。

## 证据质量与局限（分析）

绑定阶段本身可能误配语义部件；3D 专业样本有限，评分不代表审美或全部工作质量。

## 最接近的相关工作或比较基线

Blender 生成基准、可执行 artifact evaluation。

## 可复用设计 / 可验证下一步（分析建议）

为非唯一合法产物建立语义 ID 绑定层，再用业务不变量验收，人工审计 bind 错误。

> 说明：本笔记区分作者报告的结果与评测方法启发；尚未独立复现实验。公告日期与初次提交日期分列。
