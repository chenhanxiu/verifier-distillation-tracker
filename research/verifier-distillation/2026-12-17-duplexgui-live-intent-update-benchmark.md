# DuplexGUI: Benchmarking Full-Duplex Interaction for GUI Agents

- 收录方向：Personal Agent 与 Mobile Agent 长程任务评测
- 作者　Haowen Hu、Liuxin Zhang、Hui Li、Pengzhou Cheng、Zhuosheng Zhang
- 首次公开　2026-12-17（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-16 UTC）
- 原始论文　[arXiv:2612.26760](https://arxiv.org/abs/2612.26760)
- 代码与数据　未核实到独立公开下载入口

## 一句话结论

把理解用户改口与实际更改界面状态分别评分，可以测出长程执行中口头理解与最终完成之间的落差。

## 方法与新增

复用 WebArena-Verified、AndroidWorld、OSWorld-Verified 的任务和中间状态，构建 2,831 个固定输入，并增加按模型生成的任务切换场景。运行时注入需求变更、取消、缺信息与优先级调整。验收把请求接收、意图理解和最终状态分开，继续检查仍有效约束和恢复旧任务。成对状态测试是否需要澄清或主动干预。

## 原文证据与局限

八个系统中，协作式前端已理解的更新只有 18.18%–34.48% 达到执行成功。协调场景基于各模型已成功的基础任务生成，完整跨系统比较受样本差异限制。一些原生流式模型缺执行器，只参与决策评测。已有底层环境公开，完整补丁和下载路径尚未核实。见原文表 3、附录 D。

## 相关工作与下一步

[AndroidWorld](https://arxiv.org/abs/2405.14573) 提供可重复的 Android 任务终态验收。可冻结同一组初始任务，分别在执行前、执行中改变要求，并核对新版需求和沿用约束是否均满足。
