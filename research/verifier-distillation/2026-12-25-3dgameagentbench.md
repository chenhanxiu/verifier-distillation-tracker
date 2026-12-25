# 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements

- 作者：Xiao, Yuanhang；Zhang, Weijia；Wang, Qiyi；Zhang, Dongming；Lian, Zetao；Chen, Ruiqi；Tian, Yuhang；Wang, Haozhe；Ren, Haotian；Lin, Honglin；Liao, Huanxuan；Xu, Zichen；Sun, Xiatao；Lu, Shuo；Yang, Yunyi；Tian, Juanxi；Chen, Runkun；Li, Liyang；Xia, Jianyong；Peng, Guangyue；Yang, Cheng；Wei, Fanjunduo；Guo, Shijie；Xu, Ellis；Hong, Qiuhe；Liang, Yanjie；Li, Chenxin；Xu, Ming；Li, Shubo；Xie, Zequn；Zhang, Haoyang；Jiang, Guanyu；Liang, Qiliang；Xu, Shuwen；Li, Haodong；Tang, Zhenheng；Zhao, Yanjun；Wang, Hao；Zhou, Xianpan；Chen, Dubing；Wang, Zihan；Wang, Weijie；Huang, Pyuyi Chufeng；Zhou, Yifan；Wang, Hongbo；Wang, Tianfu；Lin, Hongshan；He, Junwei；Pang, Jianye；Zhu, Junyi；Zhuang, Yunhao；Guan, Zenghao；Feng, Wei；Lv, Chunji；Zuo, Songhan；Huang, Xinyi；Li, Yuchen；Zhu, Xiuyuan；Ji, Zihao；Cai, Muzhen；Liang, Siyuan；Liu, Yuan；Wang, Hao；Xu, Haoning；Liu, Xuanyi；Li, Junlong；Yang, Wenkui；Zhang, Yuzhe；Gao, Liyang；He, Quan；Qiu, Siyuan；Li, Juntao；Wang, Yupu；Liu, Meng；Guo, Ziyi；Li, Dehan；Feng, Jun；Cui, Xiao；Wang, Chenyue；Shi, Junhao；Bai, Bizhe；Chen, Dongyang；Zhang, Jialin；Xu, Yuzheng；Jiang, Yifan；Zhong, Jiehang；Zhang, Diandian；Zhou, Donghao；Liang, Yanzhe；Huang, Chen；Sun, Yucong；Hu, Haojie；Jiang, Youxin
- 首次公开日期：2026-12-25（arXiv 新论文公告）
- 版本日期：v1，2026-12-24（UTC 提交；2026-12-25 公告）
- 原始论文：[arXiv:2612.41291](https://arxiv.org/abs/2612.41291)
- 代码/项目/数据：[https://3dgameagentbench.github.io/](https://3dgameagentbench.github.io/)
- 收录方向：主线 4｜职业及专业工作 Agent benchmark

## 一句话结论

以动态需求和版本化测试衡量游戏开发 Agent 的增量交付，同时识别只看最后一轮遗漏的回归。

## 新增内容与核心方法

65 个游戏、529 条需求，以版本化测试维护有效的既往要求；评估 25 种配置，辅以人类玩家对部分产物的成对比较。

## 原文实验结果

1525 份同时具早期和末次测试的构建中，末次全过的 53 份里 25 份未满足既往测试、16 份全部通过、12 份未确定；前两名排序发生反转。27 位玩家提供 2301 次成对比较。

## 证据质量与局限

准备好的起点和测试不能覆盖开放式开发及自由游戏体验；人工比较仅覆盖部分配置，未确定样本不能当作失败或成功。

## 最接近的相关工作

SWE-bench、游戏产物评测与长期回归测试；突出版本化需求验收。

## 可验证的下一步（分析建议，非论文原文结论）

为每个跨轮任务维护必须保持的历史约束及新增约束，分别报告末轮通过、历史一致通过和无法核验，避免误读整体通过。
