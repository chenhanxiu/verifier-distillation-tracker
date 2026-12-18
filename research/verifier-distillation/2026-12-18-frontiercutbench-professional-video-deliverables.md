# FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation

- 收录方向：4｜职业/专业工作场景 benchmark
- 作者：Qingle Liu, Chunyu Liu, Wenyi Li, Deyao Hong, Yong Yan, Kaicheng Yang, Kaituo Feng, Mingju Gao, Zheng Jiang, Yizhe Chi, Youjie Zheng, Zhikai Wang, Jinxi Li, Cheng Qian, Shulin Tian, Bingxiang He, Xiangyang Wang, Lang Feng, Siqi Zhong, Qiran Liu, Calvin Xiao, Kaisen Yang, Huan-ang Gao
- 首次可核实的 arXiv 公开公告：2026-12-18（当天 new listings；不等同于提交时间，未发现更早的同一成果公开记录）
- 版本日期：v1，Thu, 17 Dec 2026 18:58:00 UTC（arXiv submission history）
- arXiv ID：2612.29424；DOI：10.48550/arXiv.2612.29424
- 原始论文：https://arxiv.org/abs/2612.29424（v1：https://arxiv.org/abs/2612.29424v1）
- 代码/数据：https://lab.einsia.ai/frontiercutbench/；https://github.com/Einsia/FrontierCutBench；https://huggingface.co/datasets/Einsia/FrontierCutBench
- 证据：论文摘要及可访问的正文；以下数值为作者报告，未经独立复现。

## 一句话结论
以真实编辑交付物和真值确定性分层设计职业 benchmark，允许可执行验证与主观专家评价共存。

## 真正新增的内容与核心方法
225 个真实视频任务、9 类，涵盖基础后期、参考复刻/精剪、长片剪辑、Code2Video 与开放创作。输入视频/素材，要求成品与适用任务的可编辑工程；L1 以程序化确定真值评分，L2 参考约束加独立缺陷扣分，L3 基于证据 rubric，输出 0–100，先验媒体完整性与任务合规。素材按同源录制分组预防泄漏。

## 原文实验结果
13 个 Agent 均低于 60/100；创作代码通常优于真实素材长程剪辑。表 4 人–分数配对偏好一致 70.8%，人–人 72.7%，但类别差异明显。

## 证据质量与局限
非唯一答案及审美差异使分数不是客观唯一真值；完整素材申请制，仅非商业评测，版权不同；剪辑一个职业垂直领域，不能代表所有专业任务。

## 最接近的相关工作
近邻：短视频编辑、长视频叙事、程序动画单项基准；优势为原始文件与可编辑工作成果和分层评分。

## 可验证的下一步（分析建议，不是原文结论）
职业任务从真实 brief/源素材采样，建立任务族×难度×真值类型矩阵；硬约束验真先于专业 rubric，盲测专家与评分器一致性按任务族报告。
