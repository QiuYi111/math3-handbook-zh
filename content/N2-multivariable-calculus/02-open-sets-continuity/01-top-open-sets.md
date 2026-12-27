---
title: 开集与闭集
---

在直线上，开区间在其每个点的两侧都有空间，闭区间则包含其端点。在$\mathbb{R}^n$中，区间变为球，端点变为集合的边界。

::: definition def:open-ball (开球与闭球)
设 $\mathbf{a} \in \mathbb{R}^n$ 和 $r > 0$。以 $\mathbf{a}$ 为圆心、半径为 $r$ 的**开球**是集合
$$ B(\mathbf{a}, r) = \{ \mathbf{x} \in \mathbb{R}^n : \lVert \mathbf{x} - \mathbf{a} \rVert < r \} , $$
并且**闭球**是 $\overline{B}(\mathbf{a}, r) = \{ \mathbf{x} \in \mathbb{R}^n : \lVert \mathbf{x} - \mathbf{a} \rVert \le r \}$。
:::

::: lean def:open-ball
:::

在$\mathbb{R}$中，开球$B(a, r)$是区间$(a - r, a + r)$。在$\mathbb{R}^2$中，它是一个不含圆周的圆盘；在$\mathbb{R}^3$中，它是一个不含球面的实心球。该定义使用的是欧几里得范数。最大范数下的球是正方形或立方体，并且由@thm:norms-equivalent可知，某一种范数下的每个球都包含另一种范数下以同一点为中心的一个球。因此本章中所有只要求集合内含有某个球的概念，在$\mathbb{R}^n$上的各种范数下都是相同的。

::: definition def:open-set (开集)
一个集合$U \subseteq \mathbb{R}^n$是**开集**，如果对每个$\mathbf{a} \in U$，都存在一个$r > 0$，使得$B(\mathbf{a}, r) \subseteq U$。
:::

::: lean def:open-set
:::

::: definition def:closed-set (闭集)
一个集合$F \subseteq \mathbb{R}^n$是**闭集**，如果它的补集$\mathbb{R}^n \setminus F$是开集。
:::

::: lean def:closed-set
:::

半径$r$可能依赖于点的位置。在开圆盘边缘附近，半径必须很小，但永远不为0。

::: proposition prop:top-balls-open (开球是开集，闭球是闭集)
对于每一个$\mathbf{a} \in \mathbb{R}^n$和$r > 0$，球$B(\mathbf{a}, r)$是开集，球$\overline{B}(\mathbf{a}, r)$是闭集。
:::

::: proof
设 $\mathbf{x} \in B(\mathbf{a}, r)$ 和 $s = r - \lVert \mathbf{x} - \mathbf{a} \rVert > 0$。对于 $\mathbf{y} \in B(\mathbf{x}, s)$，三角不等式给出
$$ \lVert \mathbf{y} - \mathbf{a} \rVert \le \lVert \mathbf{y} - \mathbf{x} \rVert + \lVert \mathbf{x} - \mathbf{a} \rVert < s + \lVert \mathbf{x} - \mathbf{a} \rVert = r , $$
所以$B(\mathbf{x}, s) \subseteq B(\mathbf{a}, r)$。对于闭球，设$\mathbf{x}$是补集中的一个点，因此$\lVert \mathbf{x} - \mathbf{a} \rVert > r$，并设$s = \lVert \mathbf{x} - \mathbf{a} \rVert - r > 0$。对于$\mathbf{y} \in B(\mathbf{x}, s)$，
$$ \lVert \mathbf{y} - \mathbf{a} \rVert \ge \lVert \mathbf{x} - \mathbf{a} \rVert - \lVert \mathbf{x} - \mathbf{y} \rVert > \lVert \mathbf{x} - \mathbf{a} \rVert - s = r . $$
所以$B(\mathbf{x}, s)$位于补集中，而补集是开集。
:::

::: lean prop:top-balls-open
:::

::: example ex:top-open-closed-sets (开集、闭集或两者都不是)
1. 半平面$\{(x, y) : y > 0\}$是开集：对于满足$b > 0$的点$(a, b)$，球$B((a, b), b)$包含在它里面，因为该球内每一点都满足$|y - b| < b$。
2. 半平面$\{(x, y) : y \ge 0\}$是闭集，因为由同样的论证可知，它的补集$\{y < 0\}$是开集。
3. 集合$\{(x, y) : 0 < x \le 1\}$既不是开集也不是闭集。每个以$(1, 0)$为中心的邻域都包含具有$x > 1$的点，因此该集合不是开集。每个以$(0, 0)$为中心的邻域，作为补集中的一个点，都包含集合的点，因此补集也不是开集。
4. 单点集$\{\mathbf{a}\}$是闭集，因为它的补集是开集：对于$\mathbf{x} \ne \mathbf{a}$，球$B(\mathbf{x}, \lVert \mathbf{x} - \mathbf{a} \rVert)$不包含$\mathbf{a}$。
5. 整个空间$\mathbb{R}^n$和空集$\varnothing$都是开集也是闭集。空集是开集，因为它没有点可以检验。
:::

::: pitfall
“闭”不是“开”的反义词。一个集合可以是开集、闭集、既是开集又是闭集，或既不是开集也不是闭集，如@ex:top-open-closed-sets所示。要证明一个集合是闭集，可以证明它的补集是开集，或者使用@sec:top-sequences中的序列判别法。
:::

::: proposition prop:top-unions-intersections (并集和交集)
1. 任意一族开集的并是开集，有限个开集的交也是开集。
2. 任意一族闭集的交集是闭集，有限个闭集的并集是闭集。
:::

::: proof
1. 如果$\mathbf{a}$在并集中，则它在其中一个集合$U$中，且存在一个球$B(\mathbf{a}, r) \subseteq U$在并集中。如果$\mathbf{a}$在$U_1 \cap \dots \cap U_m$中，则存在若干个球$B(\mathbf{a}, r_i) \subseteq U_i$。半径最小的球$r = \min(r_1, \dots, r_m) > 0$位于每一个$U_i$中。
2. 交集的补集是补集的并集，交并的补集是补集的交集，根据德摩根定律（@prop:sets-de-morgan-families）。对补集应用第1部分。
:::

::: lean prop:top-unions-intersections
:::

“有限”很重要。开球 $B(\mathbf{0}, 1/k)$ 对于 $k = 1, 2, 3, \dots$ 的交集是 $\{\mathbf{0}\}$，它不是开集。闭球 $\overline{B}(\mathbf{0}, 1 - 1/k)$ 的并集是 $B(\mathbf{0}, 1)$，它不是闭集。

## 内部、闭包和边界

每个集合$A$都有一个最大的开子集，以及一个包含它的最小的闭集。$\mathbb{R}^n$中的点于是分为三类，如@fig:top-interior-boundary所示。

::: definition def:interior (内部)
如果存在一个球$B(\mathbf{a}, r)$包含于$A$，那么点$\mathbf{a}$是集合$A \subseteq \mathbb{R}^n$的[内点]{.idx}。**内部**$\operatorname{int} A$是$A$的所有内点组成的集合。
:::

::: lean def:interior
:::

::: definition def:closure (闭包)
集合$A \subseteq \mathbb{R}^n$的**闭包**$\overline{A}$是所有满足以下条件的点$\mathbf{a}$组成的集合：每个球$B(\mathbf{a}, r)$都含有$A$中的点。
:::

::: lean def:closure
:::

::: definition def:boundary (边界)
集合$A \subseteq \mathbb{R}^n$的**边界**是集合$\partial A = \overline{A} \setminus \operatorname{int} A$。点$\mathbf{a}$属于$\partial A$，当且仅当每个球$B(\mathbf{a}, r)$既含有$A$中的点，又含有$A$的补集中的点。
:::

::: lean def:boundary
:::

::: figure fig:top-interior-boundary {fig=n2-interior-boundary width=0.6}
一个平面内的集合$A$及三个点。围绕内部点$\mathbf{a}$的一个小圆盘包含于$A$中。围绕边界点$\mathbf{b}$的每一个小圆盘既与$A$相交，也与其补集相交。围绕点$\mathbf{c}$的一个小圆盘不与$A$相交，因此$\mathbf{c}$不在闭包中。
:::

对于平面内的开单位圆盘$D = B(\mathbf{0}, 1)$，$\operatorname{int} D = D$，它的闭包是闭圆盘$\overline{B}(\mathbf{0}, 1)$，边界是单位圆。闭圆盘具有相同的内部、闭包和边界。一个集合的边界也可以很大。设$A$为平面上两个坐标都是有理数的点的集合。因为有理数是稠密的（@thm:reals-rationals-dense），所以每个球既含有$A$中的点，也含有不在$A$中的点。因此，$\operatorname{int} A = \varnothing$，$\overline{A} = \mathbb{R}^2$和$\partial A = \mathbb{R}^2$。

::: proposition prop:top-interior-closure (内部和闭包)
设 $A \subseteq \mathbb{R}^n$。则：

1. $\operatorname{int} A$是开集，且$A$内的每一个开集都包含于$\operatorname{int} A$；
2. $\overline{A}$是闭集，且每个包含$A$的闭集也包含$\overline{A}$；
3. $A$恰好在$A = \operatorname{int} A$时是开集，恰好在$A = \overline{A}$时是闭集。
:::

::: proof
1. 设$\mathbf{a} \in \operatorname{int} A$，且$B(\mathbf{a}, r) \subseteq A$。由@prop:top-balls-open，$B(\mathbf{a}, r)$中的每一点$\mathbf{x}$都有一个球$B(\mathbf{x}, s) \subseteq B(\mathbf{a}, r) \subseteq A$，因此$\mathbf{x} \in \operatorname{int} A$。于是$B(\mathbf{a}, r) \subseteq \operatorname{int} A$，且$\operatorname{int} A$是开集。若$U \subseteq A$是开集，则$U$中的每一点都有一个球包含于$U$，因而包含于$A$，故$U \subseteq \operatorname{int} A$。
2. 点不属于$\overline{A}$，当且仅当存在一个以它为中心的球不与$A$相交，即包含于补集$A^c$中。因此，$\overline{A}$的补集是$\operatorname{int}(A^c)$，由第1部分知它是开集，所以$\overline{A}$是闭集。若$F \supseteq A$是闭集，则$F^c$是包含于$A^c$的开集，由第1部分得$F^c \subseteq \operatorname{int}(A^c)$，从而$\overline{A} \subseteq F$。
3. 若$A$是开集，则在第1部分中取$U = A$得$A \subseteq \operatorname{int} A$，而$\operatorname{int} A \subseteq A$总是成立。反之，由第1部分知$A = \operatorname{int} A$是开集。关于闭集的结论同理可由第2部分推出。
:::

::: lean prop:top-interior-closure
:::

::: check chk:top-open-sets
1. 集合$\{(x, y) : x^2 + y^2 < 1, \ x \ne 0\}$是开集吗？是闭集吗？
2. 求区间$[0, 1) \times \{0\}$在$\mathbb{R}^2$中的内部、闭包和边界。
:::
