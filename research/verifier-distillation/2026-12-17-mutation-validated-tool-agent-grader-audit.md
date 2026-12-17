# Red-Teaming the Grader: Mutation-Validated Constraint Checking for Tool-Agent Benchmarks

- 收录方向：短线
- 作者　Junha Jang
- 首次公开　2026-12-17（arXiv 新论文公告，北京时间）
- 版本　v1（arXiv 提交记录 2026-12-15 UTC）
- 原始论文　[arXiv:2612.25276](https://arxiv.org/abs/2612.25276)
- 代码与数据　[评测产物](https://github.com/Junha-Jang/nle-bench-artifact) · [审计材料](https://github.com/Junha-Jang/nle-bench-audit)

## 核心方法

对 800 个视频编辑场景的存档参考轨迹施加单点状态变更，检查终态评分器是否仍判通过，再用 Agent 按任务文字审查候选。保持执行数据固定，分别比较评分器文件与周边执行代码的变化。

## 原文结果与局限

记录 527 个候选点，部分确认为评分缺口，其他涉及参考轨迹修复或用户未指定的自由度。替换评分器文件后，482 条失败转成功，412 条成功转失败。固定该文件再改变周边代码，有 673 条判定变化。标注来自编码 Agent 且未独立人工验证，翻转数本身不能等同于纠正错误数。

## 可验证的下一步

冻结同一批轨迹，对人工确认的必要条件和允许变化项各造最小差异对，单列假通过及假失败。同步固定证据快照、Judge 版本和聚合代码，定位补证据后召回变化来自哪一层。
