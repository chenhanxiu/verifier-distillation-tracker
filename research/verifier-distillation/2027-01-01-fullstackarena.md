# FullStackArena: Evaluating Browser Agents in Dynamic and Temporally Evolving Full-Stack Environments

- 作者：Lu, Jiaheng；Wang, Xian；Wang, Chuyue；Roy, Shrishti；Zhao, Colin；Sankhe, Sidharth；Liu, Xuting；Pavlatos, Spyros；Phan, Linh；Liu, Vincent
- 首次公开（arXiv 首次公告批次）：2027-01-01；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.49404 （arXiv:2612.49404v1）
- 公开代码/数据/项目页：原文未核实独立项目链接；以原始论文为准。
- 收录方向：主线3：Personal/Mobile Agent benchmark
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

动态网站评测应让后台事件随时间演进，同时保持可复现的状态真值。

## 新增内容与核心方法（原文）

六个自托管网站（竞价、交易、打车、地图、社交、视频）以任务种子驱动程序化数据流和伪随机事件；781题。功能检查根据任务 eval block 对文本、URL、DOM、程序状态组合验收，不强制参考动作。

## 可核实结果（原文报告）

4种 baseline 平均通过约16%–18%，显示静态 observe-act 的局限。

## 证据质量与局限

模拟动态不等于外部真实服务；模型运行时序仍有差异；环境开放程度与再现细节需以论文为准。

## 最接近的公开相关工作

WebArena、BrowserGym、动态全栈环境；新增后端时序、异步请求和可重复事件。

## 可复用设计或下一步实验（分析建议，非论文结论）

对任务定义种子化全局时钟、多步异步事件和状态断言，评测等待/恢复而非仅静态页面操作。
