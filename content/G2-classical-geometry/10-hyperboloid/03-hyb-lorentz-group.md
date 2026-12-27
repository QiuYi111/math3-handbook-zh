---
title: 洛伦兹群
---

球的运动是正交矩阵。$\mathbf{H}^2$的运动是保持洛伦兹形式和上叶的矩阵。本节证明这一点，并将每种运动写成反射的乘积，如@sec:sph-isometries所示。

::: definition def:hyb-lorentz-group (洛伦兹群)
**洛伦兹群**$\mathrm{O}(2,1)$是所有满足$A^{\mathsf{T}} J A = J$的实$3 \times 3$矩阵$A$的集合。它的子集$\mathrm{O}^+(2,1)$由$\mathrm{O}(2,1)$中满足$A(\mathbf{H}^2) = \mathbf{H}^2$的矩阵$A$组成。
:::

::: lean def:hyb-lorentz-group
:::

该条件说明：$\langle A x, A y \rangle = \langle x, y \rangle$对所有$x$和$y$成立。它给出$\det A = \pm 1$和$A^{-1} = J A^{\mathsf{T}} J$，因此$\mathrm{O}(2,1)$是$\mathrm{GL}(3, \mathbb{R})$（@def:grp-general-linear）的子群。一个矩阵属于该子群当且仅当其列$c_i$满足$\langle c_i, c_j \rangle = \langle e_i, e_j \rangle$。

::: lemma lem:hyb-keep-sheet (保持这一片) {lean="none: this library has not stated it yet"}
设$A$在$\mathrm{O}(2,1)$中。若$A$将$\mathbf{H}^2$上的一个点映射到$\mathbf{H}^2$，则$A(\mathbf{H}^2) = \mathbf{H}^2$。因此，$A$在$\mathrm{O}^+(2,1)$中当且仅当$a_{33} > 0$。
:::

::: proof
设$p$和$A p$在$\mathbf{H}^2$中，$x$在$\mathbf{H}^2$中。则$\langle A x, A x \rangle = -1$且$\langle A x, A p \rangle = \langle x, p \rangle < 0$。由@thm:hyb-reverse-cauchy-schwarz的第2部分，$A x$在$\mathbf{H}^2$中。对$A^{-1}$同样成立。对于最后一个结论，取$p = e_3$，它的像的最后一个坐标是$a_{33}$。
:::

两组作为例子：
$$R_\theta = \begin{pmatrix} \cos \theta & -\sin \theta & 0 \\ \sin \theta & \cos \theta & 0 \\ 0 & 0 & 1 \end{pmatrix}, \qquad B_t = \begin{pmatrix} \cosh t & 0 & \sinh t \\ 0 & 1 & 0 \\ \sinh t & 0 & \cosh t \end{pmatrix}.$$
$B_t$的列满足$\langle c_1, c_1 \rangle = \cosh^2 t - \sinh^2 t = 1$、$\langle c_3, c_3 \rangle = -1$和$\langle c_1, c_3 \rangle = 0$，所以$B_t$属于$\mathrm{O}^+(2,1)$。它将$e_3$映射到$p(t)$，加法公式给出$B_s B_t = B_{s + t}$。物理学中称$B_t$为一次“加速变换（boost）”。

::: lemma lem:hyb-transitive (这个群把每个点都送到每个点) {lean="none: the proof is long and is left to a later pass"}
群 $\mathrm{O}^+(2,1)$ 作用在 $\mathbf{H}^2$ 上（@def:act-action），$e_3$ 的轨道是整个 $\mathbf{H}^2$。点 $e_3$ 的稳定子群是由块矩阵 $\operatorname{diag}(Q, 1)$ 组成的群，其中 $Q$ 属于 $\mathrm{O}(2)$。
:::

::: proof
设$x$位于$\mathbf{H}^2$和$r = d(e_3, x)$中，使得$x_3 = \cosh r$与$(x_1, x_2) = \sinh r \, (\cos \phi, \sin \phi)$构成角$\phi$。则$x = R_\phi B_r e_3$成立。若$A e_3 = e_3$，则对$y$在$e_3^{\perp}$中的情况，有$\langle A y, e_3 \rangle = \langle A y, A e_3 \rangle = 0$。因此，$A$将平面$x_3 = 0$映射到自身，其中形式为点积，且以正交矩阵$Q$（@def:orthogonal-matrix）作用于该平面。
:::

## 等距变换

::: definition def:hyb-isometry (双曲等距变换)
**双曲等距映射**是映射$f : \mathbf{H}^2 \to \mathbf{H}^2$，对所有$x$和$y$都有$d(f(x), f(y)) = d(x, y)$。
:::

::: lean def:hyb-isometry
:::

由于$\cosh$在$[0, \infty)$上是单射，映射$f$是等距映射，当且仅当它保持每一对点的形式。每一个$\mathrm{O}^+(2,1)$中的矩阵都给出一个这样的映射。

::: definition def:hyb-reflection (双曲反射)
设$n$为单位法向量。**关于$L_n$的双曲反射**是映射
$$r_n(x) = x - 2 \langle x, n \rangle n.$$
:::

::: lean def:hyb-reflection
:::

这是把点积换成洛伦兹形式的@def:sph-reflection。其矩阵为$I - 2 n n^{\mathsf{T}} J$，与Householder反射相同（@def:householder-reflection）。展开即可验证它保持该形式：
$$\langle r_n x, r_n y \rangle = \langle x, y \rangle - 4 \langle x, n \rangle \langle y, n \rangle + 4 \langle x, n \rangle \langle y, n \rangle \langle n, n \rangle = \langle x, y \rangle.$$
它固定$n^{\perp}$，因此也固定$L_n$的点；由@lem:hyb-keep-sheet可知它属于$\mathrm{O}^+(2,1)$。它将$n$映到$-n$，所以$r_n^2 = I$和$\det r_n = -1$。

::: lemma lem:hyb-swap (交换两个点的反射) {lean="none: this library has not stated it yet"}
设$x \ne y$为$\mathbf{H}^2$中的点。那么$x - y$是类空的；对$n = (x - y) / \sqrt{\langle x - y, x - y \rangle}$，反射$r_n$交换$x$和$y$。点$z$满足$d(z, x) = d(z, y)$，当且仅当它位于$L_n$上。
:::

::: proof
我们有$\langle x - y, x - y \rangle = -2 - 2 \langle x, y \rangle = 2(\cosh d(x, y) - 1) > 0$，而$\langle x, x - y \rangle$是它的二分之一。所以$2 \langle x, n \rangle n = x - y$和$r_n(x) = y$。由于$r_n^2 = I$，也得$r_n(y) = x$。最后$d(z, x) = d(z, y)$表示$\langle z, x - y \rangle = 0$。
:::

所以$L_n$是连接$x$到$y$（@fig:hyb-reflection）的线段的垂直平分线。

::: figure fig:hyb-reflection {fig=g2-hyb-reflection width=0.62}
平面$x_2 = 0$中的点$x = p(1.2)$和$y = p(-0.4)$。交换它们的反射，其镜面是平面$\langle v, x - y \rangle = 0$。它在图中表现为过$0$和中点$m = p(0.4)$的直线，即把$x - y$的直线关于光线$x_3 = x_1$作镜像所得的直线。
:::

::: theorem thm:hyb-isometries (双曲平面的等距变换) {lean="none: the proof is long and is left to a later pass"}
对于每一个双曲等距变换$f$，都存在唯一一个矩阵$A$属于$\mathrm{O}^+(2,1)$，使得对所有$x$∈$\mathbf{H}^2$都有$f(x) = A x$。因此，这些等距变换构成一个群，与$\mathrm{O}^+(2,1)$同构。
:::

::: proof
从$\mathbf{H}^2$中选取三个线性无关的点$p_i$，例如$e_3$、$B_1 e_3$和$R_{\pi/2} B_1 e_3$。设$P$的列为$p_i$，并设$P'$的列为$f(p_i)$。由于$f$保持该形式，$P'^{\mathsf{T}} J P' = P^{\mathsf{T}} J P$，其行列式为$-\det(P)^2 \ne 0$。因此$P'$可逆。令$A = P' P^{-1}$。那么
$$A^{\mathsf{T}} J A = P^{-\mathsf{T}} (P'^{\mathsf{T}} J P') P^{-1} = J,$$
且$A p_1$位于$\mathbf{H}^2$中，因此$A$位于$\mathrm{O}^+(2,1)$中。等距变换$g = A^{-1} \circ f$固定每一个$p_i$。对$x$∈$\mathbf{H}^2$，有$\langle g(x), p_i \rangle = \langle g(x), g(p_i) \rangle = \langle x, p_i \rangle$对每个$i$成立。该形式是非退化的，所以$g(x) = x$。矩阵由其在基上的取值决定，因此$A$是唯一的。
:::

如同在球面上（@thm:sph-isometries），该定理并不假设$f$是线性的。

::: theorem thm:hyb-three-reflections (三次反射) {lean="none: the proof needs the isometries as matrices of the Lorentz group, which this library has not stated yet"}
每一个双曲等距变换最多可以表示为三个双曲反射的乘积。
:::

::: proof
设$A$属于$\mathrm{O}^+(2,1)$。如果$A e_3 \ne e_3$，令$r_1$为交换$A e_3$和$e_3$的反射（@lem:hyb-swap）；否则令$r_1 = I$。那么$r_1 A$固定$e_3$，因此它在平面$x_3 = 0$上的作用由一个正交矩阵$Q$给出。这个平面的旋转是两条过$0$的直线的反射之积；关于单位法向量为$(c, s)$的直线的反射，等于$r_n$乘以$n = (c, s, 0)$。所以$r_1 A$是至多两个反射的乘积，从而$A = r_1 (r_1 A)$。
:::

这是以$e_3$代替北极点的@thm:sph-three-reflections的证明。@sec:hyb-compute将其转化为一个程序。

::: check chk:hyb-lorentz-group
1. $J$是否在$\mathrm{O}(2,1)$中？是否在$\mathrm{O}^+(2,1)$中？
2. 写出关于$n = (0, 1, 0)$的反射矩阵，以及它与关于$n = (1, 0, 0)$的反射矩阵的乘积。
3. 求交换$e_3$与$(\sinh 2, 0, \cosh 2)$的反射的单位法向量。
:::
