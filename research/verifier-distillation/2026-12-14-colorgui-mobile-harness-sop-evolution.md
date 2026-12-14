# ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution

- 收录方向：长期主线｜RSI
- 作者：Teng Wang、Qiqiang Lin、Hongjiang Chen、Jinxiang Xia 等（完整名单见原文）
- 首次可核实公开：2026-12-14（此 arXiv 版本的公开公告，北京时间）
- 版本：arXiv v1，提交于 2026-12-11 10:50:41 UTC
- 原文：[arXiv:2612.18323](https://arxiv.org/abs/2612.18323)
- DOI：10.48550/arXiv.2612.18323
- 代码或数据：[代码](https://github.com/MadeAgents/ColorGUI) · [模型](https://huggingface.co/collections/MadeAgents/colorgui)

## 一句话结论

把失败轨迹当作发现信号，再从已验证的应用知识生成 SOP，能在冻结模型的情况下修复一部分实机任务。

## 新增内容与核心方法

结果模型基于请求、末屏截图和日志筛选失败。系统保留原约束并标准化意图，按应用及版本取回功能树和 MetaSkills，生成任务 SOP。固定模型、现有知识库和执行条件，对同组任务开关 SOP 重跑，验证后才回写。真机与由人工轨迹构建的 MockApps 共用执行接口，后者可重置与验真。

## 结果、证据与局限

206 个由结果模型筛出的任务经人工验收，成功率由 40.78% 到 45.63%（+4.85 个百分点）。独立的 MobileWorld GUI-only 基线在无 SOP 时为 86.32%。在同一公开集筛失败并加 SOP 后得到的 92.31% 属于同集修复证据。筛选、生成、验收与独立泛化应分开报告。1,000 道内部手工任务的代表性和完整复现仍受公开材料限制（§2.3、§5，表 4、5）。

## 最接近的工作与下一步

相近工作是 ColorBrowserAgent 的网页知识演化和 MobileWorld 的状态验证。建议用同任务配对判断是否修复，再按应用版本及意图族留出新任务验证 SOP 是否迁移。
