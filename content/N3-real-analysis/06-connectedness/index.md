---
title: 连通性
---

N1 的介值定理指出：区间上的连续函数会取到其两个函数值之间的每一个值。该定理的证明用到了$\mathbb{R}$的完备性，而在有缺口的集合上（如$[0, 1] \cup [2, 3]$）它不成立。本章找出支撑该定理的区间所具有的性质。一个空间如果不能被分成两个不相交的非空开集，就称它是连通的，如@fig:mcon-opening所示。

::: figure fig:mcon-opening {fig=n3-mcon-opening width=1}
左边是平面中的一个连通集$A$。右边是由两部分组成的集合$B$。虚线圆盘$U$和$V$是开集且互不相交，每个圆盘各包含一部分，因此它们把$B$分开，所以$B$不连通。
:::

$\mathbb{R}$的连通子集是区间；连续映射把连通集映成连通集。这两点合起来，给出了每个度量空间中的介值定理。每个空间都分成它最大的连通部分，即连通分量。在$\mathbb{Q}$中、康托尔集中以及$\mathbb{Q}_p$中，这些部分都是单个的点。

另一种形式的性质要求任意两点都能用一条路径连接，即存在一个从$[0, 1]$出发的连续映射。这种形式更强，而在$\mathbb{R}^n$的开集上，两种形式一致。本章最后讲应用：连通性可以区分$\mathbb{R}$和$\mathbb{R}^2$这样的空间，也可以区分 T、O、X 这些字母，任何同胚都不能把它们互相变得一致。

## 目标

学完本章后，你可以：

- 判断一个集合是否连通，并对不连通的集合找出它的分离；
- 证明$\mathbb{R}$中的连通子集是区间，并由此推导出介值定理。
- 利用像、有公共点的并集和闭包来证明集合是连通的；
- 求一个集合的连通分量，并用程序求有限集合的ε-连通分量；
- 区分连通集与道路连通集，以拓扑学家的正弦曲线为例；
- 利用连通性和割点证明两个空间不同胚。

## 预备知识

第2章你需要开集和闭集、闭包，以及子空间的开集（@def:mtop-open-set，@def:mtop-closed-set，@def:mtop-closure，@thm:mtop-closure-limits，@prop:mtop-relatively-open）。第4章你需要紧集和康托尔集（@def:cpt-compact，@thm:cpt-cantor-set）。第5章你需要连续映射和同胚（@def:mcont-continuous，@thm:mcont-open-preimage，@def:mcont-homeomorphism，@def:mcont-topological-property）。N1 你需要上确界、区间和介值定理（@def:reals-supremum，@def:reals-interval，@thm:intermediate-value）。
