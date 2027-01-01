# WebDevHorizon: Evaluating Coding Agents on Complete Web Feature Delivery

- 作者：Fan, Lishui；Zhai, Zhiyuan；Li, Jingyao；Shu, Michelle；Chen, Bingjin；Wu, Zheng-Fan；Liu, Zhongxin
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-31
- 原始论文：https://arxiv.org/abs/2612.50184 （arXiv:2612.50184v1）
- 公开代码/数据/项目页：https://github.com/ZJUFLS/WebDevHorizon
- 收录方向：主线4：职业 benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

完整产品功能交付比单个代码 patch 更符合跨层研发工作。

## 新增内容与核心方法（原文）

24开源仓库52个release抽114个已真正发版功能，从开发历史还原需求及254审计行为要求；容器化基线、前后端服务和数据库 fixtures；组件行为、API契约、状态、browser workflow 与回归 tests，全通过才 resolved。

## 可核实结果（原文报告）

9前沿模型统一 mini-swe-agent，平均61–195步，成功13.16%–54.39%；Opus 5.5 与 GPT-6.1-Sol并列首。

## 证据质量与局限

覆盖24仓库，原生 harness 对照只在40题子集；任务多为自然语言需求，不能覆盖全部工程岗位。

## 最接近的公开相关工作

SWE-bench、DeepSWE、greenfield web development；增加完整 cross-layer feature 和真实release。

## 可复用设计或下一步实验（分析建议，非论文结论）

为专业工作交付写可观测行为合同，独立验收前端、API、持久状态和回归，而非强制某种实现。
