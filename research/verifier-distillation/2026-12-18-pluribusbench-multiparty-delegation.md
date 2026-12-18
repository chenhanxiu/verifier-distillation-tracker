# PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations?

- 收录方向：3｜长程 Personal/Mobile Agent benchmark
- 作者：Alan Zhu, Joseph E. Gonzalez
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 18:15:06 UTC（arXiv submission history）
- arXiv ID：2612.29306；DOI：10.48550/arXiv.2612.29306
- 原始论文：https://arxiv.org/abs/2612.29306（v1：https://arxiv.org/abs/2612.29306v1）
- 代码/数据：https://github.com/az1326/pluribus_bench；https://huggingface.co/datasets/aczhu/pluribus_bench
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
代表用户利益的 Agent 不能仅按集体任务完成率评价；同时测个体效用、集体后果和策略鲁棒性。

## 真正新增的内容与核心方法
六种可运行的共识谈判环境最多 20 个不同偏好的 Agent 实时谈判，记录提案、投票、交互与效用；用同一环境改变对手策略及提示，测个人奖励和群体奖励，分析早期提案偏置、规则型对手及自博弈提示优化。

## 原文实验结果
六种语言模型、3,600 局；策略提示的对手针对最大化自身奖励的 Agent 可多获至 76% 奖励，但全员策略提示时总效用可跌至多 84%；发布超 70 万操作日志。

## 证据质量与局限
环境是合成谈判机制而非真实多应用任务；奖励来自预设偏好，不能等同真实用户满意，也不支持一切策略意图判断。

## 最接近的相关工作
近邻：多智能体社会困境/协作 benchmark；这里区分委托人利益与共同收益、扩大参与者数量。

## 可验证的下一步（分析建议，不是原文结论）
以用户偏好向量为可执行真值，构造同意/妥协/冲突三类情形并分别评分个体收益、违反约束及恢复；在不同对手或人数上盲测。
