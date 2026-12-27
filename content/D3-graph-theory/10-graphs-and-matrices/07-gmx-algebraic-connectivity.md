---
title: 代数连通性
---

拉普拉斯特征值$\mu_1$总是 0，而$\mu_2 > 0$当且仅当$G$连通。M. Fiedler 指出，$\mu_2$的大小衡量了$G$的连通程度 [@fiedler1973]。它的特征向量可以找到一个好位置，把图切成两部分。

## 第二个拉普拉斯特征值

::: definition def:gmx-algebraic-connectivity (代数连通性)
图$G$的**代数连通性**是它第二小的拉普拉斯特征值$\mu_2$。$G$的一个 **Fiedler 向量**是$L$对应于$\mu_2$的特征向量。
:::

::: lean def:gmx-algebraic-connectivity
:::

由@thm:laplacian-components可知，特征值0的重数等于$L$的$G$的连通分支个数。因此，$\mu_2 > 0$当且仅当$G$是连通的。向量$\mathbf{1}$是$\mu_1 = 0$的特征向量，故可取$\mathbf{1}/\sqrt n$作为$L$的一组正交归一特征向量基的首个向量。其余向量张成与$\mathbf{1}$正交的向量空间。如同@eq:gmx-rayleigh-sum中，将特征值顺序反转，我们得到
$$ \mu_2 = \min \left\{ \frac{\sum_{ij \in E} (x_i - x_j)^2}{\sum_i x_i^2} : \mathbf{x} \ne \mathbf{0}, \ \sum_i x_i = 0 \right\} , $$ {#eq:gmx-fiedler-min}
且最小值恰好在 Fiedler 向量处取到。与$\mathbf{1}$正交的向量$\mathbf{x}$把顶点排在一条直线上；当边长相对于顶点的分布较小时，这个商值也较小。

$\mu_2$的某些值可由@prop:gmx-spectra-examples推出，因为对$k$-正则图有$\mu_i = k - \lambda_i$：

- $K_n$有$\mu_2 = n$；
- 立方体$Q_d$和彼得森图都有$\mu_2 = 2$；
- 圈$C_n$有$\mu_2 = 2 - 2\cos(2\pi/n)$；
- 星图$K_{1,n-1}$的拉普拉斯谱为$0$、$1$（重数$n - 2$）和$n$，所以$\mu_2 = 1$。

路$P_n$不是正则图。它的拉普拉斯特征值为$2 - 2\cos(\pi j/n)$（$j = 0, \dots, n - 1$），对应特征向量为$x_v = \cos((2v - 1)\pi j/(2n))$。验证如下：令$x_0 = x_1$，$x_{n+1} = x_n$；于是端点处的方程就变成了内部顶点处的方程。因此$\mu_2(P_n) = 2 - 2\cos(\pi/n)$，大约是$\pi^2/n^2$。

## 代数连通性与顶点连通性

::: theorem thm:gmx-fiedler (Fiedler 界) {lean="none: needs the algebraic connectivity and the vertex connectivity; the proof is long"}
如果$G$不是完全图，则$\mu_2 \le \kappa(G)$。
:::

::: proof
设$S$是一个含$\kappa(G)$个顶点的分离集，把$V - S$分成两个非空集合$X$和$Y$，二者之间没有边。令$\mathbf{x}$在$X$上取$|Y|$，在$Y$上取$-|X|$，在$S$上取 0。则$\sum_i x_i = |X||Y| - |Y||X| = 0$。在@eq:gmx-fiedler-min中，只有从$X$到$S$以及从$Y$到$S$的边对分子有贡献。这样的边分别至多有$|X||S|$条和$|Y||S|$条，所以
$$ \sum_{ij \in E} (x_i - x_j)^2 \le |S| \big( |X||Y|^2 + |Y||X|^2 \big) = |S| \sum_i x_i^2 . $$
:::

由 Whitney 不等式（@thm:kcon-whitney-inequality），每个非完全图都满足$\mu_2 \le \kappa \le \kappa' \le \delta$。星图满足$\mu_2 = \kappa = 1$，所以这个界是精确的。圈$C_n$满足$\kappa = 2$和$\mu_2 \to 0$，所以$\mu_2$可以比$\kappa$小得多。

## 将图割成两部分

对于顶点集合$X$，设$e(X, \bar X)$为从$X$到其补集的边数。等周数是
$$ h(G) = \min \left\{ \frac{e(X, \bar X)}{|X|} : 0 < |X| \le n/2 \right\} . $$
$h(G)$小，意味着存在一个小割，能切下一大部分，这就是瓶颈。[离散 Cheeger 不等式]{.idx}比较了$h(G)$与$\mu_2$。

::: theorem thm:gmx-cheeger (离散 Cheeger 不等式) {lean="none: the discrete Cheeger inequality is not in Mathlib; the proof is long"}
对于每一个图 $G$，$\mu_2 \le 2h(G)$。如果 $G$是 $k$-正则，则 $h(G) \le \sqrt{2k\mu_2}$。
:::

我们只证明前半部分。设$X$达到最小值，且$s = |X|$，并令$\mathbf{x} = \mathbf{1}_X - \frac{s}{n}\mathbf{1}$。则$\sum_i x_i = 0$，且$x_i - x_j$在从$X$到$\bar X$的边上取$\pm 1$，在其他边上取 0。所以由@eq:gmx-fiedler-min得到
$$ \mu_2 \le \frac{e(X, \bar X)}{s(n - s)/n} \le \frac{2\,e(X, \bar X)}{s} = 2h(G) , $$
因为$n - s \ge n/2$。后半部分更难；我们只陈述而不证明，D22 会再讨论它 [@alon1986]。两者合起来说明：一个图没有瓶颈，当且仅当$\mu_2$不小。若图的度数有界，且$\mu_2$与 0 有正的距离，这种图称为[扩张图]{.idx}。

后半部分的证明也给出了一种方法。按顶点的 Fiedler 向量分量大小排序，并取前$j$个顶点构成的所有$n - 1$个集合中最好的一个作为$X$。这就是谱划分。@fig:gmx-fiedler在一个有两个簇的图上演示了这一方法。

::: figure fig:gmx-fiedler {fig=d3-gmx-fiedler width=0.85}
左：一个有两个簇的图，每簇有七个顶点，两簇之间由两条边相连。顶点的颜色表示其 Fiedler 向量分量的正负。右：按大小排序后的 Fiedler 向量分量。在该排序中，分量的符号会改变，并出现一次很大的跳跃；这一位置正好把两簇之间的两条边切断。
:::

::: check chk:gmx-algebraic-connectivity
1. 由拉普拉斯谱计算$K_{1,3}$的$\mu_2$，并与$\kappa$比较。
2. 对含偶数$n$个顶点的路$P_n$，找出一个集合$X$，使其满足$h(P_n) \le 2/n$。将结果与$\mu_2(P_n)$及@thm:gmx-cheeger的前半部分作比较。
3. 为什么@thm:gmx-fiedler对$K_n$不成立？
:::
