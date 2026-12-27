---
title: 测地曲率
---

第五章取曲线加速度在曲面法线方向上的部分，称为法曲率。这里我们取另一部分，它位于切平面内。它衡量曲线在曲面内部如何转弯，也就是速度的协变导数。

本节中，$S$由一个单位法向量场$\mathbf{N}$定向；或者我们在$S$的某个已选定定向的区域中讨论。与第 5 章一样，我们用$\mathbf{n}$表示曲线的主法向量。设$\boldsymbol{\alpha}$是$S$上以单位速度运动的曲线，并令$\mathbf{T} = \boldsymbol{\alpha}'$。在每一点，三个向量$\mathbf{T}$、$\mathbf{N} \times \mathbf{T}$、$\mathbf{N}$构成$\mathbb{R}^3$的定向为正的正交规范基。向量$\mathbf{N} \times \mathbf{T}$与$S$相切。它是$\mathbf{T}$在切平面内按定向所给的方向旋转直角得到的。这个基称为曲线的 [Darboux 标架]{.idx}。

## 曲率的两部分

::: definition def:geo-geodesic-curvature (测地曲率)
**测地曲率**是定向曲面$S$上单位速度曲线$\boldsymbol{\alpha}$的函数
$$ \kappa_g = \langle \boldsymbol{\alpha}'', \mathbf{N} \times \mathbf{T} \rangle . $$ {#eq:geo-kg}
对于任意参数的正则曲线，在一点处的$\kappa_g$等于该曲线以弧长为参数、同方向重参数化后的测地曲率。
:::

::: lean def:geo-geodesic-curvature
:::

在法线为$\mathbf{N} = (0, 0, 1)$的平面上，向量$\mathbf{N} \times \mathbf{T}$是$J\mathbf{T}$，而$\kappa_g$是@def:gpc-signed-curvature的有向曲率$\kappa_s$。因此，测地曲率具有符号，如同$\kappa_s$。当改变$\mathbf{N}$或曲线的方向时，其符号会改变。

::: theorem thm:geo-curvature-split (曲率分为两部分)
设$\boldsymbol{\alpha}$是定向曲面$S$上的单位速度曲线，曲率为$\kappa$，法曲率为$k_n$，测地曲率为$\kappa_g$。则
$$ \boldsymbol{\alpha}'' = k_n\,\mathbf{N} + \kappa_g\,\mathbf{N} \times \mathbf{T} , \qquad \frac{D\boldsymbol{\alpha}'}{ds} = \kappa_g\,\mathbf{N} \times \mathbf{T} , \qquad \kappa^2 = k_n^2 + \kappa_g^2 . $$ {#eq:geo-split}
测地曲率仅依赖于第一基本形式和方向：保持方向的局部等距变换保持$\kappa_g$。
:::

::: proof
由于$\langle \mathbf{T}, \mathbf{T} \rangle = 1$，求导得到$\langle \boldsymbol{\alpha}'', \mathbf{T} \rangle = 0$。因此，$\boldsymbol{\alpha}''$是正交基中另外两个向量的线性组合，系数为$\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle = k_n$（@eq:gmap-kn）和$\langle \boldsymbol{\alpha}'', \mathbf{N} \times \mathbf{T} \rangle = \kappa_g$。投影到切平面上，就去掉了含$\mathbf{N}$的项，从而得到第二个公式。第三个公式是勾股定理，因为$\kappa = \lVert \boldsymbol{\alpha}'' \rVert$。

对于最后一个陈述，由第二个公式可得$\kappa_g = \langle D\boldsymbol{\alpha}'/ds, \mathbf{N} \times \mathbf{T} \rangle$。在与$\mathbf{N}$定向相同的坐标图$\mathbf{x}$中，向量$\mathbf{N} \times \mathbf{T}$是单位切向量$\mathbf{w}$，它满足$\langle \mathbf{w}, \mathbf{T} \rangle = 0$，并且对于它，$(\mathbf{T}, \mathbf{w})$在基$\mathbf{x}_u$、$\mathbf{x}_v$下的行列式为正。因此，它在该基下的系数只依赖于$E$、$F$、$G$以及$\mathbf{T}$的系数。由@thm:geo-covariant-intrinsic可知，$D\boldsymbol{\alpha}'/ds$的系数只依赖于$E$、$F$、$G$。保持定向的局部等距$\boldsymbol{\varphi}$把$\mathbf{x}$变为坐标图$\boldsymbol{\varphi} \circ \mathbf{x}$，两者有相同的$E$、$F$、$G$，且像的定向也相同。所以它不改变这些系数。
:::

::: lean thm:geo-curvature-split
:::

因此，$S$上一条曲线的曲率向量$\kappa\,\mathbf{n}$分为两部分：一部分垂直于曲面，另一部分沿曲面方向。由@thm:gmap-meusnier可知，对于切向量相同的所有曲线，第一部分都相同。第二部分是曲面上的虫子感受到的转向，只有这部分是内在的。

在单位球面上，取外法向量$\mathbf{N}(\mathbf{p}) = \mathbf{p}$，则由@eq:gmap-kn-second可知，每条曲线都有$k_n = -1$，因为$d\mathbf{N}_{\mathbf{p}}$是恒等映射。纬线圈$v = v_0$的半径为$\cos v_0$，所以$\kappa = 1/\cos v_0$。由@eq:geo-split得$\kappa_g^2 = \kappa^2 - 1 = \tan^2 v_0$。测地曲率在赤道上是$0$，在极点附近很大。那里纬线圈很小，从球面上看转弯很快。

## 刘维尔公式

在正交图中，存在一个关于$\kappa_g$的公式，其中出现曲线与坐标线之间的夹角。它是@prop:gpc-angle-derivative的曲面形式，说明了$\theta' = \kappa_s$对平面曲线成立。

设$\mathbf{x}$是满足$F = 0$的坐标图，其定向与$\mathbf{N}$相同。向量
$$ \mathbf{e}_1 = \frac{\mathbf{x}_u}{\sqrt{E}} , \qquad \mathbf{e}_2 = \frac{\mathbf{x}_v}{\sqrt{G}} $$
构成切平面的一组标准正交基，且$\mathbf{N} = \mathbf{e}_1 \times \mathbf{e}_2$。设$\boldsymbol{\alpha}(s) = \mathbf{x}(u(s), v(s))$以单位速度运动。$\mathbf{T}$在基$\mathbf{e}_1$、$\mathbf{e}_2$下的系数给出一个到单位圆的光滑映射。由@thm:gpc-lifting可知，它有角度函数$\theta$，使得
$$ \mathbf{T} = \cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2 , $$ {#eq:geo-angle}
且由@prop:gpc-angle-derivative的论证可知$\theta$是光滑的。它是从$u$线到曲线的夹角。

::: theorem thm:geo-liouville (刘维尔公式)
在这种情况下，
$$ \kappa_g = \theta' + \frac{G_u\,v' - E_v\,u'}{2\sqrt{EG}} . $$ {#eq:geo-liouville}
:::

::: proof
由于$\mathbf{N} \times \mathbf{e}_1 = \mathbf{e}_2$和$\mathbf{N} \times \mathbf{e}_2 = -\mathbf{e}_1$，我们得到$\mathbf{N} \times \mathbf{T} = -\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2$。@eq:geo-angle的导数是
$$ \mathbf{T}' = \theta'\,(-\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2) + \cos\theta\,\mathbf{e}_1' + \sin\theta\,\mathbf{e}_2' , $$
其中$\mathbf{e}_i'$是$\mathbf{e}_i \circ \boldsymbol{\alpha}$的导数。向量场$\mathbf{e}_1$和$\mathbf{e}_2$的长度为$1$，且相互正交，因此$\langle \mathbf{e}_1', \mathbf{e}_1 \rangle = \langle \mathbf{e}_2', \mathbf{e}_2 \rangle = 0$和$\langle \mathbf{e}_2', \mathbf{e}_1 \rangle = -\langle \mathbf{e}_1', \mathbf{e}_2 \rangle$。所以
$$ \kappa_g = \langle \mathbf{T}', \mathbf{N} \times \mathbf{T} \rangle = \theta' + \cos^2\theta\,\langle \mathbf{e}_1', \mathbf{e}_2 \rangle + \sin^2\theta\,\langle \mathbf{e}_1', \mathbf{e}_2 \rangle = \theta' + \langle \mathbf{e}_1', \mathbf{e}_2 \rangle . $$
$\mathbf{e}_1 = \mathbf{x}_u/\sqrt{E}$的导数是$\mathbf{x}_u$的倍数加上$(u'\,\mathbf{x}_{uu} + v'\,\mathbf{x}_{uv})/\sqrt{E}$，且$\mathbf{x}_u$与$\mathbf{e}_2$正交。利用$F = 0$，对$E$和$F$求导可得$\langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle = F_u - \tfrac{1}{2}E_v = -\tfrac{1}{2}E_v$，对$G$求导可得$\langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle = \tfrac{1}{2}G_u$。所以
$$ \langle \mathbf{e}_1', \mathbf{e}_2 \rangle = \frac{-E_v\,u' + G_u\,v'}{2\sqrt{EG}} . $$
:::

第九章在每一定向坐标图中都证明了同一个公式，也允许$F \ne 0$。在那里，框架引理（@lem:lgb-frame）给出@eq:lgb-kappa-g，只是用$\mathbf{e}_2 = \mathbf{N} \times \mathbf{e}_1$代替了$\mathbf{x}_v/\sqrt{G}$。当$F = 0$时，两个框架相同，第九章中的项$a\,u' + b\,v'$就是@eq:geo-liouville中的那个分数。

这个公式再次表明$\kappa_g$是内在的。在坐标图的坐标线上，公式很简单。一条$u$线中$v$为常数，速度为$u' = 1/\sqrt{E}$，所以有$\theta = 0$；一条$v$线有$\theta = \pi/2$和$v' = 1/\sqrt{G}$。所以
$$ \kappa_g(u\text{-line}) = -\frac{E_v}{2E\sqrt{G}} , \qquad \kappa_g(v\text{-line}) = \frac{G_u}{2G\sqrt{E}} . $$ {#eq:geo-kg-lines}
在旋转曲面$\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$上，若$\varphi > 0$，则有$E = \varphi^2$、$F = 0$和$G = \varphi'^2 + \psi'^2$。子午线即$v$线有$\kappa_g = 0$，因为$G_u = 0$。纬线即$u$线有$\kappa_g = -\varphi'/(\varphi\sqrt{G})$。在@ex:geo-transport-latitude的球面上，$\varphi = \cos v$且$G = 1$，所以有$\kappa_g = \tan v$，其中用的是坐标图的法向量，在这里也就是外法向量。一条纬线恰好在$\kappa_g = 0$处满足$\varphi' = 0$，即在曲面最宽或最窄处。

::: check chk:geo-geodesic-curvature
1. 求平面$z = 0$中半径为$r$的圆的$k_n$和$\kappa_g$，法向量为$(0, 0, 1)$。
2. 单位球面上的一条曲线在某点处有 $\kappa = 2$。那么 $\lvert \kappa_g \rvert$ 在该点可能是什么？
3. 使用@eq:geo-kg-lines求$\kappa_g$，其中@ex:egr-polar的极坐标图中的光线为$\theta = \text{const}$，圆为$r = \text{const}$，法线为$(0, 0, 1)$。
:::
