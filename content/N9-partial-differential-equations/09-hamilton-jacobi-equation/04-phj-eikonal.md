---
title: 程函方程
---

我们在平面中求解$|\nabla u| = 1$，在一条光滑曲线上取$u = 0$，并寻找光滑解终止的第一个点。设$\gamma \colon I \to \mathbb{R}^2$是一条曲线，属于$C^2$类，且在开区间$I$上$|\gamma'| = 1$；设$J(x_1, x_2) = (-x_2, x_1)$，并设$\nu(y) = J\gamma'(y)$是其左侧的单位法向量。@eq:cur-signed-curvature的有向曲率$\kappa$定义为$\gamma'' = \kappa \nu$。在曲线向$\nu$弯曲的地方，曲率为正。由于$J^2 = -1$，我们有$\nu' = J\gamma'' = \kappa J\nu = -\kappa\gamma'$。

我们取 $F = \frac12 (|p|^2 - 1)$。特征系统 @eq:phj-system是
$$ x' = p , \qquad z' = |p|^2 = 1 , \qquad p' = 0 . $$
由@eq:phj-admissible，曲线上的斜率垂直于曲线，其长度为$1$。我们选取$\nu$。解为
$$ X(y, s) = \gamma(y) + s\nu(y) , \qquad Z = s , \qquad P = \nu(y) . $$ {#eq:phj-normals}
所以，特征线是曲线的直法线，而值$s$是沿法线的长度。

::: proposition prop:phj-eikonal (到曲线的距离与第一焦点) {lean="none: Mathlib has no distance to a curve with the first focal point and no smoothness of the distance function"}
设$\gamma$、$\nu$和$\kappa$如上所述。

1. 每一个$y_0 \in I$都有一个区间$V_0 \ni y_0$和一个开集$N \supseteq \gamma(V_0)$，其中方程$|\nabla u| = 1$在$N$上有且仅有一个$C^2$解$u$，且该解满足$u = 0$在$\gamma(V_0)$上，$\nabla u(\gamma(y_0)) = \nu(y_0)$。它由$u(\gamma(y) + s\nu(y)) = s$给出。
2. 设$D \subseteq N$是围绕$\gamma(y_0)$的开圆盘。若$x$足够接近$\gamma(y_0)$，则$|u(x)|$是$x$到弧$\gamma(V_0) \cap D$的距离。
3. $X$的导数在$(y, s)$处可逆当且仅当$s\kappa(y) \ne 1$。对于$\kappa(y) > 0$，它首先在$s = \frac{1}{\kappa(y)}$处的法线方向上失效，即曲率圆的中心。
4. 如果$y \in I$，且$\gamma(y)$是曲线上离$x$最近的点，那么$x = \gamma(y) + s\nu(y)$，其中$|s| = |x - \gamma(y)|$，且$s\kappa(y) \le 1$。
:::

::: proof
第一部分是@thm:phj-local在$n = 2$、$g = 0$和$p_0 = \nu(y_0)$下的情形。矩阵@eq:phj-noncharacteristic有正交归一的列向量$\gamma'(y_0)$和$\nu(y_0)$。定理的证明给出了该公式。

第二部分：对$x \in D$，以及每个满足$\eta \in V_0$的点$\gamma(\eta) \in D$，沿线段的均值不等式给出$|u(x)| = |u(x) - u(\gamma(\eta))| \le |x - \gamma(\eta)|$。如果$x$充分接近$\gamma(y_0)$，那么$x = \gamma(y) + s\nu(y)$成立，其中$y$充分接近$y_0$，使得$\gamma(y) \in D$成立。对这个点有$|x - \gamma(y)| = |s| = |u(x)|$。因此$|u(x)|$是最小值。

第三部分：由@eq:phj-normals、$X_y = \gamma' + s\nu' = (1 - s\kappa)\gamma'$和$X_s = \nu$得$\det(X_y, X_s) = 1 - s\kappa(y)$。曲率圆的圆心是$\gamma + \frac1\kappa \nu$（@def:osculating-circle）。

第4部分：函数$f(\eta) = \frac12 |x - \gamma(\eta)|^2$在$\eta = y$处取得最小值。因此$f'(y) = -(x - \gamma) \cdot \gamma' = 0$，由此得$x - \gamma(y) = s\nu(y)$。此外$0 \le f''(y) = |\gamma'|^2 - (x - \gamma) \cdot \gamma'' = 1 - s\kappa(y)$。
:::

点$\gamma(y) + \frac{1}{\kappa(y)}\nu(y)$是$y$处法线的焦点。沿曲线法线射出的光线会在那里变亮。焦点构成焦点曲线，即曲率中心的曲线。由第4部分可知，法线给出的到曲线的距离最多到它的焦点。它可能更早停止，因为曲线的另一部分更近。

::: example ex:phj-parabola (到曲线的距离：抛物线)
设曲线为$\gamma(a) = (a, a^2)$，其法线$\nu = \frac{(-2a, 1)}{\sqrt{1 + 4a^2}}$指向上方。其曲率是$\kappa = 2(1 + 4a^2)^{-3/2}$。因此，焦点为
$$ \gamma + \frac1\kappa \nu = (a, a^2) + \frac{1 + 4a^2}{2} (-2a, 1) = \big( {-4a^3} , \; 3a^2 + \tfrac12 \big) . $$
焦点曲线是$16(x_2 - \frac12)^3 = 27x_1^2$，在$(0, \frac12)$处有尖点。最短的焦距离是$\frac12$，在顶点处，这里曲率$2$最大。

点$(0, h)$到轴上点的距离的平方，是在$a$上$a^2 + (a^2 - h)^2$的最小值，它是关于$a^2 \ge 0$的二次函数。对于$h > 0$，它给出
$$ d(0, h) = \begin{cases} h , & 0 < h \le \frac12 , \\ \sqrt{h - \frac14} , & h \ge \frac12 . \end{cases} $$
对于$h > \frac12$有两个最近点，满足$a = \pm\sqrt{h - 1/2}$。因此光滑解在尖点处结束，一条角线从那里开始（@prop:phj-distance），如@fig:phj-parabola所示。
:::

::: figure fig:phj-parabola {fig=n9-phj-parabola width=0.75}
抛物线$x_2 = x_1^2$内侧的法线，每条都画到它的焦点$(-4a^3, 3a^2 + \frac12)$，其中$a = -1, -\frac{9}{10}, \dots, 1$。焦点曲线在$(0, \frac12)$处有尖点，到顶点的距离是$\frac12$。在尖点上方的虚线上，到曲线的距离有一个角。
:::

开口的椭圆在长轴两端有最大曲率$2$。因此角在那里于时间$\frac12$开始（@exr:phj-ellipse）。

## 两种速度

设光在线$x_2 = 0$下方的速度为$c_1$，在上方的速度为$c_2$。一个平面波前从下方沿方向$(\sin \theta_1, \cos \theta_1)$到达，使得对$x_2 \le 0$有$u = \frac{1}{c_1}(x_1 \sin \theta_1 + x_2 \cos \theta_1)$。我们寻找一个连续的$u$，它在线的每一侧都是$C^1$类的（每一侧为闭集）。

两侧在线上的值相同，所以那里有相同的导数$u_{x_1}$。如果上方的梯度是$\frac{1}{c_2}(\sin \theta_2, \cos \theta_2)$，那么
$$ \frac{\sin \theta_1}{c_1} = \frac{\sin \theta_2}{c_2} . $$ {#eq:phj-snell}
这是斯涅尔折射定律。线上方的解是$u = \frac{1}{c_2}(x_1 \sin \theta_2 + x_2 \cos \theta_2)$。波前在线上有一个角，如@fig:phj-snell所示。

::: figure fig:phj-snell {fig=n9-phj-snell width=0.75}
一个平面波前穿过两种介质的交线，下方速度为$c_1 = 1$，上方速度为$c_2 = \frac23$。这里$\sin \theta_1 = \frac35$且$\sin \theta_2 = \frac25$，因此$\theta_1 = 36.9^\circ$且$\theta_2 = 23.6^\circ$。细线是时间间隔$0.36$处的波前，箭头是特征线。
:::

::: check chk:phj-eikonal
1. 这条曲线是沿逆时针方向走一圈的单位圆。它的法线的焦点在哪里？
2. 波前速度从$1$变为$2$。在哪些角度$\theta_1$下，第二侧存在波前？
:::
