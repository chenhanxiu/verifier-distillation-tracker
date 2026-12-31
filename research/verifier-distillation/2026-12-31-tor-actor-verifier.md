# Trust, Override, or Refine? Rethinking Actor-Verifier Collaboration for GUI Grounding

- 作者：Zha, Qian；Zhao, Jiaxing；Wang, Hanwen；Liu, Shaoteng；Lei, Yuzhen；Liu, Shuangxue；Xie, Hongbin；Song, Xuan
- 首次公开（arXiv 首次公告批次）：2026-12-31；v1 提交日期：2026-12-30
- 原始论文：https://arxiv.org/abs/2612.48395 （arXiv:2612.48395v1）
- 公开代码/数据：暂未核实独立项目链接；以原文为准。
- 收录方向：主线 2：动作 Verifier
- 来源类型：公开预印本（同行评议状态未核实）

## 一句话结论

Verifier 不应总替换原动作；低覆盖需要搜新候选，替换则需相对原动作的证据优势。

## 新增内容与核心方法（原文）

TOR 从同一 verifier 的 top score 与位置精确比较提取两种信号；低 top score 多尺度搜索，否则 challenger 必须比原动作得分高固定 margin。评分证据为 GUI 指令、screenshots 和候选坐标。

## 可核实实验结果（原文报告）

ScreenSpot-Pro 600例：rerank 修复42处但破坏26处；双错350例中310例原候选无真目标。8 actors、4 desktop benchmark，平均准确率32.02→35.11%，搜索26.45%；等预算选择优于随机 +1.02 pp。

## 证据质量与局限

单步 GUI grounding 非完整轨迹，不证明行为执行和任务验收，阈值可能随分布变化。

## 最接近的公开相关方向

SeeClick、GUI-Actor、GUI-G2、候选 reranking；将覆盖不足与排序错误区分。

## 可复用设计或下一步实验（分析建议，并非论文结论）

把评分器的误改正确动作、正确修复、候选缺失分别报表；固定计算预算比较 abstain/search/override，按独立位置真值验证。
