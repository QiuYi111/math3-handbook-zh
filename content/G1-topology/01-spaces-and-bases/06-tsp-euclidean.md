---
title: 链接：$\\mathbb{R}^n$的开集
---

本节将本章与 N2 中$\mathbb{R}^n$的开集联系起来。后续各章不依赖本节。

## $\mathbb{R}^n$的开集 {#sec:tsp-link-n2 link=N2}

N2 称集合$U \subseteq \mathbb{R}^n$为开集，是指它的每一点都是某个包含于$U$的球的球心（@def:open-set）。由@prop:top-unions-intersections，这些集合的并和有限交都是开集，且$\emptyset$和$\mathbb{R}^n$也是开集。因此它们构成$\mathbb{R}^n$上的一个拓扑，即标准拓扑，而球是它的一个基。

其他关于 N2 的概念与此章一致。@def:closed-set的闭集是开集的补集。@def:interior的内部是包含于该集合内的所有开集的并集，而@def:closure的闭包是围绕它的所有闭集的交集，如@prop:top-interior-closure所示。因此，本章关于拓扑空间的定理对$\mathbb{R}^n$也成立，其中 N2 的含义如上所述。

N2 也使用最大范数的球，这些球是开正方体。以某点为中心的每个欧几里得球都包含一个以该点为中心的正方体，而每个正方体又包含一个球。由@prop:tsp-finer-bases可知，这两个基生成同一个拓扑。当$n = 2$时，这些正方体是形如$(a, b) \times (c, d)$的开区间的乘积。

::: check chk:tsp-link-n2
1. 集合$\{(x, y) : x > 0\}$在$\mathbb{R}^2$的标准拓扑中是开集吗？找出一个包含$(1, 5)$且在其中的基集。
2. 半径小于$1$的球是否也构成$\mathbb{R}^n$标准拓扑的一个基？
:::
