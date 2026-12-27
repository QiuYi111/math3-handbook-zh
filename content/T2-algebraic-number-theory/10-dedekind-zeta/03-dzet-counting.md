---
title: 计数格点
---

一个格点群在大区域中有多少个点？先猜想：体积除以协体积。在@sec:geon-first-uses中，这说明至少存在一个点。现在我们需要点数以及误差的界限。

## 边界平缓的体

误差来自边界，所以边界不能太不规则。对$x \in \mathbb{R}^n$，令$\lVert x \rVert$为欧氏长度。

::: definition def:dzet-lipschitz-boundary (利普希茨边界)
有界集$D \subset \mathbb{R}^n$具有**利普希茨边界**，意思是：有有限个映射$\varphi_1, \dots, \varphi_J \colon [0,1]^{n-1} \to \mathbb{R}^n$，它们的像合起来包含边界$\partial D$。这些映射必须是利普希茨映射：存在常数$L$，使得对所有$j$和所有$x, y$都有$\lVert \varphi_j(x) - \varphi_j(y) \rVert \leq L\lVert x - y \rVert$。
:::

::: lean def:dzet-lipschitz-boundary
:::

当$n = 1$时，立方体$[0,1]^0$是一个点，条件是说$\partial D$有限。圆盘有利普希茨边界，可取$J = 1$和$\varphi_1(x) = (\cos 2\pi x, \sin 2\pi x)$。每个多边形也如此，每条边用一个映射。

这样的集合在@sec:geon-minkowski的意义下有体积。为此，把$[0,1]^{n-1}$分成$k^{n-1}$个边长为$1/k$的立方体。当$n \geq 2$时，一个小立方体的像的直径至多为$L\sqrt{n-1}/k$，因此它落在一个边长为$2L\sqrt{n}/k$的立方体内。这些立方体的总体积为$Jk^{n-1}(2L\sqrt n/k)^n$，当$k \to \infty$时趋于$0$。所以$\partial D$的容度为零，且$D$是若尔当可测的（N2，@def:jordan-measurable）。当$n = 1$时，边界有限，同样成立。

## 计数

对于$t > 0$设$tD = \{ tx : x \in D \}$。

::: theorem thm:dzet-lattice-count (大区域内格点的数量) {lean="none: Mathlib has the limit, but not the error term"}
设$D \subset \mathbb{R}^n$是有利普希茨边界的有界集，$\Lambda$是$\mathbb{R}^n$中的格。则存在常数$C$，使得对所有实数$t \geq 1$
$$ \left\lvert \#(\Lambda \cap tD) - \frac{v(D)}{\operatorname{covol}(\Lambda)}\,t^n \right\rvert \leq C\,t^{n-1} . $$
:::

::: proof
*一个化简。* 设$\Lambda = B\mathbb{Z}^n$，其中$B$是可逆矩阵。映射$B^{-1}$把$\Lambda \cap tD$映到$\mathbb{Z}^n \cap tB^{-1}D$。集合$B^{-1}D$有利普希茨边界，其映射为$B^{-1}\varphi_j$，体积为$v(D)/\lvert\det B\rvert = v(D)/\operatorname{covol}(\Lambda)$。所以可以假设$\Lambda = \mathbb{Z}^n$。

*单元格。* 对于$z \in \mathbb{Z}^n$设$W_z = z + [0,1)^n$。这些单元格互不相交且填满$\mathbb{R}^n$。设$N_1$为位于$tD$内部的单元格个数，设$N_2$为与$tD$相接的单元格个数。一个位于$tD$内部的单元格，其顶点$z$在$tD$中，且一点$z \in tD$位于与$tD$相接的某个单元格内。因此，$tD$中的格点个数介于$N_1$与$N_2$之间。体积$v(tD) = v(D)t^n$也介于$N_1$与$N_2$之间。因此，这两个数值之差最多为$N_2 - N_1$。

*边界上的单元格。* 数量$N_2 - N_1$计算与$tD$相交、但不完全包含在$tD$内的单元格数。这样的单元格有一个点在$tD$内，有一个点在外部。由于单元格是凸的，连接两点的线段在单元格内，并且包含$tD$的边界上的一个点。所以该单元格与$t\,\partial D$相交，并与某个映射$t\varphi_j$的像相交。

*有多少单元格碰到边界。* 设$k = \lfloor t \rfloor$，于是$k \geq 1$且$t/k \leq 2$。把$[0,1]^{n-1}$分成$k^{n-1}$个边长为$1/k$的立方体。在$t\varphi_j$作用下，一个小立方体的像的直径至多为
$$ tL\,\frac{\sqrt{n-1}}{k} \leq 2L\sqrt{n-1} = \delta . $$
对一个直径至多为$\delta$的集合，每个坐标的取值在一个长为$\delta$的区间内。这些值的整数部分至多有$\delta + 2$个不同的整数。所以该集合至多与$(\delta + 2)^n$个单元格相交。因此
$$ N_2 - N_1 \leq J \cdot k^{n-1} \cdot (\delta + 2)^n \leq J(\delta + 2)^n\,t^{n-1} , $$
并且$C = J(\delta + 2)^n$与$t$无关。
:::

@fig:dzet-count展示了证明的思路。定理对$0$的位置没有条件，$D$也不必是凸的。对小的$t$，界限可能失效：若$0 \in D$，则对所有$t$有$0 \in tD$，但当$n \geq 2$时，右边趋于$0$。

::: figure fig:dzet-count {fig=t2-dzet-count width=0.6}
中心在$0$、包含$\mathbb{Z}^2$中点的椭圆。阴影单元格与曲线相交。其余单元格不是在内部就是在外部，不产生误差。当体放大到$t$倍时，阴影单元格数按$t$增长，面积按$t^2$增长。
:::

::: example ex:dzet-discs (圆盘内的点)
设$D$为单位圆盘，$\Lambda = \mathbb{Z}^2$。具有$x^2 + y^2 \leq t^2$的点$(x, y)$的个数与面积$\pi t^2$是

| $t$ | $5$ | $10$ | $20$ | $100$ |
| --- | --- | --- | --- | --- |
| 点 | $81$ | $317$ | $1257$ | $31417$ |
| $\pi t^2$ | $78.5\ldots$ | $314.1\ldots$ | $1256.6\ldots$ | $31415.9\ldots$ |

差值远小于界$Ct$。能证明它们小到什么程度，是一个著名的未解问题，即高斯圆问题。对我们来说，指数$n - 1 < n$已经够了。@exr:dzet-disc用手算为圆盘找到了一个常数。
:::

关于边界的假设不能去掉。$[0,1]$中的有理数构成的集合$D$有界，但没有体积。对整数$t$，$tD$中有$t + 1$个整数；但对无理数$t$，只有整数$0$一个。

::: check chk:dzet-counting
1. 对实数$t \geq 1$，数出正方形$[0, t]^2$中$\mathbb{Z}^2$的点数，并求@thm:dzet-lattice-count的常数$C$。
2. 定理对半径为$t$的圆盘中的格$\Lambda = \{ (x, y) \in \mathbb{Z}^2 : x \equiv y \pmod 2 \}$的点给出什么主项？
3. 证明在哪里用到$t \geq 1$？
:::
