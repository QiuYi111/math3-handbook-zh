---
title: 补充阅读
---

## 历史

1884 年，Giulio Ascoli 研究了区间上的曲线族，发现了后来称为等度连续的条件 [@ascoli1884]。1895 年，Cesare Arzelà 也研究了这个条件 [@arzela1895]。他们的定理是关于序列的陈述，本章中的拓扑是后来才出现的。1899 年，René Baire 的博士论文研究了连续函数的点态极限 [@baire1899]，最早暗示点态收敛仅用序列不够。

Ralph Fox 在 1945 年的一篇短文中引入了紧开拓扑 [@fox1945]。他要求映射空间上的拓扑使同伦等同于路径，如@prop:fsp-homotopy-paths所示。紧开拓扑对局部紧的定义域成立，Witold Hurewicz 曾问他其他定义域的情况。Fox 证明：对可分度量定义域，除非定义域局部紧，否则没有这样的拓扑。Richard Arens 在 1946 年研究了同一拓扑，称之为$k$-拓扑 [@arens1946]。他证明，对局部紧空间，它是使求值映射连续的最粗拓扑（@exr:fsp-arens-paper）。"curry" 一词来自逻辑学家 Haskell Curry，他在组合逻辑中使用单变量映射。

## 后续去向

G5 用环路的同伦类构造基本群，@prop:fsp-homotopy-paths让它把环路的同伦看作环路空间中的路径。指数律对某些非局部紧空间不成立。因此，代数拓扑常用紧生成空间；对这类空间，修改后的乘积和修改后的紧开拓扑使指数律对所有空间成立。N7 用带 sup 范数的$C(K)$作为巴拿赫空间的第一个例子，Ascoli 定理给出它的紧集以及积分方程中的紧算子。F6 把指数律$C(X \times Y, Z) \cong C(X, C(Y, Z))$解读为伴随，若某范畴中此律对所有对象成立，则该范畴是笛卡尔闭范畴。

## 其他书籍

Munkres 在第七章第 45 至 47 节讨论点态收敛与紧收敛、紧开拓扑和 Ascoli 定理 [@munkres2000]。Engelking 在第 2.6 节讨论点态收敛的拓扑，在第 3.4 节讨论紧开拓扑，包括指数律和 Ascoli 定理 [@engelking1989]。在 Mathlib 中，类型`C(X, Y)`带有紧开拓扑`ContinuousMap.compactOpen`；当目标空间是度量空间时，紧收敛拓扑是`ContinuousMap.compactConvergenceUniformSpace`[@mathlib2026]。求值映射是`continuous_eval`，指数律的两半是`ContinuousMap.curry`和`ContinuousMap.uncurry`；当$X$与$Y$都局部紧时，`Homeomorph.curry`是指数律的同胚。同伦是`ContinuousMap.Homotopy`，第 5 节的定理以`ArzelaAscoli.isCompact_closure_of_isClosedEmbedding`和`BoundedContinuousFunction.arzela_ascoli`出现。
