# WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?

- 收录方向：职业／专业工作 Benchmark
- 作者：Zhang, Yuxuan；Xie, Yiwen；Cao, Haoxiang；Li, Shaoyong；Zhang, Hao；Song, Dingjie；Miao, Junwen；Qu, Tianlin；Bai, Xinyang；Wu, Yuxuan；Liang, Jiarong；Cai, Songcheng；Shang, Qiulin；Lin, Qiqi；Zhu, Rui-Jie；Wei, Cong；Ning, Ruoxi；Wu, Ziyang；Wang, Yubo；Luo, Cheng；Xue, Haowen；Chen, Yanfu；Qiu, Yulin；Zhu, Liya；Wu, Zonglin；Zhu, Yipeng；Qin, Xinrui；Chen, Xiangchao；Zhao, Zelin；Huang, Zining；Wang, Yueyang；Jin, Zehao；Deng, Wenlong；Zhang, Jingyuan；Gao, Mingyang；Ding, Jingzhe；Qu, Xingwei；Shi, Jiajun；Wu, Keming；Jiang, Ziyan；Gu, Weicheng；Wu, Xian；Ma, Xueguang；Ma, Wentao；Lu, Yi；Zhang, Yuyu；Lin, Jimmy；Duan, Haodong；Meng, Rui；Zhang, Ge；Jiang, Dongfu；Chen, Wenhu；Nie, Ping；Yan, Shen；Allen, Kelsey R.
- arXiv 首次公告：2026-12-24
- 版本：v1，arXiv 提交于 2026-12-23（UTC）
- 原文：https://arxiv.org/abs/2612.39766
- DOI：https://doi.org/10.48550/arXiv.2612.39766
- 项目、代码或数据：https://github.com/TIGER-AI-Lab/WebsiteBench

## 一句话结论

用隐藏的状态与多步交互检查拆开网页观察、行为复现和状态持久化。

## 核心方法与新增内容

70 个专家建设和复核的全栈站点，Agent 经浏览器观察参考实现并交付离线站点。46,916 个隐蔽测试覆盖视觉、单页、交互和重启后的持久化。

## 原文实证

八个模型整体测试通过率 7.3%–26.1%；最高分模型单页响应 71.2%，交互流程 21.8%；人工探索轨迹的干预仅在 18 个站点测量。

## 证据质量与局限

专家构建的站点与真实上线网站存在差异，统一时限和工具条件会影响排名。

## 相关工作

WebArena 衡量在既有网站操作；ProgramBench 也使用黑盒探索，但交付对象与评分不同。

## 可验证的下一步

分别落档是否见过所需证据、是否完成工作流和是否能在重启后复现终态。
