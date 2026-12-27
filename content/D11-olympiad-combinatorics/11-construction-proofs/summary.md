---
title: 本章小结
---

- 一个求最大值或最小值的问题需要一个界限，以及一个达到该界限的例子。对于$n$个互不攻击的车，始终存在的最大空方格的边长为$\lfloor \sqrt{n - 1} \rfloor$（@prop:cons-rooks）。列块给出了这个界限，而将行号在$m$进制下的两位数字交换，就得到了例子。
- 归纳法是从一个更小的对象构建出一个对象。反射将$G_d$转化为$G_{d+1}$，即一张包含所有二进制词的表，表中相邻两个词只有一位不同（@prop:cons-gray）。德布鲁因图$D_k$的一条欧拉回路给出了一个长度为$2^k$的循环序列，其中每个长度为$k$的词恰好出现一次（@lem:cons-directed-euler，@thm:cons-de-bruijn）。
- 贪心规则在每一步都选取最好的选择。对于单位分数，它总能得到分母互不相同的结果（@prop:cons-egyptian）；对于硬币问题，它可能失效；对于图，它得到一个有$n/(\Delta + 1)$个顶点的独立集（@ex:cons-independent）。
- 一个算法就是对其输出存在性的证明。在三个盒子和四个盒子上做移动循环，会使硬币数量翻倍，并构建出由2组成的塔，这一过程达到 IMO 2010 的$2010^{2010^{2010}}$枚硬币（@lem:cons-double，@lem:cons-tower，@prop:cons-boxes）。两个盒子之间的变换会迫使周围卡片的盒子也随之确定，从而在 IMO 2000 中留下 12 种布局（@lem:cons-change，@prop:cons-magician）。
- 在最难的问题中，例子说明了界限必须恰好取到哪里。在 IMO 2023 中，每组行 $2^t$ 到 $2^{t+1} - 1$ 对应一个红圈，恰好达到由各行和得到的界限$\lfloor \log_2 n \rfloor + 1$（@lem:cons-ninja-sum，@prop:cons-japanese）。在 IMO 2018 中，Amy 使用一半的站点，Ben 以四个站点为周期作答，两人都得到 100（@prop:cons-stones）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $G_d$ | 长度为$d$的二进制反射格雷码 | @sec:cons-induction |
