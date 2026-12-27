---
title: 逐点收敛
---

设$X$是集合，$Y$是拓扑空间。所有映射$X \to Y$的集合$Y^X$是$Y$的若干副本的乘积，$X$的每个点对应一个副本；到$x$处因子的投影就是把$f \mapsto f(x)$的映射。所以$Y^X$具有@def:spq-product的乘积拓扑。

::: definition def:fsp-pointwise (逐点收敛拓扑)
$Y^X$上的**逐点收敛拓扑**就是乘积拓扑。它的子基本开集是满足$x \in X$且$U$在$Y$中开集的集合$\{ f : f(x) \in U \}$。当$X$和$Y$是空间时，连续映射的集合$C(X, Y)$赋予子空间拓扑。
:::

::: lean def:fsp-pointwise
:::

$f$的基邻域固定有限多个点$x_1, \dots, x_k$和开集$U_i \ni f(x_i)$，它由满足对每个$i$有$g(x_i) \in U_i$的映射$g$组成。映射$g$的图像必须穿过$k$个窗口，其他位置不受限制（@fig:fsp-pointwise）。

::: figure fig:fsp-pointwise {fig=g1-fsp-pointwise width=0.7}
在$\mathbb{R}^{[0, 1]}$上的逐点收敛拓扑中，$f$的一个基邻域。它固定三个点$x_1, x_2, x_3$，并在每个值$f(x_i)$周围取一个开区间。映射$g$穿过这三个窗口，因此属于该邻域，尽管它在这些点之间与$f$相差很远。
:::

这个名称来自下一个命题；把其中的滤子换成网时，该命题就是@lem:tych-projection。

::: proposition prop:fsp-pointwise-product (乘积中的收敛性)
$Y^X$中的网$(f_i)$在逐点收敛拓扑下收敛于$f$，当且仅当对每个$x \in X$都有$f_i(x) \to f(x)$在$Y$中成立。
:::

::: lean prop:fsp-pointwise-product
:::

@exr:fsp-pointwise-product要求证明这一点。连续映射的逐点极限不一定连续，因此一般说来$C(X, Y)$不是$Y^X$的闭子集。定义在$[0, 1]$上的映射$f_n(x) = x^n$就是N3（@ex:nsp-two-failures）中的例子。它们逐点收敛到一个映射：该映射在$[0, 1)$上取$0$，在$1$处取$1$（@fig:fsp-power）。

::: figure fig:fsp-power {fig=g1-fsp-power width=0.55}
在$[0, 1]$上对$n = 1, 2, 4, 8, 16$的映射$x^n$。在每一点$x < 1$，其值趋于$0$；而在$x = 1$处它们都是$1$。逐点极限在$1$处跳跃。该序列中没有哪个映射的图像能在整个区间上保持在极限的$1/4$以内。
:::

空间$\mathbb{R}^{[0, 1]}$赋予此拓扑时不是第一可数的，序列无法刻画它的闭集。贝尔在他的学位论文中证明，连续函数序列在$[0, 1]$上的逐点极限在某个稠密集的点处连续[@baire1899]。在$\mathbb{Q}$上取$1$、其他地方取$0$的函数处处不连续，所以在$C([0, 1], \mathbb{R})$中没有序列逐点收敛于它。但它属于$C([0, 1], \mathbb{R})$的闭包，因为这个闭包是整个$\mathbb{R}^{[0, 1]}$（@exr:fsp-closure-dense）。由@thm:fil-closure-nets，有一个连续函数网收敛于它。所以在函数空间中，第八章的网是必需的。

::: check chk:fsp-pointwise
1. 在$\mathbb{R}^{\mathbb{R}}$中，以逐点收敛为拓扑时，序列$f_n(x) = x/n$是否收敛？收敛到什么？
2. 序列$f_n = n \cdot \mathbf{1}_{\{ 1/n \}}$在$[0, 1]$上是否逐点收敛？该序列在$1/n$处为$n$，其余位置为$0$。
3. 集合$\{ f \in \mathbb{R}^{[0, 1]} : f(0) \le f(1) \}$在逐点收敛拓扑中是闭集吗？
:::
