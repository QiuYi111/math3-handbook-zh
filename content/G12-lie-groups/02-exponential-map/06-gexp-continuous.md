---
title: 连续同态
---

一个连续映射$f \colon \mathbb{R} \to \mathbb{R}$未必在任何点有导数。如果也满足$f(s + t) = f(s) + f(t)$，则$f(t) = f(1) t$：它首先对有理数$t$成立，然后由连续性推广到所有$t$。这同样适用于所有李群。乘积将连续性转化为光滑性。

::: theorem thm:gexp-continuous-smooth (连续同态是光滑的。) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
设$F \colon G \to H$是李群的连续同态。则$F$是光滑的。
:::

::: proof
*第1步：$H$中的平方根。* 在$H$和$\rho > 0$的李代数$\mathfrak{h}$上取一个范数，使$\exp$是从开球$B_{2\rho}$到某个开集上的同胚。令$V = \exp B_\rho$。我们断言，每个满足$X \in B_\rho$的$\exp X$在$V$中恰有一个平方根，即$\exp \frac{1}{2} X$。设$\exp K$且$K \in B_\rho$是它的一个平方根。则$\exp 2K = \exp X$，并且$2K$和$X$都在$B_{2\rho}$中。所以$2K = X$。

*第2步：$G = \mathbb{R}$的情形。* 设$\gamma \colon \mathbb{R} \to H$是连续同态。选取$t_0 > 0$，使得当$|t| \le t_0$时$\gamma(t) \in V$；再取$\gamma(t_0) = \exp(t_0 X)$，其中$t_0 X \in B_\rho$。元素$\gamma(t_0/2)$属于$V$，并且是$\gamma(t_0)$的平方根，因此它等于$\exp(t_0 X/2)$。由归纳法得$\gamma(t_0/2^m) = \exp(t_0 X/2^m)$，于是对所有满足$k \in \mathbb{Z}$和$m \ge 0$的$t = t_0 k/2^m$都有$\gamma(t) = \exp(tX)$。这些数在$\mathbb{R}$中稠密。由连续性，对所有$t$都有$\gamma(t) = \exp(tX)$。

*第3步：一般情况。* 设$E_1, \dots, E_n$为$\mathfrak{g}$的一个基。由第2步可知，存在$Y_i \in \mathfrak{h}$，使得对所有$t$都有$F(\exp tE_i) = \exp(tY_i)$。所以
$$ F\big( \exp(x_1 E_1) \cdots \exp(x_n E_n) \big) = \exp(x_1 Y_1) \cdots \exp(x_n Y_n) . $$ {#eq:gexp-second-kind-hom}
右边在$x$处光滑。由@prop:gexp-coordinates，$x_i$是$e$的邻域$U$上的坐标，因此$F$在$U$上光滑。对$g \in G$和$u \in U$，有$F(gu) = F(g) F(u)$，因此$F$在$gU$上光滑。
:::

::: example ex:gexp-circle-homs (圆的同态)
设$F \colon S^1 \to S^1$是连续同态。则$t \mapsto F(e^{it})$是连续同态$\mathbb{R} \to S^1$，因此它是某个$c \in \mathbb{R}$的$e^{ict}$。它取$2\pi$处的值为$1$，所以$c \in \mathbb{Z}$。$S^1 \to S^1$的连续同态是幂$z \mapsto z^c$，其中$c \in \mathbb{Z}$。
:::

::: corollary cor:gexp-unique-smooth (一种光滑结构) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
一个拓扑群至多有一个光滑结构，使其成为具有给定拓扑的李群。
:::

::: proof
设$G_1$和$G_2$是分别由这两种结构得到的李群。恒等映射$G_1 \to G_2$是同态，并且它在两个方向上都连续。由定理，它是微分同胚。
:::

对没有乘法的流形，这不成立：直线还有其他光滑结构，例如带有坐标图$t^3$（@prop:smf-cube-root）的结构。在这种结构下，加法在$(0, 0)$处不光滑，因为它变成$(u^{1/3} + v^{1/3})^3$。推论中必须给出拓扑。作为不带拓扑的群，$\mathbb{R}$和$\mathbb{R}^2$是同构的：由选择公理，二者都是$\mathbb{Q}$上的向量空间，且基的基数相同。

::: pitfall pit:gexp-abstract-homs (不是连续的同态)
群的底层群之间的同态未必连续。$\mathbb{R}$在$\mathbb{Q}$上的一个基给出加性映射$\mathbb{R} \to \mathbb{R}$，它们不是$t \mapsto ct$的形式。@exr:gexp-borel表明没有这样的映射是 Borel 可测的。
:::

::: check chk:gexp-continuous
1. 求所有从$\mathbb{R}$到正数乘法群$\mathbb{R}_{>0}$的连续同态。
2. 第2步在哪里用到了$\gamma$的连续性？请举出两处。
3. 每个连续同态$\mathbb{R}^2 \to S^1$是否光滑？列出它们。
:::
