---
title: 子基与序拓扑
---

一个基必须满足交集法则。一个子基不必满足，但它仍能确定一个拓扑。

::: definition def:tsp-subbasis (子基)
集合$X$上的**子基**是$X$的一族子集$\mathcal{S}$。由$\mathcal{S}$生成的拓扑，就是由$\mathcal{S}$中元素的所有有限交$S_1 \cap \dots \cap S_k$（其中$k \ge 0$）组成的族$\mathcal{B}$所生成的拓扑。当$k = 0$时，空交就是$X$。
:::

::: lean def:tsp-subbasis
:::

::: proposition prop:tsp-subbasis-generates (子基生成拓扑)
$\mathcal{S}$中元素的有限交集组成的族$\mathcal{B}$是一个基。它生成的拓扑，是$X$上包含$\mathcal{S}$的最粗拓扑。
:::

::: proof
基的性质1成立，因为$X \in \mathcal{B}$。两个有限交集的交集仍是有限交集，所以取$B_3 = B_1 \cap B_2$时性质2成立。包含$\mathcal{S}$的拓扑，必定包含其中元素的每个有限交集，从而也包含这些交集的所有并。由@thm:tsp-basis-criterion，这些并就是所生成拓扑中的开集。
:::

::: lean prop:tsp-subbasis-generates
:::

::: definition def:tsp-order-topology (序拓扑)
设$X$是一个至少含两个点的集合，带有全序$<$。$X$上的**序拓扑**是由开射线$(a, \to) = \{x : x > a\}$和$(\leftarrow, b) = \{x : x < b\}$（其中$a, b \in X$）组成的子基生成的拓扑。
:::

::: lean def:tsp-order-topology
:::

有限交集构成的基包含射线、$X$和开区间$(a, b)$。若$X$有最小元$m$，则区间$[m, b) = (\leftarrow, b)$是开集。在$\mathbb{R}$上，开区间构成一个基，所以序拓扑就是标准拓扑。在$\mathbb{Z}$上，每个$\{n\} = (n - 1, n + 1)$都是开集，所以序拓扑是离散拓扑。

::: example ex:tsp-ordered-square (有序正方形)
按字典序排列正方形$[0, 1]^2$：若$s < s'$，则$(s, t) < (s', t')$为$s = s'$且$t < t'$。带有这种序拓扑的空间称为有序正方形。若$p_1 < q_1$，则从$p$到$q$的区间是由垂直线段组成的带状区域，两端各有一个半开线段。若$t < u$，则从$(s, t)$到$(s, u)$的区间是垂直线段$\{s\} \times (t, u)$（@fig:tsp-ordered-square）。因此，对每个$s$，集合$\{s\} \times (0, 1)$都是开集，而且这些是互不相交的非空开集，共有不可数多个。可数个集合族只能与其中可数个相交，所以有序正方形没有可数基，这与平面上的$[0, 1]^2$不同。
:::

::: figure fig:tsp-ordered-square {fig=g1-tsp-ordered-square width=0.7}
有序正方形中的两个开区间。左图：当$p_1 < q_1$成立时，从$p$到$q$的区间。右图：从$(s, t)$到$(s, u)$的区间，它是一条垂直线段。
:::

::: example ex:tsp-omega-one (小于$\omega_1$的序数)
设$\omega_1$为第一个不可数序数，给可数序数的集合$[0, \omega_1)$赋予序拓扑。后继序数$\beta + 1$是孤立的：$\{\beta + 1\} = (\beta, \beta + 2)$是开集。序数$0$也是孤立的，因为$\{0\} = [0, 1)$。极限序数$\lambda$不是孤立的。包含$\lambda$的每个开集都包含一个区间$(\beta, \lambda]$，其中$\beta < \lambda$，因此包含无穷多个比它小的序数。所以极限序数是$[0, \omega_1)$的极限点。这个空间将在第5章和第6章中再次出现。
:::

::: check chk:tsp-subbases
1. 射线$(a, \infty)$作为子基，在$\mathbb{R}$上生成什么拓扑？闭射线$[a, \infty)$和$(-\infty, b]$生成什么拓扑？
2. 在$[0, \omega_1)$中，极限序数构成的集合是闭集吗？
3. 序列$(1/2 + 1/n, 0)$在有序正方形中收敛吗？如果收敛，收敛到哪个点？
:::
