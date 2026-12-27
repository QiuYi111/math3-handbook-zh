---
title: 练习
---

::: exercise exr:spq-subspace-examples {level=1}
1. 证明：$\mathbb{Z}$作为$\mathbb{R}$的子空间，具有离散拓扑。
2. 设$A = [0, 1] \cup \{ 2 \}$，作为$\mathbb{R}$的子空间。证明$\{ 2 \}$和$[0, 1]$在$A$中既是开集又是闭集。$\{ 1 \}$是$A$中的开集吗？
:::

::: exercise exr:spq-open-subspace {level=1}
设$B \subseteq A \subseteq X$，其中$A$是$X$中的开集。证明：$B$是$A$中的开集，当且仅当$B$是$X$中的开集。举例说明当$A$不是开集时这一结论不成立。
:::

::: exercise exr:spq-three-factors {level=1}
1. 描述三个空间乘积$X \times Y \times Z$的基本开集。
2. 证明$(x, y, z) \mapsto ((x, y), z)$是从$X \times Y \times Z$到$(X \times Y) \times Z$的同胚。
:::

::: exercise exr:spq-edge-words {level=1}
对于带边字的正方形，数字$V - E + F$计算角的类别数$V$、粘合边与自由边的数目$E$以及一个面$F = 1$。

1. 求@fig:spq-gluing-words中四个正方形的$V$和$V - E + F$。
2. 画出边字为$a a^{-1} b b^{-1}$的正方形，并求$V - E + F$。像拉拉链一样将边$a$粘合，再将边$b$粘合。得到的是什么曲面？
:::

::: exercise exr:spq-product-closure {level=2}
证明@prop:spq-product-closure。首先说明：点$x$属于集合$S$的闭包，当且仅当$x$的每个基本开集都与$S$相交。
:::

::: exercise exr:spq-subspace-of-subspace {level=2}
设 $B \subseteq A \subseteq X$。证明 $B$作为 $A$的子空间的拓扑等于 $B$作为 $X$的子空间的拓扑。使用普遍性质 @thm:spq-subspace-universal，或开集的迹。
:::

::: exercise exr:spq-hausdorff-product {level=2}
称一个空间为豪斯多夫空间，当且仅当任意两个不同的点都有不相交的开邻域。第五章研究这类空间。

1. 证明豪斯多夫空间的子空间是豪斯多夫空间。
2. 证明豪斯多夫空间的积是豪斯多夫空间。
3. 证明$X$是Hausdorff空间当且仅当对角线$\{ (x, x) : x \in X \}$在$X \times X$中是闭集。
:::

::: exercise exr:spq-r-mod-q {level=2}
有理数群$\mathbb{Q}$通过平移作用于$\mathbb{R}$，而$\mathbb{R}/\mathbb{Q}$是由陪集$x + \mathbb{Q}$组成的集合。证明$\mathbb{R}/\mathbb{Q}$仅有的开集是$\varnothing$和整个空间。利用$\mathbb{Q}$在$\mathbb{R}$中稠密。
:::

::: exercise exr:spq-cone-suspension {level=2}
1. 证明锥体$C S^1$与闭圆盘$D^2$同胚，同胚映射为$(p, t) \mapsto (1 - t) p$。
2. 证明悬挂$S S^1$与球面$S^2$同胚。
:::

::: exercise exr:spq-translations {level=2}
设$G$是一个拓扑群。

1. 证明右平移$x \mapsto x g$和求逆映射$x \mapsto x^{-1}$都是$G$的同胚映射。
2. 证明子群$H$的闭包是子群。使用映射$(x, y) \mapsto x y^{-1}$和结论@prop:spq-product-closure。
:::

::: exercise exr:spq-lean {level=2 lean=true}
在 Lean 的 Mathlib 中，一族空间`X : ι → Type*`的积是类型`∀ i, X i`，并赋予积拓扑。类型按关系`r`取商得到`Quot r`，并赋予商拓扑。证明这两个事实，每个都按一种万有性质来证：

1. 一个映射`f : Z → ∀ i, X i`连续当且仅当每个映射`fun z => f z i`连续。
2. 映射`Quot.mk r : X → Quot r`连续。
:::

::: lean exr:spq-lean
:::

::: exercise exr:spq-quotient-universal {level=3}
证明@thm:spq-quotient-universal。最后一部分，先将第一部分应用于$f$和$g$，再应用于$g$和$f$。
:::

::: exercise exr:spq-box-fails {level=3}
设$x_k = (1/k, 1/k, 1/k, \dots)$在$\mathbb{R}^\omega$中。

1. 证明$x_k \to 0$在积拓扑中成立。更一般地，证明一个序列在积拓扑中收敛当且仅当它在每个坐标中收敛。
2. 证明$(x_k)$在盒拓扑下不收敛于$0$，并且在该盒拓扑中没有极限。
:::

::: exercise exr:spq-projective-plane {level=3}
设$D^2$是闭单位圆盘，边界圆上的点按$x \sim -x$（其中$x$在边界圆上）粘合，除此之外没有别的粘合。证明$D^2/{\sim}$与$\mathbb{R}P^2$同胚。利用从$D^2$到$S^2$上半部分的映射$(u, v) \mapsto (u, v, \sqrt{1 - u^2 - v^2})$。然后说明为何$D^2/{\sim}$就是字为$a b a b$的正方形。
:::

::: exercise exr:spq-closed-subgroup {level=3}
设$H$是拓扑群$G$的一个子群。

1. 证明当$H$为闭集时，集合$R = \{ (x, y) \in G \times G : x^{-1} y \in H \}$也是闭集。
2. 设$q \colon G \to G/H$为商映射。证明$q \times q \colon G \times G \to G/H \times G/H$是开集。
3. 推得当$H$为闭集时，$G/H$上的两个不同点具有不相交的开邻域。
:::

::: exercise exr:spq-two-origins {level=4 source=munkres2000}
若空间中的每一点都有一个同胚于$\mathbb{R}^n$的开邻域，就称这个空间为$n$维局部欧几里得空间。流形定义为具有可数基的连通豪斯多夫空间，并且是局部欧几里得的。

1. 证明具有两个原点的直线$L$是维数为$1$的局部欧几里得空间，并且具有可数基。
2. 证明$L$不是豪斯多夫空间，因此不是流形。
3. 证明将$x$分别映射到$q(x, 1)$和$q(x, 2)$的两个映射$\mathbb{R} \to L$都是连续的，它们在稠密集$\mathbb{R} \setminus \{ 0 \}$上相等，但在$0$处不同。为什么在映射到豪斯多夫空间的情形下不会发生这种情况？
:::

::: exercise exr:spq-tychonoff {level=4 source=tychonoff1930}
1930年，蒂霍诺夫研究了集合$S$中每一个元素对应的一个$I = [0, 1]$的复制的乘积$I^S$，其拓扑结构中基本开集仅对有限多个坐标进行限制。这就是乘积拓扑。

1. 证明：点列 $(f_k)$ 在 $I^S$ 中，即为映射序列 $S \to I$，在积拓扑下收敛于 $f$，当且仅当对每个 $s \in S$，都有 $f_k(s) \to f(s)$。
2. 设 $S = I$。证明连续映射集合 $I \to I$在 $I^I$中不闭：找出连续映射 $f_k$，它们在每一点都收敛到一个不连续的映射。
3. 证明：在$I^{\mathbb{N}}$的盒拓扑下，序列$f_k(n) = 1/k$没有极限，尽管它在每个点上都收敛。为什么这使积拓扑成为逐点收敛的拓扑？
:::
