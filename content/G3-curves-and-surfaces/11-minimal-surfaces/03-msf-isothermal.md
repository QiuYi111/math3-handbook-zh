---
title: 等温坐标
---

在等温坐标下，平均曲率可以用拉普拉斯算子表示。本节证明：在等温坐标下，曲面是极小的，当且仅当它的三个坐标函数都是调和的。本节证明每个极小曲面都有等温坐标，这正是第四章未解决的情形@thm:ffm-isothermal-existence；并由此推出：不存在紧致极小曲面。

## 坐标图的拉普拉斯算子

设$\mathbf{x}$有等温坐标（@def:ffm-isothermal），其中$E = G = \lambda^2$、$F = 0$，且$\lambda > 0$。对于从$\mathbf{x}$到$\mathbb{R}^3$的映射，记$\Delta\mathbf{x} = \mathbf{x}_{uu} + \mathbf{x}_{vv}$，即每个坐标分量的拉普拉斯算子。

::: theorem thm:msf-harmonic (极小曲面与调和函数)
设$\mathbf{x} \colon U \to \mathbb{R}^3$是带有等温坐标$E = G = \lambda^2$和$F = 0$的参数化。则
$$ \mathbf{x}_{uu} + \mathbf{x}_{vv} = 2\lambda^2 H N . $$ {#eq:msf-laplace}
所以，$\mathbf{x}$是极小曲面当且仅当它的三个坐标函数都是调和函数。
:::

::: proof
将$\langle \mathbf{x}_u, \mathbf{x}_u \rangle = \langle \mathbf{x}_v, \mathbf{x}_v \rangle$对$u$求导，将$\langle \mathbf{x}_u, \mathbf{x}_v \rangle = 0$对$v$求导：
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_u \rangle = \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle , \qquad \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle + \langle \mathbf{x}_u, \mathbf{x}_{vv} \rangle = 0 . $$
它们合起来给出$\langle \mathbf{x}_{uu} + \mathbf{x}_{vv}, \mathbf{x}_u \rangle = 0$。同理可得$\langle \mathbf{x}_{uu} + \mathbf{x}_{vv}, \mathbf{x}_v \rangle = 0$。所以$\Delta\mathbf{x}$是$N$的倍数，倍数为$\langle \Delta\mathbf{x}, N \rangle = e + g$。利用$E = G = \lambda^2$和$F = 0$，@eq:msf-mean给出$H = (e + g)/(2\lambda^2)$。由此得到@eq:msf-laplace。由于$\lambda \ne 0$，我们得到$H = 0$，当且仅当$\Delta\mathbf{x} = \mathbf{0}$。
:::

::: lean thm:msf-harmonic
:::

这个定理给出了恩奈珀曲面是极小曲面的第二个证明：它的坐标$u - u^3/3 + uv^2$、$v - v^3/3 + vu^2$和$u^2 - v^2$都是调和函数。它也给出了@prop:ffm-helicoid-catenoid的第二部分内容。

::: example ex:msf-family (悬链面与螺旋面族)
曲面$\mathbf{x}_t = \cos t \, \mathbf{c} + \sin t \, \mathbf{h}$由@eq:ffm-family给出，满足$E = G = \cosh^2 v$和$F = 0$，因此是等温的。螺旋面的坐标函数是调和函数：
$$ \Delta(\sinh v\sin u) = -\sinh v\sin u + \sinh v\sin u = 0 , \qquad \Delta(-\sinh v\cos u) = 0 , \qquad \Delta u = 0 . $$
悬链面$\mathbf{c}$的坐标也是调和函数（@exr:msf-catenoid-harmonic），因为悬链面是极小曲面。所以每个$\mathbf{x}_t$的坐标都是调和函数；由@thm:msf-harmonic可知，该族中的每个曲面都是极小曲面。该族的起源见@sec:msf-weierstrass。
:::

## 极小曲面上的等温坐标

第四章陈述了@thm:ffm-isothermal-existence但没有证明。对于极小曲面，证明是明确的：新坐标来自两个场的势函数，而这些场因极小曲面方程而成为闭场。

::: theorem thm:msf-isothermal (最小曲面的等温坐标)
极小曲面的每个点都位于一个具有等温坐标的参数化的像中。
:::

::: proof
**第一步：图像。** 设$\mathbf{p} \in S$。对$\mathbb{R}^3$作旋转，保持$H$和等温坐标不变。所以由@prop:rsf-local-graph，我们可以在$S$中取$\mathbf{p}$的一个邻域，它是开圆盘$B$上光滑函数$h$的图像。记$p = h_x$、$q = h_y$、$W = \sqrt{1 + p^2 + q^2}$，并令$M$为@eq:msf-minimal-equation的左端，于是由@prop:msf-minimal-equation可知，在$B$上有$M = 0$。

**第二步：两个闭场。** 记$r = h_{xx}$、$s = h_{xy}$和$t = h_{yy}$，由链式法则可得
$$ \frac{\partial}{\partial y} \frac{1 + p^2}{W} - \frac{\partial}{\partial x} \frac{pq}{W} = \frac{ps - qr}{W} - \frac{(1 + p^2)(ps + qt) - pq(pr + qs)}{W^3} = -\frac{qM}{W^3} . $$ {#eq:msf-closed}
对于第二个等式，展开$(ps - qr)(1 + p^2 + q^2)$并合并同类项。同理
$$ \frac{\partial}{\partial y} \frac{pq}{W} - \frac{\partial}{\partial x} \frac{1 + q^2}{W} = \frac{pM}{W^3} . $$
由于$M = 0$，场$\big( (1 + p^2)/W, \, pq/W \big)$和$\big( pq/W, \, (1 + q^2)/W \big)$在圆盘$B$上是闭的。由@thm:poincare-lemma，它们有势函数$F_1$和$F_2$：
$$ \nabla F_1 = \Big( \frac{1 + p^2}{W}, \ \frac{pq}{W} \Big) , \qquad \nabla F_2 = \Big( \frac{pq}{W}, \ \frac{1 + q^2}{W} \Big) . $$

**第三步：新坐标。** 设$\boldsymbol{\psi}(x, y) = (x + F_1, \ y + F_2)$。图像坐标图$\mathbf{y}(x, y) = (x, y, h)$的第一基本形式矩阵为
$$ g = \begin{pmatrix} 1 + p^2 & pq \\ pq & 1 + q^2 \end{pmatrix} , \qquad \det g = W^2 , \qquad \operatorname{tr} g = 2 + p^2 + q^2 , $$
第二步表明$D\boldsymbol{\psi} = I + g/W$。它的行列式是$2 + (2 + p^2 + q^2)/W > 0$。由@thm:inverse-function，$\boldsymbol{\psi}$将点$\mathbf{p}$的邻域$B'$一一映射到开集$V$上，并有光滑逆映射。

**第四步：第一基本形式。** $V$上的坐标图$\mathbf{z} = \mathbf{y} \circ \boldsymbol{\psi}^{-1}$的矩阵为$P^{\mathsf T} g P$，其中$P = (D\boldsymbol{\psi})^{-1}$，这由@eq:ffm-change得到。矩阵$g$和$D\boldsymbol{\psi} = (W I + g)/W$是对称且可交换的，所以这个矩阵是$W^2 g \, (WI + g)^{-2}$。由凯莱-哈密顿定理，$g^2 = (\operatorname{tr} g) \, g - W^2 I$，所以
$$ (WI + g)^2 = W^2 I + 2Wg + g^2 = (2W + \operatorname{tr} g) \, g . $$
因此$W^2 g \, (WI + g)^{-2} = \dfrac{W^2}{2W + \operatorname{tr} g} \, I$。所以$\mathbf{z}$满足$E = G = W^2/(2W + 2 + p^2 + q^2)$和$F = 0$。
:::

对于悬链面和螺旋面，等温坐标图是显式的。这个证明对于以图像给出的曲面（如舍尔克曲面）以及下一个定理都很重要。

## 不存在紧致极小曲面

::: theorem thm:msf-no-compact (不存在紧致的最小曲面)
$\mathbb{R}^3$中不存在紧致的最小曲面。
:::

::: proof
假设$S$是紧致极小曲面。连续函数$\lVert \mathbf{p} \rVert^2$在$S$上于某点$\mathbf{p}_0$取得最大值。由@thm:msf-isothermal，存在等温坐标图$\mathbf{x} \colon V \to S$，满足$\mathbf{x}(w_0) = \mathbf{p}_0$。函数$\ell = \langle \mathbf{x}, \mathbf{x} \rangle$在$V$上于$w_0$处取局部最大值。由@thm:msf-harmonic，$\Delta\mathbf{x} = \mathbf{0}$，所以
$$ \Delta \ell = 2\lVert \mathbf{x}_u \rVert^2 + 2\lVert \mathbf{x}_v \rVert^2 + 2\langle \mathbf{x}, \Delta\mathbf{x} \rangle = 4\lambda^2 > 0 . $$
这与@prop:hder-no-interior-max相矛盾。
:::

第六章给出了另一种证明（@cor:gcv-no-compact-minimal）：紧致曲面有椭圆点，其中$K > 0$，但极小曲面有$K \le 0$（@prop:msf-nonpositive）。上述证明说明了更多：极小曲面的一部分不能从内部接触球面，所以带有边界曲线的紧致部分位于包含其边界、以原点为球心的最小球内。

::: check chk:msf-isothermal
1. 对@eq:rsf-stereo-inverse的球面坐标图，求$\Delta\mathbf{x}$，并与@eq:msf-laplace比较。
2. 在@thm:msf-isothermal证明的第三步中，当$h$为常数时，求$\boldsymbol{\psi}$。
3. 为什么@thm:msf-no-compact的证明对球面不成立？
:::
