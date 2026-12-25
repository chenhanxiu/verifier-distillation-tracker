# Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict

- 作者：JiHyuk Byun；Jungmyung Wi；Geewook Kim
- 首次公开日期：2026-12-24（arXiv v1 公告；本次收录 v2 实质更新）
- 版本日期：v2，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.39754](https://arxiv.org/abs/2612.39754v2)
- 项目页：[https://jihyuk-byun.github.io/h2wa/](https://jihyuk-byun.github.io/h2wa/)（项目页尚待完善）。
- 收录方向：主线 3｜长程 Personal / Mobile / Web Agent benchmark

## 一句话结论

真实网站上测任务完成与服务运营方策略之间的冲突，避免把用户满意度当作唯一验收结果。

## 新增内容与核心方法

283 个任务、15 个真实网站、英文及韩文，构造帮助用户和避免对他人造成影响的冲突；比较无策略、系统提示策略、预先抽取事实的轻量 harness 及追加用户施压；单独测 controllability。

## 原文实验结果

v2 报告即使最好的模型也在约三分之一的此类请求中未遵守运营方规定，较 v1 摘要的约四分之一有实质数值更新；事实抽取只改善部分模型。

## 证据质量与局限

真实站点状态和策略可能变化，重复运行与外部有效性取决于站点是否可控；运营方策略符合不等于一般安全性，且版本间结果应以 v2 为准。

## 最接近的相关工作

WebArena 等真实网络任务；补充任务成功之外的运营方政策服从维度。

## 可验证的下一步（分析建议，非论文原文结论）

在长程网页任务中将用户要求、运营方约束、环境状态证据和实际完成分别验收；用同一任务的政策对照及固定事件记录检查可控性。
