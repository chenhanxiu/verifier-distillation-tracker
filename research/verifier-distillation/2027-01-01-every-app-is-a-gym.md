# Every App Is a Gym? Reward Design for Real-World LLM Applications

- 作者：Haiman, Arbel；Glanz, Ido；Weksler, Matan
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.49334 （arXiv:2612.49334v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：主线4：专业工作场景 reward
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

实际业务应用的 rubric 可以共同服务 harness 验收与训练，但必须隔离其真实增益。

## 新增内容与核心方法（原文）

阀门设备表填制：从施工规范定位厂商、页码并识别不符合标准项；先写真值再生成 sandbox project；partial/exact-cell/citation/hard constraints 奖励，使用脚本投机对照审计；比较 LoRA 与不训练的 citation filter。

## 可核实结果（原文报告）

生成项目留出 exact-cell 70.0→96.5%；真实四手册20个单元79.4% vs 未训练35.0%；不训练但加 citation filter 78.8%（与训练差0.6 pp，CI跨零），生成题仍有训练独立收益20.9 pp。

## 证据质量与局限

真实样本极小，citation filter 为事后对比；单一施工任务和租户特定训练，平台普遍设计尚未实证。

## 最接近的公开相关工作

WebArena、SWE-Gym、τ-bench、procedural reward；从已部署应用反向设计练习环境及反投机评分。

## 可复用设计或下一步实验（分析建议，非论文结论）

先为专业交付物建立可执行字段、证据引用、合法替代与错误注入；冻结真实手册集比较 prompt/后处理/训练增益和误判。
