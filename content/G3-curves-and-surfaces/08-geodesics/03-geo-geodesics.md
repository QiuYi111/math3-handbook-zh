---
title: 测地线及其方程
---

平面上以恒定速度运动的直线，其加速度为零。在曲面上，我们只要求加速度没有切向分量，也就是从曲面看曲线不转向。这类曲线称为测地线。我们在坐标图中写出测地线的方程，证明过每个点的每个方向都恰好有一条测地线，并求出最简单曲面的测地线。

## 定义与方程

::: definition def:geo-geodesic (测地线)
一条曲线$\boldsymbol{\gamma} \colon I \to S$在开区间$I$上是**测地线**，如果它的速度向量沿曲线是平行场，即
$$ \frac{D\boldsymbol{\gamma}'}{dt} = \mathbf{0} \quad \text{for all } t \in I . $$ {#eq:geo-geodesic}
设开集$U$上有度量$E$、$F$、$G$（@def:egr-abstract-metric），该度量定义在抽象曲面上。如果一条曲线$(u(t), v(t))$（在$U$中）满足下面的方程@eq:geo-equations，它就是测地线。
:::

::: lean def:geo-geodesic
:::

由@def:geo-covariant-derivative，$S \subseteq \mathbb{R}^3$上的曲线是测地线，当且仅当它的加速度$\boldsymbol{\gamma}''$对所有$t$都垂直于$S$。常值曲线是测地线，其速度为$\mathbf{0}$。在平面上，$D\boldsymbol{\gamma}'/dt = \boldsymbol{\gamma}''$，所以测地线是曲线$\mathbf{p} + t\mathbf{w}$，即以恒定速度运动的直线。单位球面的赤道$(\cos t, \sin t, 0)$是测地线，因为它的加速度$-\boldsymbol{\gamma}$是法向的。

::: proposition prop:geo-constant-speed (测地线具有恒定速度)
测地线具有恒定速度。定向曲面上的正则曲线是测地线，当且仅当它具有恒定速度，并且处处满足$\kappa_g = 0$。
:::

::: proof
由@eq:geo-covariant-rules，测地线满足$\langle \boldsymbol{\gamma}', \boldsymbol{\gamma}' \rangle' = 2\langle D\boldsymbol{\gamma}'/dt, \boldsymbol{\gamma}' \rangle = 0$。对于第二部分，设$\boldsymbol{\gamma}$具有常速$c > 0$，并令$\boldsymbol{\alpha}(s) = \boldsymbol{\gamma}(s/c)$为它的弧长重参数化。则在对应点处有$D\boldsymbol{\gamma}'/dt = c^2\,D\boldsymbol{\alpha}'/ds$，由@eq:geo-split可知这等于$c^2 \kappa_g\,\mathbf{N} \times \mathbf{T}$。它等于零当且仅当$\kappa_g = 0$。
:::

::: lean prop:geo-constant-speed
:::

速度的条件是必要的。曲线$(\cos t^3, \sin t^3, 0)$沿赤道运动，赤道满足$\kappa_g = 0$，但它的速度$3t^2$不是常数，所以它不是测地线。测地线是满足$\kappa_g = 0$、且参数与弧长成正比的曲线。

如果一条曲线在某点处有$\kappa \ne 0$，那么由@eq:geo-split，它在该点处有$\kappa_g = 0$当且仅当$\kappa\,\mathbf{n}$垂直于$S$。由此得到一个通常不需要计算的判别方法。

::: proposition prop:geo-principal-normal (主法线检验)
设$\boldsymbol{\gamma}$是$S$上的一条曲线，速度为常数。它是测地线，当且仅当在每个曲率不为零的$t$处，它的主法线为$\pm\mathbf{N}$。
:::

::: proof
速度为常数的曲线$c > 0$满足$\boldsymbol{\gamma}'' = c^2\kappa\,\mathbf{n}$，因为它的弧长重参数化的加速度为$\kappa\,\mathbf{n}$。所以$\boldsymbol{\gamma}''$垂直于$S$当且仅当$\kappa = 0$或$\mathbf{n} = \pm\mathbf{N}$。当$c = 0$时，曲线是常值曲线，两边都成立。
:::

::: lean prop:geo-principal-normal
:::

旋转曲面的每条子午线，只要参数与弧长成正比，就是测地线。它位于过轴的平面$P$内。关于$P$的反射把曲面映到自身，并且不动这条子午线。所以$\mathbf{N}$和主法线都在$P$内，并且都垂直于$\mathbf{T}$，因此$\mathbf{n} = \pm\mathbf{N}$。球面的每个大圆，其主法线都指向球心，沿$\mathbf{N}$方向。

::: proposition prop:geo-equations (测地线方程)
设$\mathbf{x}$是一个坐标图，且$\boldsymbol{\gamma}(t) = \mathbf{x}(u(t), v(t))$。则$\boldsymbol{\gamma}$是测地线，当且仅当
$$ \begin{aligned} u'' + \Gamma^1_{11}\,u'^2 + 2\Gamma^1_{12}\,u'v' + \Gamma^1_{22}\,v'^2 &= 0 , \\ v'' + \Gamma^2_{11}\,u'^2 + 2\Gamma^2_{12}\,u'v' + \Gamma^2_{22}\,v'^2 &= 0 , \end{aligned} $$ {#eq:geo-equations}
其中各符号的取值见$(u(t), v(t))$。这些方程称为**测地线方程**。用指标记法写作$(x^k)'' + \sum_{i, j} \Gamma^k_{ij}\,(x^i)'(x^j)' = 0$，其中$k = 1, 2$。
:::

::: proof
速度是 $\boldsymbol{\gamma}' = u'\,\mathbf{x}_u + v'\,\mathbf{x}_v$。将 $a = u'$ 和 $b = v'$ 代入 @eq:geo-covariant-chart。
:::

::: lean prop:geo-equations
:::

方程组@eq:geo-equations是二阶的，并且不是线性的。在抽象曲面上，它就是测地线的定义；本章中只用到@eq:geo-equations的内容对抽象曲面也成立。

方程中只出现$E$、$F$、$G$，而由@eq:geo-covariant-isometry立即得到下面的结论。

::: proposition prop:geo-isometry (等距变换把测地线映为测地线)
设$\boldsymbol{\varphi} \colon S \to \bar{S}$是局部等距映射，$\boldsymbol{\gamma}$是$S$的一条测地线。则$\boldsymbol{\varphi} \circ \boldsymbol{\gamma}$是$\bar{S}$的一条测地线。
:::

::: proof
$\boldsymbol{\varphi} \circ \boldsymbol{\gamma}$的速度是$d\boldsymbol{\varphi}(\boldsymbol{\gamma}')$，由@eq:geo-covariant-isometry可知它的协变导数为$d\boldsymbol{\varphi}(D\boldsymbol{\gamma}'/dt) = \mathbf{0}$。
:::

## 存在性与唯一性

设$\mathbf{p} \in S$和$\mathbf{w} \in T_{\mathbf{p}}S$。我们寻找一条测地线$\boldsymbol{\gamma}$，满足$\boldsymbol{\gamma}(0) = \mathbf{p}$和$\boldsymbol{\gamma}'(0) = \mathbf{w}$。

::: theorem thm:geo-existence (测地线存在且唯一)
设$S$是正则曲面或抽象曲面。

1. 对每一个$\mathbf{p} \in S$和$\mathbf{w} \in T_{\mathbf{p}}S$，都存在$\varepsilon > 0$以及一条测地线$\boldsymbol{\gamma} \colon (-\varepsilon, \varepsilon) \to S$，满足$\boldsymbol{\gamma}(0) = \mathbf{p}$和$\boldsymbol{\gamma}'(0) = \mathbf{w}$。
2. 初等数据和初速度相同的两条测地线，在$t = 0$处相同，并且它们的定义区间之交上处处相同。所以存在一个最大的开区间$I_{\mathbf{w}} \ni 0$，测地线$\boldsymbol{\gamma}_{\mathbf{w}}$在其上有定义。
3. 每一个$\mathbf{p}$都有一个邻域$V$，存在$\delta > 0$和$\varepsilon > 0$，使得$\boldsymbol{\gamma}_{\mathbf{w}}(t)$对所有$\mathbf{q} \in V$、$\mathbf{w} \in T_{\mathbf{q}}S$在$\lVert \mathbf{w} \rVert < \delta$条件下有定义，并且满足$\lvert t \rvert < \varepsilon$。在局部坐标系中，它是$t$、点$\mathbf{q}$以及$\mathbf{w}$的光滑函数。
4. 对每个数$\lambda$，都有$\boldsymbol{\gamma}_{\lambda\mathbf{w}}(t) = \boldsymbol{\gamma}_{\mathbf{w}}(\lambda t)$，其中两边都有定义。
:::

::: proof
设$\mathbf{x} \colon U \to S$是点$\mathbf{p}$处的一个坐标图。令$X = (u, v, u', v')$，则方程组@eq:geo-equations就是$X' = \mathbf{f}(X)$，其中$\mathbf{f} \colon U \times \mathbb{R}^2 \to \mathbb{R}^4$是光滑的。在$U \times \mathbb{R}^2$中的闭球$B$上，$\mathbf{f}$的导数有界，所以由中值不等式，$\mathbf{f}$在$B$上满足 Lipschitz 条件。Picard–Lindelöf 定理（@thm:scv-picard-lindelof）说明，对$B$内的每个初值，在$0$的某个邻域内的区间上都有唯一解。同一个区间适用于一个更小的球内的所有初值。设$r$是$B$的半径，$M > 0$是$\lVert \mathbf{f} \rVert$在$B$上的上界，并设$B'$是以同一点为球心、半径为$r/2$的开球。当$X_0 \in B'$时，以$X_0$为球心、半径为$r/2$的闭球包含于$B$。方程组不依赖于$t$，所以@thm:picard-lindelof的证明（向量的长度按第1章的定义）在这个球上适用，其中取$a = r/(2M)$和$b = r/2$。它给出$[-h, h]$上的解，且$h = \min(a, b/M) = r/(2M)$，对每个$X_0 \in B'$都相同。该解是$t$和初值的光滑函数。这证明了第 1 部分和第 3 部分，其中初值的开集取为$B'$。

对于第 2 部分，设$\boldsymbol{\gamma}_1$和$\boldsymbol{\gamma}_2$是定义在区间$I_1$和$I_2$上的测地线，且初始数据相同。令$J$为满足$\boldsymbol{\gamma}_1(t) = \boldsymbol{\gamma}_2(t)$和$\boldsymbol{\gamma}_1'(t) = \boldsymbol{\gamma}_2'(t)$的$t \in I_1 \cap I_2$组成的集合。它包含$0$，并且在$I_1 \cap I_2$中是闭集。对每个$t_0 \in J$，在$\boldsymbol{\gamma}_1(t_0)$处的一个坐标图中应用@thm:scv-picard-lindelof的唯一性部分，可知它是开集。区间$I_1 \cap I_2$是连通的，所以$J = I_1 \cap I_2$。所有这些测地线的定义区间的并集是$I_{\mathbf{w}}$，并且这些测地线在它上面可以拼接成一个整体。

对于第 4 部分，设$\boldsymbol{\beta}(t) = \boldsymbol{\gamma}_{\mathbf{w}}(\lambda t)$。在坐标图中，它的坐标为$u(\lambda t)$和$v(\lambda t)$，一阶导数为$\lambda u'$和$\lambda v'$，二阶导数为$\lambda^2 u''$和$\lambda^2 v''$。@eq:geo-equations的每一项都乘以因子$\lambda^2$，所以$\boldsymbol{\beta}$是测地线。它满足$\boldsymbol{\beta}(0) = \mathbf{p}$和$\boldsymbol{\beta}'(0) = \lambda\mathbf{w}$，所以由第 2 部分可知它是$\boldsymbol{\gamma}_{\lambda\mathbf{w}}$。
:::

第 4 部分说的是用速度换时间。初速度为两倍的测地线，用一半的时间走完同一条轨迹。我们在@sec:geo-exponential中利用这一点，在整个球上定义指数映射。

## 球面与圆柱面

::: proposition prop:geo-sphere (球面的测地线)
设$\mathbf{p}$是单位球面上的一点，$\mathbf{w} \in T_{\mathbf{p}}S^2$，且$\mathbf{w} \ne \mathbf{0}$。满足$\boldsymbol{\gamma}(0) = \mathbf{p}$和$\boldsymbol{\gamma}'(0) = \mathbf{w}$的测地线是
$$ \boldsymbol{\gamma}_{\mathbf{w}}(t) = \cos(\lVert \mathbf{w} \rVert t)\,\mathbf{p} + \sin(\lVert \mathbf{w} \rVert t)\,\frac{\mathbf{w}}{\lVert \mathbf{w} \rVert} , \qquad t \in \mathbb{R} . $$ {#eq:geo-sphere}
所以球面的测地线是以恒定速度运行的大圆，以及常值曲线。
:::

::: proof
向量$\mathbf{p}$和$\mathbf{w}/\lVert \mathbf{w} \rVert$是标准正交的，所以曲线位于球面上。它在$t = 0$处具有正确的点和速度，并且$\boldsymbol{\gamma}'' = -\lVert \mathbf{w} \rVert^2\,\boldsymbol{\gamma}$垂直于$\boldsymbol{\gamma}(t)$处的球面。所以它是测地线，由@thm:geo-existence可知它也是唯一的。它的轨迹是$\mathbf{p}$和$\mathbf{w}$所张成的平面内的大圆。
:::

::: lean prop:geo-sphere
:::

过球面上两个不是对径点的点，有唯一的大圆。它给出这两点之间的两段测地线弧，一段短，一段长，两段都是测地线。所以测地线不一定是两端点之间最短的曲线。过两个对径点，有无穷多个大圆。

::: proposition prop:geo-cylinder (圆柱面的测地线)
圆柱面$x^2 + y^2 = 1$的测地线是曲线
$$ \boldsymbol{\gamma}(t) = \big(\cos(u_0 + at), \sin(u_0 + at), z_0 + bt\big) $$
具有常数$u_0$、$z_0$、$a$、$b$。对于$a \ne 0 \ne b$，这是螺旋线；对于$b = 0$，这是圆；对于$a = 0$，这是直线。
:::

::: proof
从平面到圆柱面的映射$\boldsymbol{\varphi}(u, z) = (\cos u, \sin u, z)$，在坐标$(u, z)$下有$E = G = 1$和$F = 0$，所以由@thm:ffm-isometry-criterion知它是局部等距。平面的测地线是直线$(u_0 + at, z_0 + bt)$，由@prop:geo-isometry知它们的像是测地线。圆柱面上的每个点都可写成某个$(u_0, z_0)$的$\boldsymbol{\varphi}(u_0, z_0)$，且$d\boldsymbol{\varphi}$把$\mathbb{R}^2$映到该点处的切平面。所以对每个初始点和初速度，都有这样一条曲线具有这些初始数据，由@thm:geo-existence知它就是测地线。
:::

这个圆柱面展示了测地线可以与直线多么不同。过圆柱面上不在同一条圆柱直线上的两个点，有无穷多条测地线。它们是$k \in \mathbb{Z}$时从$(u_0, z_0)$到$(u_1 + 2\pi k, z_1)$的线段在圆柱面上的像，绕圆柱面$k$圈。

::: check chk:geo-geodesics
1. 单位球面上的曲线$\boldsymbol{\gamma}(t) = (\cos t^2, \sin t^2, 0)$是测地线吗？它的轨迹是某条测地线的轨迹吗？
2. 写出平面在@ex:egr-polar的极坐标图中的方程@eq:geo-equations。直线$y = 1$按$(t, 1)$参数化时，在此图中是$r = \sqrt{1 + t^2}$，$\theta = \operatorname{arccot} t$。验证它满足第一个方程。
3. 圆柱体上的哪些圆$x^2 + y^2 = 1$、$z = c$是测地线？
:::
