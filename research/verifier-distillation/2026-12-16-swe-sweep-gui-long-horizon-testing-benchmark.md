# SWE-sweep-GUI: Long-Horizon GUI Software Testing for Coding Agents

- 收录方向：Personal Agent 与 Mobile Agent 等长程任务评测（桌面 GUI 测试）
- 作者　Xiangyang Wang、Deyao Hong、Yizhe Chi、Bingxiang He、Cheng Qian、Shulin Tian、Junxiao Yang、Erle Zhu、Bo Zhang、Jiayu Liu、Yixuan Shi、Bo Peng、Fangzhou Xiong、Zheng Jiang、Mingju Gao、Qiran Liu、Kaisen Yang、Calvin Xiao、Chun Yu、Huan-ang Gao
- 首次公开　2026-12-16（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-15 UTC）
- 原始论文　[arXiv:2612.23840](https://arxiv.org/abs/2612.23840)
- 代码与数据　[代码](https://github.com/Einsia/SWE-sweep-GUI) · [数据](https://huggingface.co/datasets/Einsia/SWE-sweep-GUI) · [项目页](https://lab.einsia.ai/SWE-sweep-GUI/)

## 一句话结论

给定应用与用户手册的六小时开放式 GUI 评测显示，当前 Agent 自己设计能触发功能异常的场景仍然很难。

## 新增内容与核心方法

110 款 Linux 桌面应用在固定版本的 Ubuntu GUI 虚拟机中运行，收录 2,312 个经过复验的参考功能问题。Agent 只有应用和手册，在六小时内探索并提交报告。Judge 将报告与验证过的参考问题匹配，接受语义等价的操作与有效路径。评测给出环境、运行框架和数据链接。

## 原文结果与证据边界

11 个模型、21 套配置中，最好配置命中参考问题的 13.06%，多数低于 5%。24 个问题的诊断子集中，两套配置在指明功能区后达到 25.0% 和 16.7%，再提供确定的触发场景后达到 91.7% 和 70.8%。主指标是已知参考问题的召回，无法估计未收录问题或覆盖全部测试空间。诊断子集较小。见 §2.3、§3、表 2。

## 相关工作与可复用设计

[OSWorld 2.0](https://arxiv.org/abs/2606.29537) 测长程桌面工作流，SWE-sweep-GUI 增加开放式功能测试目标。可对 Agent 评测加入固定的证据释放阶梯，区分自主发现异常、得到线索后的验证，以及给定场景后的 GUI 执行。
