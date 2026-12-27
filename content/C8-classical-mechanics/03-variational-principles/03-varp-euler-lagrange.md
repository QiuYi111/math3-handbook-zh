---
title: 欧拉-拉格朗日方程
---

变分公式与基本引理将关于所有曲线的问题转化为一个关于单条曲线的微分方程 [@arnold1989, §12]。

## 这个方程

::: theorem thm:varp-euler-lagrange (欧拉-拉格朗日方程)
设$q \colon [a, b] \to \mathbb{R}^n$为一条可容许曲线，且$t \mapsto L_v(q(t), q'(t), t)$为$C^1$。当$L$和$q$为$C^2$时成立。则$q$是$S$的驻曲线，当且仅当
$$ \frac{d}{dt} \frac{\partial L}{\partial v^i}(q, q', t) = \frac{\partial L}{\partial q^i}(q, q', t) , \qquad i = 1, \dots, n , \quad a \le t \le b . $$ {#eq:varp-euler-lagrange}
这是$L$的**欧拉-拉格朗日方程**。
:::

::: proof
沿$f = L_q - \frac{d}{dt}L_v$作$q$，一个连续函数。对于$h$满足$h(a) = h(b) = 0$，@eq:varp-first-variation-parts给出$\delta S(q)[h] = \int_a^b f \cdot h \, dt$。若$f = 0$，则$q$为驻点。若$q$为驻点，则积分对所有在$a$和$b$附近消失的光滑函数$h$皆为零，并由@lem:varp-fundamental得$f = 0$。
:::

::: lean thm:varp-euler-lagrange
:::

这个方程是局部的：一条静止曲线的一段也是静止的。它是第二章的拉格朗日方程，现在适用于任意的被积函数。对于$L = \frac12 v^2 - \frac12 q^2$，它变为$q'' = -q$，即振子的方程。

::: example ex:varp-lines (直线)
$\mathbb{R}^n$的长度在集合$v \ne 0$上具有$L = \lvert v \rvert$。然后$L_q = 0$和$L_v = v/\lvert v \rvert$。一条正则$C^2$曲线$\sigma$是驻点当且仅当$\sigma'/\lvert\sigma'\rvert$为常数，即当$\sigma$是一条线段，以任意速度沿一个方向运行。对于平面中的$y(x)$，@exr:varp-lines也得到相同的结果。
:::

## 一个一阶积分

::: proposition prop:varp-beltrami (贝尔特拉米恒等式)
设 $L(q, v)$ 等于 $C^2$ 且不依赖于 $t$，且设 $q$ 是一条 $C^2$ 可容曲线。若 $q$ 满足 @eq:varp-euler-lagrange，则
$$ q' \cdot L_v(q, q') - L(q, q') = \text{const} . $$ {#eq:varp-beltrami}
反之，设$n = 1$，设@eq:varp-beltrami成立，且$[a, b]$的每个子区间包含一个满足$q' \ne 0$的点。则$q$是@eq:varp-euler-lagrange的解。
:::

::: lean prop:varp-beltrami
:::

证明是 @exr:varp-beltrami。它基于恒等式
$$ \frac{d}{dt}\big( q' \cdot L_v - L \big) = q' \cdot \Big( \frac{d}{dt} L_v - L_q \Big) . $$ {#eq:varp-beltrami-identity}
在力学中，@eq:varp-beltrami的左边是能量函数（@def:lagm-energy-function）。对于$n = 1$，它将欧拉-拉格朗日方程化为一阶方程。

::: pitfall pit:varp-constants (一阶积分的常数解)
一条常曲线具有$q' = 0$，因此满足@eq:varp-beltrami对每一个$L$成立。它仅在$L_q = 0$处满足欧拉-拉格朗日方程。每次使用@eq:varp-beltrami后，需检查$q' = 0$的位置。
:::

## 最速降线

对于一根形状为曲线$y(x)$在$0 \le x \le a$上的导线，@eq:varp-descent-time是积分的值。
$$ L(y, y') = \sqrt{\frac{1 + y'^2}{2gy}} , \qquad y > 0 . $$ {#eq:varp-brachistochrone-l}
在$x = 0$处，导线有$y = 0$，且那里$L$未定义。

::: proposition prop:varp-brachistochrone (最速降线) {lean="none: the proof needs a change of variables for curves that are not smooth at the start, which is not done in Lean"}
设 $a > 0$、$b > 0$ 和 $r > 0$。

1. 摆线$x = r(\theta - \sin\theta)$、$y = r(1 - \cos\theta)$、$0 < \theta < 2\pi$的图形满足@eq:varp-brachistochrone-l在$0 < x < 2\pi r$上的欧拉-拉格朗日方程。
2. 恰有唯一一组$r > 0$和$\theta_1 \in (0, 2\pi)$，给出满足$(x(\theta_1), y(\theta_1)) = (a, b)$的摆线。其下滑时间为$\theta_1\sqrt{r/g}$。
3. 考虑$y \colon [0, a] \to \mathbb{R}$中所有连续函数，满足$y(0) = 0$和$y(a) = b$，并且在$(0, a]$上为正且为$C^1$。其中，第2问中的摆线下滑时间最短，并且它是唯一达到该时间的函数。
:::

图@fig:varp-cycloid中画出了其中三条曲线。

::: figure fig:varp-cycloid {fig=c8-varp-cycloid width=0.8}
半径为$r = 1$的圆在直线$y = 0$下方滚动，圆周上一点画出旋轮线。按比例缩放后的旋轮线是到达各标记点的最速降线。通往$(5, 1)$的那一条先下降到深度$1.789660$，然后再上升。
:::

::: proof
*第1部分。* 在$0 < \theta < 2\pi$上，$dx/d\theta = r(1 - \cos\theta) > 0$成立。所以$y$是$x$的光滑正值函数，且$y' = \sin\theta/(1 - \cos\theta) = \cot(\theta/2)$。由@eq:varp-brachistochrone-l，
$$ y' L_v - L = \frac{1}{\sqrt{2gy}} \Big( \frac{y'^2}{\sqrt{1 + y'^2}} - \sqrt{1 + y'^2} \Big) = \frac{-1}{\sqrt{2g\,y(1 + y'^2)}} . $$ {#eq:varp-brachistochrone-integral}
在摆线$y(1 + y'^2) = 2r\sin^2(\theta/2)/\sin^2(\theta/2) = 2r$上，这是常数。由于$y' = 0$仅在$\theta = \pi$成立，因此@prop:varp-beltrami中的逆命题成立。

*第二部分.* 商 $x/y = (\theta - \sin\theta)/(1 - \cos\theta)$ 不依赖于 $r$。其导数的符号为
$$ (1 - \cos\theta)^2 - (\theta - \sin\theta)\sin\theta = 4\sin\tfrac\theta2 \, \Big( \sin\tfrac\theta2 - \tfrac\theta2\cos\tfrac\theta2 \Big) . $$
当$\varphi = \theta/2 \in (0, \pi)$时，函数$\sin\varphi - \varphi\cos\varphi$在$0$处取值为$0$，导数为$\varphi\sin\varphi > 0$。所以$x/y$严格递增。当$\theta \to 0$时，它趋于$0$；当$\theta \to 2\pi$时，它趋于$\infty$。它恰在一点$\theta_1$处取得值$a/b$，此时$r = b/(1 - \cos\theta_1)$。所用时间为@eq:varp-cycloid-time。

*第3部分。* 令$z = \sqrt y$。则$y' = 2zz'$，并且$\sqrt{2g} \, T = \int_0^a F(z, z') \, dx$，其中
$$ F(z, w) = \sqrt{z^{-2} + 4w^2} , \qquad z > 0 . $$ {#eq:varp-convex-integrand}
这个$F$是向量$(1/z, 2w)$的长度。由于$1/z$是严格凸的，长度随第一分量$1/z > 0$增加而增大，长度是一个凸函数，因此$F$是凸的。在$z$不变的线段上，它严格凸。设$z$属于第2部分的摆线，设$u \ne z$属于另一条有有限时间的曲线。由@prop:ext-convex-tangent知，在每一个$x \in (0, a]$处，
$$ F(u, u') - F(z, z') \ge F_z \cdot (u - z) + F_w \cdot (u' - z') , $$ {#eq:varp-tangent-inequality}
其中导数在$(z, z')$处取值；在$u(x) \ne z(x)$处，由严格凸性及中点处的同一不等式，得到严格不等式。

令$0 < \delta < a$。在$[\delta, a]$上对$z$作变分$z_s$，得到$y$的变分$z_s^2$。由于由第1部分知$y$是驻定的，所以$z$对$F$在$[\delta, a]$上是驻定的。因此$F_z = \frac{d}{dx} F_w$，并且@eq:varp-tangent-inequality的右端是$F_w \cdot (u - z)$的导数。由于$u(a) = z(a)$，左端在$[\delta, a]$上的积分至少为$-F_w(\delta)\,(u(\delta) - z(\delta))$。现在$\lvert F_w \rvert = 4\lvert w \rvert/F \le 2$，且当$\delta \to 0$时$u(\delta) - z(\delta) \to 0$。所以$[0, a]$上的积分至少为$0$。由于@eq:varp-tangent-inequality在某个区间上严格成立，该积分为正。
:::

所以我们不仅知道摆线在起始点以外的每个区间上是驻定的，还知道它是最快的函数图像。该证明不涵盖不是$x$轴上函数图像的曲线。对于$(\pi, 2)$点，@fig:varp-cycloid的第2部分给出$\theta_1 = \pi$和$r = 1$。对于$(1, 1)$，它给出$\theta_1 = 2.412011$和$r = 0.572917$，用时$0.582895$秒，而直线用时$0.638551$秒。对于$(5, 1)$，它给出$\theta_1 = 4.594586 > \pi$、$r = 0.894830$，以及用时$1.387657$秒，而直线用时$2.302328$秒。

## 悬链线

::: example ex:varp-catenary (两环之间的肥皂膜)
半径为$1$、圆心为$(\pm\ell, 0)$且在$x$轴上的两环之间的一张肥皂膜，是面积最小的曲面。以$y(x) > 0$为轮廓线的旋转曲面的面积为$2\pi\int_{-\ell}^{\ell} y\sqrt{1 + y'^2} \, dx$。$L = y\sqrt{1 + y'^2}$的欧拉-拉格朗日方程为
$$ y\,y'' = 1 + y'^2 , $$ {#eq:varp-catenary}
由@exr:varp-catenary给出。其解是悬链线$y = c\cosh((x - x_0)/c)$，其中$c > 0$。端点高度相等给出$x_0 = 0$和$c\cosh(\ell/c) = 1$。令$u = \ell/c$，此式为
$$ \ell = \frac{u}{\cosh u} , \qquad c = \frac{1}{\cosh u} . $$ {#eq:varp-catenary-ends}
$u/\cosh u$的导数与$1 - u\tanh u$同号，所以$u\tanh u$从$0$增大到$\infty$。因此$\ell$先增大到$u^* = 1.199679$，再减小到$0$。它的最大值是$\ell^* = 0.662743$。当$\ell < \ell^*$时，有两条悬链线；当$\ell = \ell^*$时，有一条；当$\ell > \ell^*$时，一条也没有（@fig:varp-catenary）。

当$\ell = 0.5$时，两处颈部的半径为$c = 0.848338$和$0.235095$，面积分别为$5.991797$和$6.845655$。填满两环的两个圆盘面积为$2\pi = 6.283185$。两条悬链线都是驻定的，但第二条甚至不如这些圆盘。
:::

::: figure fig:varp-catenary {fig=c8-varp-catenary width=0.8}
左：经过$(\pm 0.5, 1)$的两条悬链线。右：环与$u = \ell/c$之间的半距离$\ell = u/\cosh u$。一条水平线在$\ell^* = 0.662743$下方与图形相交两次，而在其上方不相交。
:::

::: check chk:varp-euler-lagrange
1. 写出$L = \frac12 t\,v^2$关于$t > 0$的欧拉-拉格朗日方程，并求解它。为什么@prop:varp-beltrami不适用？
2. 曲线$y = c$对最速降线问题满足@eq:varp-beltrami。它是驻定的吗？
3. 求从$(0, 0)$到$(\pi/2 - 1, 1)$的最速降线及其所用时间。
:::
