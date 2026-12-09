# When Solver Progress Outruns Selection in Self-Evolving Agents

- 收录方向：长期主线｜Verifier
- 作者：ZhenDong Zhang、Ziqian Wang、Zhaorong Wang、Yu Jing、Zhen Shen、Gang Xiong
- 首次可核实公开：2026-12-09（arXiv 当日新提交公告，北京时间）
- 版本：arXiv v1；版本日期：2026-12-08 UTC
- 原文 / Canonical URL：[arXiv:2612.12902](https://arxiv.org/abs/2612.12902)
- DOI：10.48550/arXiv.2612.12902
- 代码或数据：未核实作者代码。

## 一句话结论

Solver 找到正确解的机会增加，并不意味着固定 verifier 能选中；在同一个候选池单独测 selection gap，能把这两种变化分开。

## 真正新增的内容与核心方法（原文）

冻结候选池，比较“池内至少一个可通过”与“实际选择通过”。RVD 把提交后的工具、测试、状态及执行证据转成池内排序标签，歧义例不贴标签；轻量 verifier 只用可部署时信号打选择分，更新必须通过仅用一次的门控切片。

## 关键结果（原文）

AppWorld 十轮后 oracle 可达率与实选准确率的差由 8.7 增为 23.8 点。同池重放相对提示式 pairwise selector，实选准确率在 AppWorld 与 LiveCodeBench 分别提高 4.7 和 4.1 点；和 solver 演化搭配时三项测试的实选表现最高。

## 证据质量与局限

同池对照有助于隔离 verifier 贡献。结论仍依赖候选多样性、可结算证据覆盖和 benchmark 质量；未核实概率校准或证据缺失样本的表现，不将排序分当概率。

## 最接近的相关工作

[TRACE](https://arxiv.org/abs/2610.11678) 审计 verifier 脆弱性；RVD 独立测量 solver 覆盖与 verifier 选择。

## 可复用设计与下一步（分析建议）

直接用于 score-level OPD：保存每轮 student 真实分叉及后验 oracle，固定池做 A/B/T 与独立不可判；记录 evidence coverage、selection regret、正确候选覆盖及未见任务校准。训练、一次性晋级、最终封存集三者分开，晋级只改变 verifier 不动池。
