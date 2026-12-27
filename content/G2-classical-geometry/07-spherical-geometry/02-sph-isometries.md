---
title: 球面的等距变换
---

球面的变换保持所有距离。本节证明：这些变换就是正交矩阵，且每个变换至多是三个反射的乘积。

::: definition def:sph-isometry (球面的等距变换)
**球面的等距变换**是映射$f : S^2 \to S^2$，使得对$S^2$中所有的$x$和$y$都有$d(f(x), f(y)) = d(x, y)$。
:::

::: lean def:sph-isometry
:::

因为$d(x, y) = \arccos \langle x, y \rangle$且 arccos 是单射，所以球面上的映射$f$是等距映射，当且仅当它保持内积：对所有的$x$和$y$，都有$\langle f(x), f(y) \rangle = \langle x, y \rangle$。

## 反射

以$n$为极点的大圆$C$位于与$n$垂直的平面内。$\mathbb{R}^3$关于该平面的反射是 Householder 矩阵$I - 2 n n^{\mathsf{T}}$。

::: definition def:sph-reflection (关于大圆的反射)
关于以$n$为极点的大圆$C$的**反射**是映射
$$\sigma_C(x) = x - 2 \langle x, n \rangle n$$
从$S^2$到$S^2$。
:::

::: lean def:sph-reflection
:::

映射$\sigma_C$固定$C$上的每个点，并且$\sigma_C \circ \sigma_C$是恒等变换。它是一个行列式为$-1$的正交矩阵，因此保持内积，是等距变换。对于赤道，有$\sigma_C(x_1, x_2, x_3) = (x_1, x_2, -x_3)$。

::: lemma lem:sph-swap (交换两个点的反射)
设$x \ne y$是$S^2$上的点，设$C$是以$n = (x - y)/|x - y|$为极点的大圆。则$\sigma_C(x) = y$且$\sigma_C(y) = x$。$S^2$上的点$z$满足$d(z, x) = d(z, y)$当且仅当$z$位于$C$上。
:::

::: proof
我们有 $\langle x, x - y \rangle = 1 - \langle x, y \rangle$ 和 $|x - y|^2 = 2 - 2 \langle x, y \rangle$。所以 $2 \langle x, n \rangle n = 2 (1 - \langle x, y \rangle)(x - y)/|x - y|^2 = x - y$，且 $\sigma_C(x) = x - (x - y) = y$。由于 $\sigma_C$ 是其自身的逆元，因此 $\sigma_C(y) = x$。对于第二个结论，$d(z, x) = d(z, y)$ 成立当且仅当 $\langle z, x \rangle = \langle z, y \rangle$，即当且仅当 $\langle z, x - y \rangle = 0$。
:::

::: lean lem:sph-swap
:::

## 所有等距变换

每个正交矩阵$A \in \mathrm{O}(3)$都保持内积，因此把球面映到自身，是等距变换。反过来是否成立，是本节的主要定理。

::: theorem thm:sph-isometries (球面的等距变换) {lean="none: the proof is long and is left to a later pass"}
每个$S^2$的等距变换都是某个唯一正交矩阵的限制。因此，球面的等距变换构成一个群，该群是$\mathrm{O}(3)$。
:::

::: proof
设$f$是一个等距变换，$e_1, e_2, e_3$是标准基。因为$f$保持内积，向量$f(e_1), f(e_2), f(e_3)$是标准正交的。设$A$是以这些向量为列构成的矩阵。则$A$是正交矩阵，且$A e_i = f(e_i)$。

映射$g = A^{-1} \circ f$是$S^2$的等距变换，它固定$e_1$、$e_2$和$e_3$。对于$x \in S^2$和每个$i$，
$$\langle g(x), e_i \rangle = \langle g(x), g(e_i) \rangle = \langle x, e_i \rangle.$$
所以$g(x)$和$x$的坐标相同，且$g(x) = x$。因此对每个$x$，都有$f(x) = A x$。矩阵是唯一的，因为它的列是$f(e_1)$、$f(e_2)$、$f(e_3)$。
:::

证明还表明：一个等距变换如果固定了不在同一个大圆上的三个点，那么它就是恒等变换（@exr:sph-fix-three）。行列式为$1$的等距变换构成旋转子群$\mathrm{SO}(3)$，第三章详细研究了它。对径映射对应的矩阵是$-I$，行列式为$-1$。

## 三次反射

第二章证明了平面上的每个等距变换至多是三个关于直线的反射的乘积。球面上也有同样的结论，只是用大圆代替直线。@fig:sph-reflections沿用这个证明。

::: theorem thm:sph-three-reflections (三次反射) {lean="none: the proof needs the isometries of the sphere as orthogonal matrices, which this library has not stated yet"}
$S^2$上的每个等距变换至多是三个关于大圆的反射的乘积。
:::

::: proof
设$f$是一个等距变换。如果$f(e_1) \ne e_1$，则由@lem:sph-swap可知，存在交换$f(e_1)$和$e_1$的反射$\sigma_1$，令$f_1 = \sigma_1 \circ f$。否则令$f_1 = f$。两种情况下，$f_1$都固定$e_1$。

同样地，设$\sigma_2$交换$f_1(e_2)$和$e_2$，并设$f_2 = \sigma_2 \circ f_1$。$\sigma_2$的极点与$f_1(e_2) - e_2$的极点相差一个倍数，且与$e_1$正交，因此$f_2$固定$e_1$和$e_2$。

点$f_2(e_3)$是与$e_1$和$e_2$都正交的单位向量，因此它是$e_3$或$-e_3$。由@thm:sph-isometries的唯一性可知，$f_2$要么是恒等变换，要么是关于赤道的反射$\sigma_3$。每个反射都是自身的逆，所以$f = \sigma_1 \circ \sigma_2 \circ f_2$，它是至多三个反射的乘积。
:::

::: figure fig:sph-reflections {fig=g2-sph-reflections width=1}
当行列式为$-1$时，三角形$XYZ$及其在等距变换$f$下的像满足@thm:sph-three-reflections的证明。(a) 反射$\sigma_1$交换$f(X)$和$X$。(b) 反射$\sigma_2$固定$X$，并把第二个顶点移到$Y$。(c) 像现在与$XYZ$共有边$XY$，而关于大圆$XY$的反射$\sigma_3$将它移到$XYZ$上。
:::

一个反射的行列式是$-1$，因此$k$个反射的乘积的行列式是$(-1)^k$。所以，旋转是零个或两个反射的乘积，而行列式为$-1$的等距变换是一个或三个反射的乘积。关于两条大圆的反射，若这两条大圆在$\pm u$处相交，夹角为$\theta$，则它们的乘积给出绕$u$角度为$2\theta$的旋转（@exr:sph-two-reflections）。

::: check chk:sph-isometries
1. 写出交换$(1, 0, 0)$和$(0, 1, 0)$的反射。它关于哪个大圆反射？
2. 对径映射是关于一个大圆的反射吗？它需要几次反射？
3. 一个等距变换固定了$e_1$和$e_2$，且不是恒等变换。它是什么？
:::
