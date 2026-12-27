---
title: 连通分支
---

空间有分离时，就会分成若干部分。本节找出最大的连通部分，再找出一种更粗的形式，使程序可以计算。

## 连通分支及其性质

::: definition def:mcon-component (连通分支)
设$X$为度量空间，设$x \in X$。$x$的**连通分支**是$X$中包含$x$的所有连通子集的并集$C(x)$。
:::

::: lean def:mcon-component
:::

::: theorem thm:mcon-components (连通分支)
设$X$为一个度量空间。

1. 每个连通分支$C(x)$都是连通的，且包含$x$的每个连通集都包含于$C(x)$。
2. 两个连通分支要么相等，要么不相交，因此连通分支构成$X$的划分。
3. $X$的每个连通子集都包含在一个连通分支中。
4. 每个连通分支都是闭集。若有有限多个连通分支，则每个连通分支也是开集。
:::

::: proof
*第一部分。* 集合$\{ x \}$是连通的，因此$C(x)$是若干具有公共点$x$的连通集的并集。由@prop:mcon-unions可知它是连通的。第二个结论来自定义。

*第二部分。* 假设$z \in C(x) \cap C(y)$。由@prop:mcon-unions可知，集合$C(x) \cup C(y)$是连通的。它包含$x$，因此由第一部分它包含于$C(x)$，并且$C(y) \subseteq C(x)$。同样，$C(x) \subseteq C(y)$。每个点$x$都在它自己的连通分支中，因此连通分支覆盖$X$。

*第三部分。* 包含点$x$的连通集$A$，由第一部分包含于$C(x)$。

*第四部分。* 由@prop:mcon-closure可知，$C(x)$的闭包是连通的，且它包含$x$。所以它包含于$C(x)$，因而$C(x)$是闭集。若有有限多个连通分支，则其中一个连通分支的补集是其余连通分支的并集。它是有限个闭集的并集，因此是闭集。所以该连通分支是开集。
:::

::: lean thm:mcon-components
:::

@fig:mcon-components展示了一个有三个连通分支的集合。

::: figure fig:mcon-components {fig=n3-mcon-components width=0.75}
一个有三个连通分支的集合：区域$C_1$、圆$C_2$和线段$C_3$。每个都是连通集，并且该集合中没有任何连通子集同时与其中两个相交。
:::

一个空间连通，当且仅当它至多有一个连通分支。连通分支是“存在连通集同时包含$x$和$y$”这一关系的等价类。由第1、2部分可知，这个关系是等价关系。

::: example ex:mcon-open-line (直线上的开集)
设$U \subseteq \mathbb{R}$为开集。点$x \in U$的连通分支$C(x)$是连通的，因此由@thm:mcon-intervals可知它是区间。它是开集：对$y \in C(x)$，存在$r > 0$使得$(y - r, y + r) \subseteq U$，且该区间与$C(x)$相交，因此由@prop:mcon-unions和第一部分它包含于$C(x)$。所以$U$是若干个不相交开区间的并。每个开区间都包含一个有理数，且不同的区间包含不同的有理数。因此有可数多个。
:::

@thm:mcon-components的最后一部分需要有限多个连通分支。在下一个例子中，每个连通分支都是一个点，但没有一个点是开集。

## 完全不连通空间

::: definition def:mcon-totally-disconnected (完全不连通空间)
一个度量空间称为**完全不连通**，当它的每一个连通分支都是一个点。
:::

::: lean def:mcon-totally-disconnected
:::

等价地，没有连通子集包含两个或更多点。子空间$Y \subseteq X$的连通子集$A$作为$X$的子集是连通的，因为它具有相同的度量。我们在例子中用到这一点。

::: example ex:mcon-totally-disconnected (完全不连通空间)
1. 空间$\mathbb{Q}$是完全不连通的。连通集$A \subseteq \mathbb{Q}$是$\mathbb{R}$的连通子集，因此它是区间。若它包含两个点$x < y$，就会包含二者之间的无理数。
2. 康托集$C$是完全不连通的。$C$的连通子集都是区间，而由@thm:cpt-cantor-set可知，$C$不包含正长度的区间。
3. 带有超度量的空间，例如@def:cmpl-p-adic-numbers的$\mathbb{Q}_p$，是完全不连通的。设$A$包含两个点$x \ne y$，并设$r = d(x, y)$。由@thm:ms-ultrametric-balls可知，开球$B = B(x, r)$的每个点都是它的球心。因此两个这样的开球要么相等，要么不相交，而$B$的补集是若干个半径为$r$的开球的并集。所以$B$既开又闭，它包含$x$但不包含$y$。所以$(A \cap B, A \setminus B)$是$A$的分离。
4. 由@ex:mcon-not-connected可知，带有离散度量的空间是完全不连通的。
:::

在$\mathbb{Q}$和康托集中，连通分支不是开集。所以完全不连通空间可以有非孤立点。康托集是紧的，没有孤立点，且是完全不连通的。布劳威尔定理说，每个具有这三个性质的非空紧度量空间都与康托集同胚。本书不证明该定理。

## 小步长链

另一种分割空间的方法是考察其各个部分之间的距离。

::: definition def:mcon-epsilon-chain (ε-链)
设$\varepsilon > 0$。度量空间$X$中从$x$到$y$的一条**ε-链**是指由$X$中的点$x = x_0, x_1, \dots, x_m = y$组成的有限序列，且对$k = 1, \dots, m$，有$d(x_{k-1}, x_k) < \varepsilon$。
:::

当一条ε-链连接$x$与$y$时，记作$x \sim_\varepsilon y$。这是一个等价关系：链可以反向，两条链也可以首尾相接。它的等价类是$X$的[ε-连通分支]{.idx}。

::: proposition prop:mcon-epsilon-chain (连通空间中的链)
设$\varepsilon > 0$。度量空间$X$的每个ε-连通分支都是开集也是闭集。若$X$连通，则它的任意两点都可由一条ε-链相连。
:::

::: proof
设$E$是$x$的ε-连通分支。若$y \in E$且$d(y, z) < \varepsilon$，则从$x$到$y$的链再接上$z$，是从$x$到$z$的链。所以$B(y, \varepsilon) \subseteq E$，且$E$是开集。$E$的补集是其余ε-连通分支的并集，因此是开集，从而$E$是闭集。若$X$连通，则$E = X$由@prop:mcon-two-values可知。
:::

由@thm:mcon-components的第一部分可知，每个连通分支都是连通的，因此由该命题可知，它包含于某一个ε-连通分支中。该命题的逆命题不成立。$\mathbb{Q}$的任意两点，对每个$\varepsilon$，都可由一条步长小于$\varepsilon$的有理数的ε-链相连，但$\mathbb{Q}$不连通。对紧空间，逆命题成立（@exr:mcon-epsilon-chains）。

程序可以计算有限点集的ε-连通分支。把这个有限点集看作一个图：两点距离小于$\varepsilon$时相邻，ε-连通分支就是这个图的连通分支。并查集森林记录目前找到的各个类。每个类是一棵树，由它的根节点命名。

::: algorithm alg:mcon-epsilon-chains (有限点集的ε-连通分支)
1. 给定度量空间中的点$p_1, \dots, p_n$和$\varepsilon > 0$
2. 作出$n$个类$\{ p_1 \}, \dots, \{ p_n \}$，并设$c = n$
3. 对每一对$i < j$
4. | 若$d(p_i, p_j) < \varepsilon$且$p_i$、$p_j$在不同的类中
5. | | 合并这两个类，并把$c$减少$1$
6. 返回这些类及其个数$c$
:::

所有点对处理完后，两点属于同一类，当且仅当有一条由相邻点组成的链连接它们，因此这些类就是ε-连通分支。Go 程序如下逐个处理点对。调用`f.union(i, j)`合并$i$和$j$所在的类，并报告它们原先是否在不同的类中。

```go file=examples/N3/components/components.go region=chains
for j := i + 1; j < len(pts); j++ {
    if Dist(pts[i], pts[j]) < eps && f.union(i, j) {
        count-- // two ε-components merge into one
    }
}
```

该程序检查所有点对，因此其工作量随$n^2$增长。对于直线上按递增顺序排列的点，只需比较相邻点，测试检验了两种方法在$300$个随机点上结果一致。

这些测试还在@sec:cpt-cantor-set康托尔构造中步长为$10$的区间的$2^{11}$个端点处运行该程序。第$j$步的两个区间相距至少$3^{-j}$。所以当$3^{-(j+1)} < \varepsilon \le 3^{-j}$且$j < 10$时，长度至少为$3^{-j}$的空隙保持张开，较小的空隙闭合，共有$2^j$个ε-分支。当$\varepsilon \to 0$时，这个数目无界增长，这与康托尔集完全不连通的事实相符。@exr:mcon-epsilon-components-compute把该程序应用到其他集合的样本上。

::: check chk:mcon-components
1. 求$\{ x \in \mathbb{R} : \sin x \ne 0 \}$的分量。
2. $\mathbb{Z}$的组成部分是什么？$\mathbb{R} \setminus \mathbb{Z}$的组成部分是什么？
3. 求 $\{ 0, 1, 3, 7 \} \subseteq \mathbb{R}$ 在 $\varepsilon = 1.5$、$2.5$ 和 $5$ 中的 ε-分量。
:::
