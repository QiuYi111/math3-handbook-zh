---
title: 线性映射
---

线性映射$T : \mathbb{R}^n \to \mathbb{R}^n$将单位立方体映射为平行六面体，A1 证明其体积为$|\det T|$（@thm:det-volume）。N2 将此结果推广到乔丹可测集（@thm:linear-change-volume），且在这些集合上，乔丹内容等于勒贝格测度（@prop:omeas-jordan）。本文证明该结论对所有勒贝格可测集成立。首先介绍平面上的两个映射，见@fig:cvar-linear。

::: example ex:cvar-shear-scaling
剪切$S(x, y) = (x + y, y)$将单位正方形$[0, 1]^2$映射到顶点为$(0, 0)$、$(1, 0)$、$(2, 1)$和$(1, 1)$的平行四边形。在高度$y$处的水平线与正方形相交于长度为$1$的线段，而$S$将该线段向右平移$y$。因此像的每一水平截面的长度为$1$，由托内利定理，像的面积为$1 = \det S$。缩放$D(x, y) = (2x, 1.5y)$将正方形映射到矩形$[0, 2] \times [0, 1.5]$，其面积为$3 = \det D$。
:::

::: figure fig:cvar-linear {fig=n6-cvar-linear width=0.85}
单位正方形（轮廓）及其在@ex:cvar-shear-scaling的剪切$S$（左）和缩放$D$（右）下的像。两种情况下面积均为$|\det|$。
:::

::: theorem thm:cvar-linear (变量的线性变换)
设$T : \mathbb{R}^n \to \mathbb{R}^n$为线性映射，且$E \subseteq \mathbb{R}^n$为勒贝格可测集。则$T(E)$为勒贝格可测集，且
$$ m(T(E)) = |\det T| \, m(E) . $$ {#eq:cvar-linear}
:::

证明将$T$分解为基本映射。一个初等矩阵（@def:elementary-matrix）交换两个坐标、将某个坐标乘以数$c \ne 0$，或将一个坐标的$c$倍加到另一个坐标。图@fig:cvar-elementary给出每种类型各一个例子。

::: figure fig:cvar-elementary {fig=n6-cvar-elementary width=0.95}
正方形$[1, 2] \times [0.25, 1.25]$（虚线）及其在三个初等映射下的像（阴影）。箭头是下边的像。（a）交换$(x, y) \mapsto (y, x)$，$|\det| = 1$。（b）缩放$(x, y) \mapsto (2x, y)$，$|\det| = 2$。（c）剪切$(x, y) \mapsto (x, y + x)$，$|\det| = 1$。
:::

::: proof
证明分四步。奇异的$T$映入一个零测超平面。可逆的$T$把博雷尔测度乘以常数$c_T$。这些常数相乘，所以初等映射就足够了。然后零测集把结果推广到所有可测集。

先设$\det T = 0$。则$T(\mathbb{R}^n)$位于超平面$H = \{ y : a \cdot y = 0 \}$中，且$a \ne 0$。设$a_n \ne 0$。固定$y_1, \dots, y_{n-1}$，$H$沿$y_n$方向的截面是一个点，测度为$0$。所以由托内利定理$m(H) = 0$（@thm:fub-tonelli），而$T(E)$是$H$中测度为$0$的可测子集，因为勒贝格测度是完备的。

现在设$T$可逆。则$T$是同胚，因此把博雷尔集映为博雷尔集。对博雷尔集$B$令$\mu(B) = m(T(B))$。由于$T$是一一映射，$\mu$是一个测度。由于$T(B + x) = T(B) + T(x)$，它平移不变。集合$T((0, 1]^n)$有界，所以$\mu((0, 1]^n) < \infty$。由@thm:omeas-translation-unique，存在数$c_T \ge 0$，使对每个博雷尔集$B$都有$m(T(B)) = c_T \, m(B)$。

对可逆的$S$和$T$，得$m(ST(B)) = c_S c_T \, m(B)$，因此$c_{ST} = c_S c_T$。又$|\det ST| = |\det S| \, |\det T|$（@thm:det-product）。每个可逆矩阵都是初等矩阵的乘积（@thm:invertible-elementary），所以只需对初等矩阵$T$证明$c_T = |\det T|$。交换把$(0, 1]^n$映到自身，因此$c_T = 1$。把一个坐标缩放$c$会把$(0, 1]^n$映为一边长为$|c|$、其余各边为$1$的长方体，因此$c_T = |c|$。设$T$将$c x_j$倍的$x_i$加到某坐标（$i \ne j$）。固定除$x_i$外的所有坐标。$T((0, 1]^n)$沿$x_i$方向的截面是长为$1$的区间，被平移$c x_j$。因此由托内利定理$c_T = 1$。

最后，设$E$可测。@thm:omeas-regularity的证明在$\mathbb{R}^n$（@sec:omeas-rn）中成立，因此存在$F_\sigma$集$B$和集$m(N) = 0$，满足$E = B \cup N$。存在博雷尔集$Z \supseteq N$满足$m(Z) = 0$。于是$m(T(Z)) = c_T \cdot 0 = 0$，所以$T(N)$是零测集。因此$T(E) = T(B) \cup T(N)$可测，且$m(T(E)) = m(T(B)) = |\det T| \, m(E)$。
:::

该定理涵盖非乔丹可测的集合，例如坐标为有理数的点构成的集合$[0, 1]^n$。正交变换保持距离，也保持勒贝格测度。

::: proposition prop:cvar-rotation (旋转保持勒贝格测度)
设$R : \mathbb{R}^n \to \mathbb{R}^n$关于$|Rx| = |x|$对每个$x$线性成立，则对每个可测集$E$有$m(R(E)) = m(E)$。
:::

::: proof
映射$R$是一对一的，并且把开单位球$B(0, 1)$映到自身。由@eq:cvar-linear得$m(B(0, 1)) = |\det R| \, m(B(0, 1))$；再由$0 < m(B(0, 1)) < \infty$得$|\det R| = 1$。
:::

::: check chk:cvar-linear
1. 求区域$\{ x^2 + y^2 \le 1 \}$在映射$T(x, y) = (3x, x + 2y)$下的像的面积。
2. 为什么当$T(x, y) = (x + y, 2x + 2y)$时，$T(\mathbb{R}^2)$是零测集？
3. 交换 $T(x, y) = (y, x)$ 有 $\det T = -1$。求 $m(T(E))$ 用 $m(E)$ 表示。
:::
