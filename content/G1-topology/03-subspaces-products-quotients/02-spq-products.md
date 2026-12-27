---
title: 乘积
---

平面是乘积$\mathbb{R} \times \mathbb{R}$，它的开集是开矩形的并。一般地，对空间$X$和$Y$，满足$U$在$X$中开且$V$在$Y$中的集合$U \times V$构成$X \times Y$上的一个基，依据@thm:tsp-basis-criterion，因为它们覆盖$X \times Y$，并且
$$ (U \times V) \cap (U' \times V') = (U \cap U') \times (V \cap V') . $$
它们生成的拓扑称为$X \times Y$的积拓扑。对一族因子，我们通过投影来定义它。

::: definition def:spq-product (积拓扑)
设$(X_i)_{i \in I}$是一族拓扑空间，$\prod_{i \in I} X_i$是满足$x_i \in X_i$的族$x = (x_i)_{i \in I}$的集合，$p_j(x) = x_j$是投影映射。**积拓扑**是投影映射$p_j$的初始拓扑。它的一个子基是形如$p_j^{-1}(U_j)$的集合族，其中$U_j$在$X_j$中开。
:::

::: lean def:spq-product
:::

有限个基本开集的交是集合$\prod_i U_i$，其中每个$U_i$是开的，且除有限多个$i$外都有$U_i = X_i$。这些集合构成一个基。所以基本开集只限制有限多个坐标，其余坐标不受限制，如图@fig:spq-product-basis(b)所示。对两个因子，基本开集族是集合$U \times V$，所以这个定义与上面的定义一致。

::: figure fig:spq-product-basis {fig=g1-spq-product-basis width=0.95}
(a) 平面中$U \times V$是包含$p$的开矩形，它包含在以$p$为中心的一个圆盘内，又包含一个更小的圆盘，所以矩形和圆盘给出相同的开集。(b) $\mathbb{R}^\omega$中的点$x$，画成每个$\mathbb{R}$的副本上的一个点。$x$的每个基本开集把坐标$1$、$2$和$4$限制在区间内，其余坐标不受限制。
:::

对度量空间，积拓扑就是积度量所诱导的拓扑。$X \times Y$中$d_\infty$-球（@def:ms-product-metric）是两个球的乘积，即$B(x, r) \times B(y, r)$。所以$d_\infty$的每个开集都是基本开集$U \times V$的并。反过来，每个$U \times V$对$d_\infty$都是开的。因此，赋予通常拓扑的$\mathbb{R}^n$是$n$个$\mathbb{R}$的乘积。

由定义，投影是连续的，初始拓扑具有@thm:tmap-initial-universal的普遍性质。

::: theorem thm:spq-product-universal (映射到一个乘积空间)
映射$f \colon Z \to \prod_i X_i$连续，当且仅当每个坐标$f_i = p_i \circ f$都连续。
:::

::: lean thm:spq-product-universal
:::

所以，到$\mathbb{R}^n$的映射在它的$n$个坐标都连续时连续。若$f \colon Z \to X$和$g \colon Z \to Y$连续，则$z \mapsto (f(z), g(z))$也连续。若$f \colon X \to X'$和$g \colon Y \to Y'$连续，则$f \times g \colon (x, y) \mapsto (f(x), g(y))$也连续，它的坐标是$f \circ p_1$和$g \circ p_2$。对角映射$X \to X \times X$，即$x \mapsto (x, x)$，是嵌入：它在像上的逆是$p_1$的限制。

闭包与投影也表现良好。

::: proposition prop:spq-product-closure (乘积中的闭包)
对于子集$A_i \subseteq X_i$，乘积中$\prod_i A_i$的闭包是$\prod_i \overline{A_i}$。特别地，闭集的乘积是闭集。
:::

::: lean prop:spq-product-closure
:::

@exr:spq-product-closure证明了这一点。投影将开集映射为开集。

::: proposition prop:spq-projection-open (投影是开映射)
每一个投影$p_j \colon \prod_i X_i \to X_j$都是开映射。
:::

::: proof
图像保持并集，因此只需取一个基本开集$W = \prod_i U_i$。如果某个$U_i$为空，则$W$为空。否则$p_j(W) = U_j$，它是开集。
:::

::: lean prop:spq-projection-open
:::

投影不一定是闭映射：平面中闭集$\{ xy = 1 \}$的投影是$\mathbb{R} \setminus \{ 0 \}$（@ex:tmap-projection）。乘积空间上还有一种自然的拓扑。

::: definition def:spq-box (盒拓扑)
$\prod_i X_i$上的**盒拓扑**是以所有集合$\prod_i U_i$为基的拓扑，其中每个$U_i$在$X_i$中都是开集。
:::

::: lean def:spq-box
:::

盒拓扑比积拓扑更细，当$I$有限时两者相同。对无限乘积，盒拓扑的开集太多，万有性质失效。设$\mathbb{R}^\omega$是可数个$\mathbb{R}$的乘积，即实数序列的集合。

::: proposition prop:spq-box-fails (对角映射与盒拓扑)
映射$d \colon \mathbb{R} \to \mathbb{R}^\omega$、$d(t) = (t, t, t, \dots)$在积拓扑下连续，在盒拓扑下不连续。
:::

::: proof
$d$的每个坐标都是恒等映射，因此由@thm:spq-product-universal知，$d$在积拓扑下连续。盒$B = \prod_{n \ge 1} (-1/n, 1/n)$在盒拓扑中是开集，并包含$d(0)$。对$t \ne 0$，取$n > 1/|t|$；则$t \notin (-1/n, 1/n)$，所以$d(t) \notin B$，如@fig:spq-box所示。因此$d^{-1}(B) = \{ 0 \}$，它在$\mathbb{R}$中不是开集。
:::

::: figure fig:spq-box {fig=g1-spq-box width=0.95}
盒子$\prod_n (-1/n, 1/n)$包含$\mathbb{R}^\omega$，每个坐标对应一个区间$n$。点$d(0.3) = (0.3, 0.3, \dots)$位于前三个区间内，并在$n = 4$处离开盒子。每个$d(t)$与$t \ne 0$都会在某个$n$处离开它。
:::

$d$的坐标都是连续的，所以盒拓扑不具有万有性质。这就是为什么积拓扑才是正确的选择，尽管盒拓扑看起来更简单。第九章给出第二个理由：紧空间的乘积在积拓扑下是紧的。

::: check chk:spq-products
1. 描述积空间$S \times S$的基本开集，其中$S$是西尔皮尼克空间，其开集为$\varnothing$、$\{ 1 \}$和$\{ 0, 1 \}$。
2. 证明在乘积拓扑下，加法运算$\mathbb{R} \times \mathbb{R} \to \mathbb{R}$是连续的。
3. $\{ (x_n) \in \mathbb{R}^\omega : |x_n| < 1 \text{ for all } n \}$在积拓扑中是否开？在盒拓扑中是否开？
:::
