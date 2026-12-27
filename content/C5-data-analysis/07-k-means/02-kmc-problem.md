---
title: k均值问题
---

一个好的聚类，其点都靠近中心。k均值问题将这一点转化为一个要使其尽可能小的数值。

::: definition def:kmc-objective (k均值问题)
设$x_1, \dots, x_n \in \mathbb{R}^p$，且$1 \le k \le n$。对于非空的索引集$C$，其均值为$\bar x_C = \frac{1}{|C|} \sum_{i \in C} x_i$，且
$$ W(C) = \sum_{i \in C} \lVert x_i - \bar x_C \rVert^2 , $$
其中$W(\emptyset) = 0$。把数据划分为至多$k$个簇的划分$\mathcal{C} = \{C_1, \dots, C_k\}$的**簇内平方和**为$W(\mathcal{C}) = W(C_1) + \dots + W(C_k)$。对于$\mathbb{R}^p$中的中心$M = (m_1, \dots, m_k)$，我们也记作
$$ W(\mathcal{C}, M) = \sum_{j=1}^{k} \sum_{i \in C_j} \lVert x_i - m_j \rVert^2 . $$
**k 均值问题**要求找出这样的划分：它至多划分为$k$个簇，并且使$W(\mathcal{C})$的取值$W_k$最小。
:::

::: lean def:kmc-objective
:::

我们允许空簇，以便标签$\ell_i \in \{1, \dots, k\}$始终构成一个划分。这不会改变$W_k$，因为分裂一个簇永远不会使$W$增加，如下所示。

## 平均数是最佳中心

::: proposition prop:kmc-mean (均值最小化平方和)
设$y_1, \dots, y_m \in \mathbb{R}^p$的均值为$\bar y$。对任意$c \in \mathbb{R}^p$，
$$ \sum_{i=1}^{m} \lVert y_i - c \rVert^2 = \sum_{i=1}^{m} \lVert y_i - \bar y \rVert^2 + m \lVert \bar y - c \rVert^2 . $$ {#eq:kmc-mean}
所以$c = \bar y$是左边和取得最小值的唯一一点。
:::

::: proof
写出$y_i - c = (y_i - \bar y) + (\bar y - c)$，并展开平方：
$$ \lVert y_i - c \rVert^2 = \lVert y_i - \bar y \rVert^2 + 2 (\bar y - c)^{\mathsf T} (y_i - \bar y) + \lVert \bar y - c \rVert^2 . $$
对$i$求和。中间项给出$2 (\bar y - c)^{\mathsf T} \sum_i (y_i - \bar y) = 0$，因为$\sum_i y_i = m \bar y$。这就是@eq:kmc-mean。当$c \ne \bar y$时，其最后一项为正。
:::

::: lean prop:kmc-mean
:::

这就是方差的恒等式$E(Y - c)^2 = \operatorname{Var} Y + (EY - c)^2$，对点上的均匀分布成立。本章中它有三种用途。

第一，一个簇的平方和只取决于它内部的距离。把$c = x_l$代入@eq:kmc-mean，作用于$C$中的点，得到$\sum_{i \in C} \lVert x_i - x_l \rVert^2 = W(C) + |C| \lVert \bar x_C - x_l \rVert^2$。对$l \in C$求和，得到$2 |C| W(C)$，所以
$$ W(C) = \frac{1}{2 |C|} \sum_{i \in C} \sum_{l \in C} \lVert x_i - x_l \rVert^2 . $$ {#eq:kmc-pairs}
平方距离矩阵由 Gram 矩阵通过@thm:dmx-gram-distance得到。所以程序可以由平方欧几里得距离矩阵求出$W$，而不需要知道点的坐标。

第二，总平方和可以分解。设$\bar x$为所有点的均值，$T = \sum_i \lVert x_i - \bar x \rVert^2 = (n - 1) \operatorname{tr} S$，其中样本协方差为$S$。对每个簇把$c = \bar x$代入@eq:kmc-mean并相加：
$$ T = W(\mathcal{C}) + B(\mathcal{C}) , \qquad B(\mathcal{C}) = \sum_{j=1}^{k} |C_j| \, \lVert \bar x_{C_j} - \bar x \rVert^2 . $$ {#eq:kmc-total}
总和$T$不依赖于划分。所以使$W$最小的划分，也是其均值按簇的大小加权后离$\bar x$最远的划分。对标准化的企鹅数据，$T = 341 \cdot 4 = 1364$。@fig:kmc-opening中的簇有$W = 378.28$和$B = 985.72$，因此它们占了总和的 72.3%。

第三，对两个不相交的集合$A$和$B$中的点，分别把$c = \bar x_{A \cup B}$代入@eq:kmc-mean。这得到$W(A \cup B) \ge W(A) + W(B)$。所以把一个簇分开不会使$W$增大，并且$W_1 \ge W_2 \ge \dots \ge W_n = 0$。

## 给定中心时的最佳划分

::: definition def:kmc-voronoi (Voronoi 单元与划分)
设$M = (m_1, \dots, m_k)$为$\mathbb{R}^p$中的中心。$m_j$的 **Voronoi 单元**是
$$ V_j = \{ x \in \mathbb{R}^p : \lVert x - m_j \rVert \le \lVert x - m_l \rVert \text{ for } l = 1, \dots, k \} . $$
**Voronoi 分区**将$M$的点分配到$x_i$所属的簇$C_j$，该簇具有最小的$j$，且满足$x_i \in V_j$。因此，每个点都分配给最近的中心，若距离相等则选择索引较小的中心。我们记作
$$ \varphi(M) = \sum_{i=1}^{n} \min_{1 \le j \le k} \lVert x_i - m_j \rVert^2 . $$ {#eq:kmc-phi}
:::

::: lean def:kmc-voronoi
:::

不等式$\lVert x - m_j \rVert^2 \le \lVert x - m_l \rVert^2$可写成$2 (m_l - m_j)^{\mathsf T} x \le \lVert m_l \rVert^2 - \lVert m_j \rVert^2$。当$m_l \ne m_j$时，这是一个闭半空间，边界是到$m_j$和$m_l$距离相等的点组成的平面。所以$V_j$是至多$k - 1$个半空间的交，是一个凸多面体。在平面中，各单元的边界位于中心点对的垂直平分线上，如@fig:kmc-voronoi所示。

::: figure fig:kmc-voronoi {fig=c5-kmc-voronoi width=0.8}
六十个点均匀分布在矩形内，另画出三个中心$c_1 = (1.5, 1)$、$c_2 = (4.5, 1.5)$和$c_3 = (2.5, 3.2)$的 Voronoi 单元，这三个中心用大黑点表示。每个点都标有它所在的单元，三个单元分别包含 20、25 和 15 个点。空心方块是各单元中所含点的均值。关于这些中心的代价为$W(\mathcal{C}, M) = 89.59$，关于这些均值则降为$W(\mathcal{C}) = 81.07$。
:::

::: proposition prop:kmc-voronoi (给定中心时，Voronoi 划分是最佳的)
设$M = (m_1, \dots, m_k)$为若干中心。

1. 任何至多划分为$k$个簇的划分$\mathcal{C}$都满足$W(\mathcal{C}, M) \ge \varphi(M)$，且对$M$的 Voronoi 划分取等号。
2. $\varphi$在所有$M \in (\mathbb{R}^p)^k$上的最小值是$W_k$，且最优划分中各簇的均值能达到这个值。
:::

::: proof
第一部分中，比较一个点的项。如果 $x_i$ 包含在 $C_j$ 中，则其在 $W(\mathcal{C}, M)$ 中的项为 $\lVert x_i - m_j \rVert^2 \ge \min_l \lVert x_i - m_l \rVert^2$，其在 $\varphi(M)$ 中的项。Voronoi 分区将每个点与最近的中心关联，因此所有项一致。

对于第二部分，设 $\mathcal{C}$ 为任意划分，设 $M$ 为各簇的均值，空簇则任取一点。于是由第一部分得 $W(\mathcal{C}) = W(\mathcal{C}, M) \ge \varphi(M)$。所以对最优划分有 $W_k \ge \varphi(M)$。现在设 $M$ 为任意中心，设 $\mathcal{V}$ 为其 Voronoi 划分。由第一部分和 @prop:kmc-mean，对每个簇应用该结论，
$$ \varphi(M) = W(\mathcal{V}, M) \ge W(\mathcal{V}) \ge W_k . $$
两个不等式合并得到 $\min_M \varphi(M) = W_k$，在最优划分的各簇均值处取到。
:::

::: lean prop:kmc-voronoi
:::

在 @fig:kmc-voronoi 中，中心并非其所在单元的均值。把中心移到均值处，成本从 89.59 降到 81.07。新的中心产生新的单元，部分点会改变所属单元。@sec:kmc-lloyd 重复这两步，直到不再发生变化。

## 这个问题很难。

达斯古塔证明：当维度 $p$ 是输入的一部分时，带 $k = 2$ 的 k-means 问题是 NP 难的 [@dasgupta2008]。阿洛伊丝、德什潘德、汉森和波帕特给出了同一结论的简短证明 [@aloise2009]。因此，目前还不知道有这样的程序：对所有数据，它都能在关于 $n$ 和 $p$ 的多项式时间内找到 $W_2$。

一些特殊情况比较简单。在一条线上，$p = 1$，每个Voronoi区域都是一个区间，因此最优聚类是一组按排序顺序排列的连续点。对这些排序后的点进行动态规划，就能得到$W_k$，耗时$O(k n^2)$次操作。

::: check chk:kmc-problem
1. 直线上的三个点位于 0、1 和 5。用两种方法求划分 $\{0, 1\}, \{5\}$ 的 $W$：按均值计算，以及按 @eq:kmc-pairs 计算。
2. 证明当所有点都按同一向量移动时 $W(\mathcal{C})$ 不变，并证明当所有点都乘以数 $a$ 时，它乘以 $a^2$。
3. 两个中心是 $m_1 = (0, 0)$ 和 $m_2 = (2, 0)$。描述它们的 Voronoi 单元，并说明点 $(1, 5)$ 归入哪个单元。
:::
