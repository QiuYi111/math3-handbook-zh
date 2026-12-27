---
title: 信息不等式：汉、谢尔和组合中的熵
---

一个具有$m$条边的图最多有多少个三角形？一个有$N$个顶点且各顶点度数相等的图最多有多少个独立集？若$n$个人各只接受$n$个座位中的一部分，共有多少种坐法？独立集是指内部没有边的顶点集合。@fig:shea-cube显示了立方体 35 个独立集中的一个。

::: figure fig:shea-cube {fig=p5-shea-cube width=0.6}
立方图及其 35 个独立集之一，即填充的顶点。图的两侧分别画成圆和方，每条边都连接一个圆和一个方。
:::

这些是关于计数的问题，其中没有偶然性。本章用熵来解答它们。

方法始终相同。随机选择一个对象，各个对象被选中的概率相等。该选择的熵等于我们想要的数值的对数。然后将该对象分割成若干部分，并比较整体的熵与各部分熵之间的关系。为了进行这种比较，我们需要关于$H(X_S)$的不等式，其中$X_S$是索引集合为$S$的部分。

所有这些不等式都来自一个性质：新变量对一个列表的熵贡献，不超过对该列表某一部分的熵贡献。汉不等式和谢尔不等式都可以在几行推导中得到。对于许多计数问题，它们给出精确答案，或具有正确指数的答案。@sec:shea-beyond表明，这一性质并不能解释所有熵不等式。

## 目标

学完本章后，你可以：

- 用链式法则证明子模性、汉不等式和谢尔不等式；
- 用集合的投影大小来限制集合的大小，并选择集合及其权重；
- 在一个有$m$条边的图中，限制给定小图的副本数量；
- 跟随独立集和完美匹配界的熵证明，并说明这些证明为什么能揭示对象在选定顺序或随机顺序下的结构；
- 比较和或差的熵与其各项的熵；
- 检验一个定义在四个变量子集上的函数是否满足香农不等式，并解释仅满足这些不等式并不足以构成熵。

## 预备知识

第一章：@lem:entr-gibbs，@thm:entr-bounds，@def:entr-conditional，@thm:entr-chain-rule，@thm:entr-conditioning，@cor:entr-subadditivity，@prop:entr-functions。@sec:shea-beyond使用了第二章中$I(X; Y \mid Z)$的@def:mutu-information和@def:mutu-conditional的信息。

D1：@def:simple-graph、@def:degree、@def:graph-complete-path-cycle、@def:bipartite-graph、@def:perfect-matching、@def:col-clique-independent 和 @thm:derangement-count，其中 @prop:ie-derangement-limit 用于一道题目。N1：@thm:intermediate-value 和 @prop:jensen-finite，用于一道题目。N3：@thm:cpt-heine-borel 和 @thm:mcont-extreme-value。A2：阿贝尔群、子群和陪集。

和前面一样，所有字母表都是有限的，$\log$是以 2 为底的对数，$\ln$是自然对数。对于随机变量$p$，一个比特的熵是$h(p)$。图是简单有限的。它的顶点集是$V(G)$，边集是$E(G)$，$uv$是连接$u$和$v$的边。

程序位于`examples/P5/shearer/`。
