---
title: 闭集、极限点与孤立点
---

::: definition def:mtop-closed-set (闭集)
一个集合$F \subseteq X$是$X$的**闭集**，当且仅当它的补集$X \setminus F$是开集。此时我们也说$F$是$X$中的**闭集**。
:::

::: lean def:mtop-closed-set
:::

区间$[a, b]$是$\mathbb{R}$的一个闭集，因为它的补集是开集$(-\infty, a)$与$(b, \infty)$的并集。每个闭球$\overline{B}(x, r)$都是一个闭集。若$d(x, y) > r$，则以$y$为中心、半径为$s = d(x, y) - r$的球不包含$\overline{B}(x, r)$：任取一点$z$满足$d(y, z) < s$，则有$d(x, z) \ge d(x, y) - d(y, z) > r$。同样的论证适用于$r = 0$，因此每个仅含一个点的集合$\{x\}$都是闭集。

开与闭不是相反的概念。区间$[0, 1)$在$\mathbb{R}$中既不是开集，也不是闭集。集合$\emptyset$和$X$既开又闭；在离散度量下，每个集合都既开又闭，因为它的补集是开集。对@thm:mtop-open-set-algebra取补集，利用德摩根定律（@prop:sets-de-morgan-families），就得到闭集的规则。

::: corollary cor:mtop-closed-set-algebra (闭集的交集与并集)
集合$\emptyset$和$X$是闭集。任意一族闭集的交集是闭集，有限多个闭集的并集是闭集。
:::

::: lean cor:mtop-closed-set-algebra
:::

再次，“有限”很重要：闭区间$[1/n, 1]$的并集$(0, 1]$遗漏了它的极限点$0$。每一个有限集合都是闭集，因为它是单点集的有限并集。

## 闭集与极限

闭区间$[0, 1]$保持其序列的极限，补集定义所刻画的正是这一性质。

::: theorem thm:mtop-closed-sequential (闭集保留其极限点。)
集合$F \subseteq X$是闭集，当且仅当它具有如下性质：若对每个$n$都有$x_n \in F$，且$x_n \to x$在$X$中收敛，则$x \in F$。
:::

::: proof
设$F$为闭集，且设$x_n \in F$满足$x_n \to x$。假设$x \notin F$。$F$的补集是开集，因此存在一个球$B(x, r)$避开$F$。但当$n$充分大时，有$x_n \in B(x, r)$，且$x_n \in F$。这导致矛盾，所以$x \in F$。

反过来，设$F$具有该性质，且$x \notin F$。我们证明存在一个以$x$为中心的球，不包含$F$。若不然，则每个球$B(x, 1/n)$都包含$F$中的一个点$x_n$。于是$d(x_n, x) < 1/n$，因此$x_n \to x$，由该性质可得$x \in F$，矛盾。所以$F$的补集是开集，$F$是闭集。
:::

::: lean thm:mtop-closed-sequential
:::

该定理把关于补集中所有点的问题，转化为关于序列的问题，而第二种形式往往更容易检验（@fig:mtop-closed-limit）。一个集合是否为闭集，可能取决于度量，如下例所示。

::: figure fig:mtop-closed-limit {fig=n3-mtop-closed-limit width=0.55}
一个平面内的闭集$F$，其边界用实线表示，因为它属于$F$。序列$x_n$在$F$中收敛于边界的点$x$，且$x$位于$F$中。点$y$在$F$外部，其周围存在一个不与$F$相交的球。
:::

::: example ex:mtop-closed-depends (对一种度量是闭集、对另一种度量不是闭集的集合)
设$F$是在$[0, 1]$上满足$f(0) = 0$的连续函数$f$的集合。在一致距离$d_\infty$下，集合$F$是闭集。若$f_n \in F$且$d_\infty(f_n, f) \to 0$，则$|f(0)| = |f(0) - f_n(0)| \le d_\infty(f_n, f) \to 0$，所以$f(0) = 0$。在@prop:ms-l1-distance的$L^1$距离$d_1$下，集合$F$不是闭集。函数$f_n(x) = \min(nx, 1)$属于$F$，而常值函数$1$不属于。它们图像之间的区域是一个三角形，所以$d_1(f_n, 1) = \tfrac{1}{2n} \to 0$。
:::

## 聚点与孤立点

::: definition def:mtop-limit-point (聚点)
设$A \subseteq X$。若每个球$B(x, r)$都包含$A$中不同于$x$的点，则点$x \in X$是$A$的**极限点**。
:::

::: lean def:mtop-limit-point
:::

::: definition def:mtop-isolated-point (孤立点)
一个点$a \in A$是$A$的**孤立点**，当某个球$B(a, r)$内除了$a$外不含$A$的其他点。
:::

::: lean def:mtop-isolated-point
:::

$A$的极限点不必在$A$中，$A$中的每一个点要么是$A$的极限点，要么是$A$的孤立点。在$\mathbb{R}$中，$[0, 1]$中的每一个点都是$(0, 1)$的极限点。$\mathbb{Z}$中的每一个点都是$\mathbb{Z}$的孤立点，且$\mathbb{Z}$没有极限点。每个实数都是$\mathbb{Q}$的极限点。在离散度量中，没有任何集合有极限点。

::: example ex:mtop-limit-isolated (一个集合的聚点与孤立点)
令$A = [0, 1) \cup \{2\} \cup \{ 4 - \tfrac1n : n \ge 1 \}$代入$\mathbb{R}$。$A$的聚点是$[0, 1]$中的点以及点$4$。$A$的孤立点是$2$以及点$3, 3\tfrac12, 3\tfrac23, \dots$（@fig:mtop-limit-isolated）。点$1$和点$4$是不在$A$内的聚点。
:::

::: figure fig:mtop-limit-isolated {fig=n3-mtop-limit-isolated width=0.85}
在直线上的一组点$A = [0, 1) \cup \{2\} \cup \{ 4 - 1/n : n \ge 1 \}$。它的聚点是直线上的$[0, 1]$以及位于直线下方的点$4$。它的孤立点（以实心点标出）是$2$以及点$4 - 1/n$，这些点逐渐趋近于$4$。
:::

::: proposition prop:mtop-limit-point-sequence (由序列定义的极限点)
对$A \subseteq X$和$x \in X$，下列条件等价：

1. $x$是$A$的一个聚点；
2. 存在由$A \setminus \{x\}$中的点组成的序列，收敛于$x$；
3. 每个以$x$为中心的球都包含无穷多个$A$中的点。
:::

::: proof
从1到2：取$a_n \in A \cap B(x, 1/n)$满足$a_n \ne x$，则$a_n \to x$。从2到3：设$a_n \to x$满足$a_n \in A \setminus \{x\}$，并取$r > 0$。若$B(x, r)$只包含$A$的有限多个点，则正数$d(a_n, x)$只会取有限多个值，因而不可能趋于0。从3到1：包含无穷多个$A$中的点的球，必含有一个不同于$x$的点。
:::

::: lean prop:mtop-limit-point-sequence
:::

由@thm:mtop-closed-sequential及第2条可知，闭集包含它的所有极限点。反之，包含所有极限点的集合$F$是闭集：若$x_n \in F$且$x_n \to x$，则要么对某个$n$有$x_n = x$，要么由第2条，$x$是$F$的极限点。两种情况下都有$x \in F$。因此，一个集合是闭集，当且仅当它包含它的所有极限点。这是康托在1884年为数集给出的闭集的第一个定义。

::: check chk:mtop-closed-sets
1. 集合$\mathbb{Z}$、$\{1/n : n \ge 1\}$和$\{0\} \cup \{1/n : n \ge 1\}$中，哪些在$\mathbb{R}$中是闭集？分别求出每个集合的极限点。
2. 用序列证明：单位圆$\{ x \in \mathbb{R}^2 : x_1^2 + x_2^2 = 1 \}$在平面中是闭集。
3. 在$\ell^\infty$中，证明对每个$k$，满足$x_k \ge 0$的序列集合是闭集。
:::
