---
title: VC 维与一致大数定律
---

样本落在某个固定集合中的比例接近该集合的概率。从数据中学习的程序需要对一个类中的所有集合同时满足这一条件，因为它在看到样本之后才选择集合。对某些类，最大误差趋于$0$，且对所有概率律有同一个速率。对另一些类，不存在这样的速率，误差可能停留在$1$。@fig:vcu-opening给出了这两类各一例。

::: figure fig:vcu-opening {fig=p8-vcu-opening width=1.0 panels=2}
在$[0, 1]$上均匀分布的点。(a) 半直线$(-\infty, t]$中$N = 20$个点（轴上的标记）的占比$F_N(t)$，以及它的概率$t$（细线）。误差在粗竖线处最大。(b) 在一个长样本的前$N$个点上，对所有半直线的最大误差（圆点），直线$1/\sqrt N$（虚线），以及对所有有限集合的最大误差（位于$1$的实线）。两个坐标轴都是对数刻度。
:::

一个整数就把这两种情况区分开了。一个集合类的 VC 维，是该类能够切出它的每一个子集的最大有限集合的大小。对半平面，它是$3$；对所有多边形，它是无穷大。证明分两步：先用随机符号去掉未知的概率律，然后只需计算样本上不同模式的个数。

## 本章目标

学完本章后，你可以：

- 用带随机符号的和来替代样本误差；
- 求一类集合的VC维，并给出证明。
- 给一个集合类从$N$个点中切出的子集个数定上界；
- 判断一个集合类是否满足一致大数定律，并给误差定上界；
- 用少数几个集合覆盖一个有限维的类；
- 当维度可能大于样本量时，给线性函数的误差定上界；
- 判断一个在样本上选为最优的规则；
- 计算有限类的增长函数和一个 Rademacher 平均。

## 预备知识

第 1 章：@prop:sgv-maximum。第 6 章：@def:rmn-covering，@prop:rmn-packing。P1：@thm:hoeffding，@thm:union-bound，@thm:chebyshev-inequality，@thm:borel-cantelli-first。P3：@prop:slaw-glivenko-cantelli，@prop:mart-azuma，@thm:mart-doob-lp。N6：@thm:lsp-holder。D1：@thm:choose-counts-subsets。第 5.6 节仅用于常数的比较。

本章中，$N$是样本量，$N(T, d, \varepsilon)$是三个参数给定的覆盖数。$A$的指示函数是$\mathbf{1}_A$，$A \mathbin{\triangle} A'$是恰好属于$A$和$A'$中一个的点所组成的集合。随机符号带下标，如$\varepsilon_1$；不带下标的$\varepsilon$是一个小数。所有对数都是自然对数。

程序在`examples/P8/vc/`中。
