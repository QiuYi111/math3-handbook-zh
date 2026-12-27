---
title: 邻域与序列
---

本节中$X$是一个拓扑空间。

::: definition def:tsp-neighbourhood (邻域)
一个集合$N \subseteq X$是点$x$的**邻域**，当且仅有一个开集$U$满足$x \in U \subseteq N$。
:::

::: lean def:tsp-neighbourhood
:::

一个邻域不必是开集，如@fig:tsp-neighbourhoods所示。在度量空间中，$N$是$x$的邻域当且仅当它包含一个球$B(x, r)$。

::: figure fig:tsp-neighbourhoods {fig=g1-tsp-neighbourhoods width=0.9}
左边：开集$U$满足$x \in U \subseteq N$，所以$N$是$x$的邻域。右边：闭正方形$S$不是它边上一点$x$的邻域，因为每个以$x$为圆心的圆盘都会离开$S$。
:::

集合$U$是开集，当且仅当它是自身每一点的邻域。若$U$是开集，就取$U$本身。反之，对每个$x \in U$选一个开集$U_x$使$x \in U_x \subseteq U$成立。于是$U$是各集合$U_x$的并，所以是开集。

设$\mathcal{N}(x)$为$x$的邻域族。它具有四个性质。

1. $X \in \mathcal{N}(x)$，以及对每个$N \in \mathcal{N}(x)$的$x \in N$。
2. 如果$N \in \mathcal{N}(x)$和$N \subseteq M$，那么$M \in \mathcal{N}(x)$。
3. 如果 $N, M \in \mathcal{N}(x)$，那么 $N \cap M \in \mathcal{N}(x)$。
4. 每个$N \in \mathcal{N}(x)$都包含一个$M \in \mathcal{N}(x)$，且后者是自身每一点的邻域。

性质3：取两个开集的交集。性质4：取$M$为定义中的开集$U$。反之，满足这四个性质的族恰好来自唯一一个拓扑，所以拓扑也可以由它的邻域给出。豪斯多夫就是从邻域出发的（@exr:tsp-hausdorff-axioms）。

## 收敛序列

::: definition def:tsp-convergence (收敛序列)
一个序列$(x_n)$在$X$中**收敛**于一点$x$，当且仅当对于$x$的每一个邻域$N$，都存在一个$n_0$，使得对所有$n \ge n_0$都有$x_n \in N$。那么$x$就是该序列的**极限**，记作$x_n \to x$。
:::

::: lean def:tsp-convergence
:::

在度量空间中，每个关于$x$的球都是一个邻域，且每个邻域都包含一个球，因此这是@def:mtop-limit。在一般空间中，极限不一定唯一。在不离散拓扑中，每个点的唯一邻域是$X$，因此每个序列都收敛到每个点。在西尔皮尼克空间中，常数序列$1, 1, 1, \dots$收敛到$1$和$0$。

@thm:mtop-closed-sequential的一半在每个空间中都成立。设$F$是闭集，对所有$n$有$x_n \in F$，且$x_n \to x$。若$x \notin F$，则$X \setminus F$是$x$的邻域，不含任何$x_n$。所以$x \in F$。另一半不成立。

::: proposition prop:tsp-cocountable-sequences (可数补拓扑中的序列)
给$\mathbb{R}$赋予可数补拓扑。序列收敛于$x$当且仅当对所有大的$n$有$x_n = x$。
:::

::: proof
从某一项开始为常数的序列收敛。反之，设$x_n \to x$。集合$C = \{ x_n : x_n \ne x \}$是可数的，所以$U = \mathbb{R} \setminus C$是开集，且$x \in U$。于是对所有大的$n$有$x_n \in U$，从而$x_n = x$。
:::

因此，在这个空间中，每个集合$A$都包含$A$中序列的极限。不过，闭集只有$\mathbb{R}$和可数集，而$[0, 1]$不是闭集。它的闭包是$\mathbb{R}$，因为每个非空开集的补集都是可数的，且与$[0, 1]$相交。在这里，序列无法求出闭包。第8章用网和滤子取而代之，它们能求出闭包。

::: check chk:tsp-neighbourhoods
1. 在$\mathbb{R}$中，$[0, 1]$是$1/2$的邻域吗？是$1$的邻域吗？$\mathbb{Q}$是$0$的邻域吗？
2. 求序列 $0, 1, 0, 1, \dots$在西尔皮尼克空间中的所有极限。
3. 在离散拓扑中，哪些序列收敛？
:::
