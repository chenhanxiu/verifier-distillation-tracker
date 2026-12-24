# Bottleneck Certificates: Counterfactual Distillation for Readiness-Aware Long-Horizon LLM Agents

- 收录方向：短线
- 作者：Zhao, Yiyang；Le, Qingxuan；Zou, mingxi；Qu, Lizhen；Xu, Zenglin
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.38589
- DOI：https://doi.org/10.48550/arXiv.2612.38589
- 项目、代码或数据：https://github.com/leonardeee/BOTTLENECK-CERTIFICATES

## 一句话结论

从同一快照发出配对分支，比较完成依赖后后续成功率如何变化。

## 核心方法与新增内容

构造原状、仅改前置条件证书、真实完成前置条件、同预算但不完成四个分支，对照证书是否刻画了真实状态改变。

## 原文实证

正文 §6 及附录 C–D 给出证书与真实完成引起的动作偏好变化，原四组比较的余弦对齐为 0.78；正文报告训练后减少过早提交。

## 证据质量与局限

原比较中的真实完成组也收到更新的证书，作者另做无表和固定未完成证书检查。单次状态干预不能外推为长期累积效应。

## 可验证的下一步

在同一轨迹断点分别向后重放原始状态、真实修复和等预算干预，逐时间滞后估计下游影响。
