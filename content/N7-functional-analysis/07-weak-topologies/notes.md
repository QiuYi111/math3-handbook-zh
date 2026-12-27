---
title: 补充阅读
---

## 历史

希尔伯特在1906年关于积分方程的第四篇通讯中，对无穷多变量的有界形式使用了弱收敛 [@hilbert1906]。里斯在1909年证明，$C[a, b]$上的有界泛函是斯蒂尔切斯积分 [@riesz1909]，于是第7.4节的弱*收敛变成了有界变差函数的收敛。赫利在1912年证明，有界的单调函数列有子列逐点收敛 [@helly1912]。结合里斯定理，这就是@prop:wtop-sequential在$C[a, b]^*$上的一种形式。

巴拿赫在1932年的书中研究了序列的弱收敛和泛函的弱*收敛，并证明：可分空间上的有界泛函列有弱*收敛的子列 [@banach1932]。马祖尔在1933年证明，闭凸集可以与它外面的点分离，并由此得出闭凸集的性质 [@mazur1933]。蒂科诺夫在1935年证明，紧空间的乘积是紧的 [@tychonoff1935]。

戈德斯坦在1938年证明，单位球的像在二重对偶的单位球中弱*稠密 [@goldstine1938]。阿劳古在1940年证明，对偶空间的单位球弱*紧 [@alaoglu1940】。克赖因和米尔曼在同一年证明，对偶空间中的弱*紧凸集是它极点的闭凸包 [@kreinmilman1940]。德布兰热在1959年给出了第7.7节斯通-魏尔斯特拉斯定理的证明 [@debranges1959]。

## 后续内容

第9章说明，紧算子把弱收敛序列映成范数收敛的序列。第11章给交换巴拿赫代数的特征集赋予弱*拓扑，巴拿赫-阿劳古定理使它成为紧空间。第12章把弱拓扑和弱*拓扑归入局部凸空间。

第7.5节的不变测度是 N16 中遍历理论的起点。第7.6节的直接法是 N11 中椭圆方程弱解的第一步。

## 其他书籍

[@brezis2011, 第3章]讲解弱拓扑和弱*拓扑、巴拿赫-阿劳古定理、自反空间与可分空间，以及马祖尔引理，并给出极小化问题上的应用。[@folland1999, 第5.4节]按第7.5节的方式，用蒂科诺夫定理证明阿劳古定理。[@albiackalton2016, 第2章]证明关于$\ell^1$的舒尔定理。

数学库中，空间的弱拓扑表示为`WeakSpace`，对偶空间的弱*拓扑表示为`WeakDual`[@mathlib2026]。Banach-Alaoglu定理是`WeakDual.isCompact_closedBall`，其极形式为`WeakDual.isCompact_polar`，极集为`WeakDual.polar`。对于可分空间，`WeakDual.isSeqCompact_closedBall`给出了@prop:wtop-sequential的序列紧性。闭凸包是`closedConvexHull`，一个集合的极值点是`Set.extremePoints`。Krein-Milman定理是`closure_convexHull_extremePoints`，其中`IsCompact.extremePoints_nonempty`保证了极值点的存在。数学库将其表述为在每一类局部凸Hausdorff空间中成立，包含@thm:wtop-krein-milman的两种情形。
