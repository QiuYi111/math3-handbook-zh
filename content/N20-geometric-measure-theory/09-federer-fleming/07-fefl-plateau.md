---
title: 普拉托问题
---

普拉托（Plateau）研究了金属丝框架上的肥皂膜 [@plateau1873]。他的问题的一种数学表述是：求给定边界的最小面积曲面。对于电流，这个问题的答案现在很简短。

::: definition def:fefl-minimizing (质量最小化电流)
维数为 $m \ge 1$ 且具有紧支集的整数电流 $T$ 称为**质量最小化电流**，如果对每个具有紧支集且满足 $\partial T' = \partial T$ 的整数电流 $T'$，都有 $\mathbf{M}(T) \le \mathbf{M}(T')$。
:::

::: theorem thm:fefl-plateau (质量最小的整数电流) {lean="none: Mathlib has no currents"}
设 $1 \le m \le n$，并设 $S$ 是 $\mathbb{R}^n$ 上维数为 $m - 1$ 的整数电流，具有紧支集且满足 $\partial S = 0$。对于 $m = 1$，改为假设 $S(1) = 0$。则存在质量最小化电流 $T$，满足 $\partial T = S$。它的支集位于 $\operatorname{supp} S$ 的凸包内。
:::

::: proof
对于$S = 0$取$T = 0$。设$S \ne 0$，设$C$为$\operatorname{supp} S$的凸包，它是紧集，且设$a \in C$。填充集合非空：对于$m \ge 2$，它包含锥$C_a(S)$，由@cor:curr-integral-cone可知。对于$m = 1$和$S = \sum_i z_i [\![p_i]\!]$，它包含$\sum_i z_i [\![a, p_i]\!]$，因为$\sum_i z_i = S(1) = 0$。

设$\mu$为具有紧支集的整数填充的质量下确界，并设$T_j$为一列填充，满足$\mathbf{M}(T_j) \to \mu$。设$p \colon \mathbb{R}^n \to C$为最近点映射。它的 Lipschitz 常数为$1$，并固定$\operatorname{supp} S$。由@prop:curr-rectifiable-image和@prop:curr-lipschitz-image可知，像$p_\# T_j$是整数电流，其边界为$S$，支集包含于$C$，且质量不超过$T_j$。因此可以假设$\operatorname{supp} T_j \subset C$。

现在$T_j$都落在一个球内，且$\mathbf{M}(T_j) + \mathbf{M}(\partial T_j)$有界，因为$\partial T_j = S$。由@thm:fefl-compactness知，一个子列收敛到一个整数电流$T$，满足$\mathbf{M}(T) \le \mu$。$T$的支集包含于$C$，且$\partial T = \lim \partial T_j = S$。所以$\mathbf{M}(T) = \mu$。
:::

在情形$m = n$中，填充是唯一的，由@cor:curr-constancy确定，无需最小化。事实上，每一个质量最小化的电流其支撑都包含在凸包（@exr:fefl-hull）内。平坦距离也表明，极限保持这一性质。

::: corollary cor:fefl-limits (质量最小化电流的极限) {lean="none: Mathlib has no currents"}
设维数 $m \ge 1$ 的$T_j \in \mathcal{I}_m(B, K)$是质量最小化的，且$T_j \to T$弱成立。则$T$是质量最小化的，且$\mathbf{M}(T_j) \to \mathbf{M}(T)$。
:::

::: proof
由@thm:fefl-closure和@cor:fefl-weak-flat可知，$T$是整数电流，且$T_j - T = A_j + \partial B_j$，其中$\mathbf{M}(A_j) \to 0$。设$X$是具有紧支集的整数电流，且$\partial X = \partial T$。则$\partial (X + A_j) = \partial T_j$。所以$\mathbf{M}(T_j) \le \mathbf{M}(X) + \mathbf{M}(A_j)$，而@eq:curr-lsc给出
$$ \mathbf{M}(T) \le \liminf_j \mathbf{M}(T_j) \le \limsup_j \mathbf{M}(T_j) \le \mathbf{M}(X) . $$
所以$T$是质量最小化的。对于$X = T$，四个数都相等。
:::

## 两个例子

::: example ex:fefl-circles (两个圆)
取平面$x_3 = 0$和$x_3 = h$中的单位圆，方向相反。三个曲面竞争，如@fig:fefl-annulus所示。它们之间的圆柱面面积为$2\pi h$。两个平盘的面积为$2\pi \approx 6.2832$。第三个是悬链面，在中平面以上高度$z$处半径为$r(z) = c \cosh \frac zc$。它需要一个数$c$满足$c \cosh \frac{h}{2c} = 1$，其面积为
$$ 2\pi \int_{-h/2}^{h/2} r \, \sqrt{1 + r'^2} \, dz = 2\pi c \int_{-h/2}^{h/2} \cosh^2 \frac zc \, dz = \pi \Big( c^2 \sinh \frac hc + c h \Big) . $$ {#eq:fefl-catenoid}
对于$h = 1$，较大的解是$c = 0.8483$，面积为$5.992$。这小于圆盘的面积。对于$h = 1.2$，解是$c = 0.7451$，面积$7.000$更大。所以三者中最好的那个在两个距离之间改变了形状。@exr:fefl-catenoid给出了转变发生的位置。

现在给两个圆以*相同*的定向，使得$S(x_1 \, dx^2) = 2\pi$。那么每个填充都有$T(dx^1 \wedge dx^2) = 2\pi$，因此$\mathbf{M}(T) \ge 2\pi$，且这两个盘对每个$h > 0$都是质量最小的。圆柱不是填充。当$h \to 0$时，这些盘趋于一个重数为$2$的盘。
:::

::: figure fig:fefl-annulus {fig=n20-fefl-annulus width=0.95}
(a) 从侧面看到的两个圆，它们之间的悬链面以及两个平盘。(b) 三种填充的面积随距离$h$的变化。悬链面的曲线在没有悬链面能贴合处终止。
:::

::: example ex:fefl-square (两组线段)
设$S = [\![(1, 0)]\!] + [\![(0, 1)]\!] - [\![(0, 0)]\!] - [\![(1, 1)]\!]$为单位正方形四个角，符号交替。两条水平边构成填充$S$，两条竖直边亦然（@fig:fefl-square），二者质量均为$2$。没有其他填充的质量更小。为说明这一点，设$u(x)$为$x$到集合$\{(0, 0), (1, 1)\}$的距离，其 Lipschitz 常数为$1$，且$S(u) = 1 + 1 - 0 - 0 = 2$。对于光滑化函数$u_\varepsilon$，有$|du_\varepsilon| \le 1$，因此每个填充都满足$\mathbf{M}(T) \ge T(du_\varepsilon) = S(u_\varepsilon) \to 2$。故@thm:fefl-plateau的解并不总是唯一的。
:::

::: figure fig:fefl-square {fig=n20-fefl-square width=0.95}
四个点具有交替符号，且有两个质量最小的填充。 (a) 水平配对。 (b) 垂直配对。
:::

最后的论证用单个函数对所有竞争对象给出了下界。下一节把它推广到所有维数。

## 定理没有说的事

::: pitfall pit:fefl-plateau (最小质量不必是肥皂膜)
@thm:fefl-plateau给出了一个积分电流。它并没有说其支撑是光滑曲面，而@ex:fefl-cusp展示了奇异的例子。它对拓扑类型只字未提。Douglas [@douglas1931]和 Radó [@rado1930]解决的是另一个问题：他们在圆盘的像中最小化面积。电流可以使用柄或若干块，因此其面积可以更小。肥皂膜也不在讨论之列。三张膜可以沿一条边以相等角度相交，而无论怎样选择带重数$1$的定向，都无法使这条边从边界中消失。Reifenberg [@reifenberg1960]处理的是集合而不是电流。第10章介绍了一种不需要定向的弱曲面。
:::

质量要计重数。对于实数重数，类似的定理有更短的证明：弱紧致性和@eq:curr-lsc就够了。但解可能分散开来。在@ex:fefl-square中，两对的平均也有质量$2$，在四条边上重数为$\frac12$。

::: check chk:fefl-plateau
1. 设$S = 2 [\![q]\!] - 2 [\![p]\!]$。哪些维数为$1$的电流以$S$为边界且质量最小？
2. @thm:fefl-plateau的证明在哪里用到了最近点映射固定$\operatorname{supp} S$这一点？
3. 对于距离为$h = 0.5$、方向相反的两个圆，悬链面的面积是$3.108$。把它与圆柱和圆盘作比较。
:::
