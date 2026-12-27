---
title: 图表
---

我们把$\mathbb{R}^n$的点写成$(z, t)$的形式，用$z \in \mathbb{R}^{n-1}$和$t \in \mathbb{R}$表示。设$D \subset \mathbb{R}^{n-1}$是开集，且$u \colon D \to \mathbb{R}$为利普希茨连续。集合$\{ (z, t) : z \in D, \, t < u(z) \}$是图形下方的区域。由@prop:fper-lipschitz和@prop:arco-surfaces可知，其在$A \times \mathbb{R}$中的周长为
$$ \int_A \sqrt{1 + |\nabla u|^2} \, dz \qquad \text{for open } A \Subset D , $$ {#eq:mnsr-graph-area}
及其在$(z, u(z))$处的外法向量是
$$ \nu = \frac{(-\nabla u, 1)}{\sqrt{1 + |\nabla u|^2}} \qquad \text{for almost every } z \in D . $$ {#eq:mnsr-graph-normal}
一个以边界值具有最小面积的函数 $u \in C^2(D)$ 满足 @def:eql-minimal-surface 的最小曲面方程。
$$ \operatorname{div} \frac{\nabla u}{\sqrt{1 + |\nabla u|^2}} = 0 . $$ {#eq:mnsr-equation}
我们从极小值点推导到方程，再从方程回到极小值点。

## Lipschitz 边界是光滑的

::: theorem thm:mnsr-lipschitz-smooth (利普希茨蕴含光滑) {lean="none: Mathlib has no sets of finite perimeter"}
设$E$是$U$中的一个最小值点。设$D \subset \mathbb{R}^{n-1}$是一个开球，$J \subset \mathbb{R}$是一个有界开区间，且满足$Z = D \times J \Subset U$。假设$\partial E \cap Z$是Lipschitz函数$u \colon D \to J$的图像。则$u \in C^\infty(D)$成立，且$u$是@eq:mnsr-equation的解。集合$E \cap Z$是图像$Z$的两边之一，除了一个零测集外。
:::

::: proof
*边。*$Z$在图形上方和下方的两部分都连通，且都不含$\partial E$中的点。因此，除一个零测集外，这两部分各自要么在$E$内，要么在$E$外。如果两部分都在$E$内，或者都在外，那么$D1_E = 0$在$Z$中成立，而$\partial E \cap Z$会是空集。所以$E$是其中一边。反射$t \mapsto -t$和取补集都不改变结论，因此不妨设$E$是下方的那部分。

*弱方程。* 设$\varphi \in C_c^\infty(D)$。函数$u$连续，取值于$J$，因此当$|s|$很小时，函数$u + s\varphi$在$\varphi$的支撑集上的图像位于$Z$的一个紧子集内。该图像在$Z$下方围成的区域，连同$E \setminus Z$，构成一个竞争区域。因此，函数
$$ s \mapsto \int_D \sqrt{1 + |\nabla u + s \nabla\varphi|^2} \, dz $$
在$s = 0$处取得最小值。我们可以在积分号下求导，因为被积函数在$s$处的导数有界。这给出
$$ \int_D \frac{\nabla u \cdot \nabla\varphi}{\sqrt{1 + |\nabla u|^2}} \, dz = 0 \qquad \text{for all } \varphi \in C_c^\infty(D) . $$ {#eq:mnsr-weak-equation}

*光滑性。* 函数$G(p) = \sqrt{1 + |p|^2}$是凸函数，但当$|p| \to \infty$时，$D^2G(p)$的特征值趋向于$0$。因此@thm:edg-smooth不适用于$G$。设$M$是$|\nabla u|$的一个上界。在@ex:edg-area中存在一个函数$\tilde G \in C^\infty(\mathbb{R}^{n-1})$，在$|p| \le M$上满足$\tilde G(p) = G(p)$，且$D^2\tilde G$的特征值介于两个正常数之间。于是$\nabla\tilde G(\nabla u) = \nabla G(\nabla u)$几乎处处成立，且$u \in H^1(D)$是$\operatorname{div} \nabla\tilde G(\nabla u) = 0$的弱解。由@thm:edg-smooth得$u \in C^\infty(D)$。现在我们在@eq:mnsr-weak-equation中分部积分，得到@eq:mnsr-equation在每个点处成立。
:::

@thm:edg-smooth的证明包含德吉奥吉、纳什和莫泽的定理（@thm:edg-holder）以及绍德尔的估计（@thm:esc-higher）。对于 N11 省略的$n = 2$，@eq:mnsr-weak-equation表明$u'/\sqrt{1 + u'^2}$是常数。因此$u$是仿射的。

## 一个解给出一个极小化点

::: theorem thm:mnsr-graph-minimizes (最小曲面具有最小周长) {lean="none: Mathlib has no sets of finite perimeter"}
设$D \subset \mathbb{R}^{n-1}$为开集，且$u \in C^2(D)$是最小曲面方程的解。则$E = \{ (z, t) : z \in D, \, t < u(z) \}$是$D \times \mathbb{R}$中的极小化点。
:::

::: proof
@eq:mnsr-graph-normal中的法线不包含$t$方向。因此它在整个$D \times \mathbb{R}$上定义了一个场。
$$ X(z, t) = \frac{(-\nabla u(z), 1)}{\sqrt{1 + |\nabla u(z)|^2}} , \qquad |X| = 1 , \qquad \operatorname{div} X = -\operatorname{div} \frac{\nabla u}{\sqrt{1 + |\nabla u|^2}} = 0 . $$ {#eq:mnsr-calibration}
它是$C^1$类的，且在图形上$X = \nu_E$（@fig:mnsr-calibration）。设$F$是$W$中的竞争区域，满足$P(F; W) < \infty$，并设$A$是$E \Delta F$的闭包。取$\zeta \in C_c^\infty(W)$，其中$0 \le \zeta \le 1$且$\zeta = 1$在$A$的邻域内。在$A$上有$\operatorname{div}(\zeta X) = \operatorname{div} X = 0$。因此$E$与$F$对$\operatorname{div}(\zeta X)$的积分相同，而@eq:fper-normal给出
$$ \int \zeta \, d|D1_E| = \int \zeta X \cdot \nu_E \, d|D1_E| = \int \zeta X \cdot \nu_F \, d|D1_F| \le \int \zeta \, d|D1_F| . $$ {#eq:mnsr-calibrated}
在$A$之外，$E$和$F$的测度一致，且$\zeta = 1$在$A$上成立。因此$P(E; A) \le P(F; A)$。
:::

集合$D$不必是凸集，我们也不关心$u$在$\partial D$处的取值。竞争者不必是图形。具有这三个性质的场称为该曲面的*校准*：长度$1$，散度$0$，且在曲面上等于法向量。我们在@ex:fper-two-arcs中使用了这种方法，第九章给出了它的普遍形式。

::: figure fig:mnsr-calibration {fig=n20-mnsr-calibration width=0.9}
图形的法向量场，上下平移。箭头不随高度变化。对于最小曲面方程的解，该场的散度为$0$。虚线是竞争区域的边界，其面积至少等于该场穿过它的通量。
:::

::: example ex:mnsr-scherk (舍尔克曲面)
设 $Q = (-\frac\pi2, \frac\pi2)^2$ 和
$$ u(x, y) = \log \frac{\cos x}{\cos y} . $$ {#eq:mnsr-scherk}
则$u_x = -\tan x$，$u_y = \tan y$，$u_{xy} = 0$，$u_{xx} = -(1 + \tan^2 x)$，且$u_{yy} = 1 + \tan^2 y$。在两个变量的情形下，方程的形式为@eq:eql-lagrange，并且
$$ (1 + u_y^2) \, u_{xx} - 2 u_x u_y u_{xy} + (1 + u_x^2) \, u_{yy} = -(1 + \tan^2 y)(1 + \tan^2 x) + (1 + \tan^2 x)(1 + \tan^2 y) = 0 . $$
因此图形下方的区域是$Q \times \mathbb{R}$中的极小化点。公式在$\cos x \cos y > 0$时成立。这是边长为$\pi$的国际象棋棋盘上黑格组成的集合。在$Q$中，函数$u$在边$x = \pm\frac\pi2$上趋于$-\infty$，在边$y = \pm\frac\pi2$上趋于$+\infty$（@fig:mnsr-scherk）。在正方形的角上，$u$没有极限。在边上法向量变为水平，因为$|\nabla u| \to \infty$。方程的解不能把$u$延拓越过任一边。
:::

::: figure fig:mnsr-scherk {fig=n20-mnsr-scherk width=0.95}
(a) 正方形$Q$一部分上方的舍尔克曲面，在高度$\pm 2.2$处截断。(b) 满足$\cos x \cos y > 0$的正方形，以及中间正方形中$u$的等值线。在其两条对角线上$u = 0$。
:::

在$\mathbb{R}^{n-1}$上解是仿射的吗？对于$n = 3$，我们将在第11.7节证明这一点。第12章在所有维数下回答这个问题。

::: check chk:mnsr-graphs
1. 如果要求在$\mathbb{R}^n$中而不在$D \times \mathbb{R}$中取竞争集，为什么@thm:mnsr-graph-minimizes的证明对图形下方的区域不适用？
2. 设$E$是$|x|$在$n = 2$时的图形下方的区域。@thm:mnsr-lipschitz-smooth的证明中，哪一步说明$E$不是极小化点？
3. 求舍尔克曲面在$(0, 0)$上方一点和$(\frac\pi4, 0)$上方一点的单位法向量。
:::
