---
title: 一阶线性方程
---

形式如下的方程
$$ y' + p(x)\, y = q(x) , $$ {#eq:ode-linear}
其中函数$p$和$q$在区间$I$上，这样的方程是一阶**线性微分方程**。它之所以是线性的，是因为$y$和$y'$都只出现一次幂，且不互相相乘。如果$q = 0$，方程是齐次的。方程$y' = ky$和$y' = y - x$是线性的；$y' = y^2$不是。

@thm:exp-ode-unique的证明把$y' - ky$乘以$e^{-kx}$，并找到一个导数。这里也这样做。设$P$是$p$的一个原函数。由乘积法则和链式法则，
$$ \big( e^{P(x)} y \big)' = e^{P(x)} \big( y' + p(x) y \big) . $$
所以乘以$e^{P(x)}$后，@eq:ode-linear的左边是$e^{P} y$的导数。因子$e^{P(x)}$称为**积分因子**。

::: theorem thm:linear-first-order (一阶线性方程)
设$p$和$q$在区间$I$上连续，设$x_0 \in I$和$y_0 \in \mathbb{R}$，并设$P(x) = \int_{x_0}^x p(t)\,dt$。问题$y' + p(x)y = q(x)$，$y(x_0) = y_0$在$I$上恰有一个解，即
$$ y(x) = e^{-P(x)} \left( y_0 + \int_{x_0}^x e^{P(t)} q(t)\,dt \right) . $$ {#eq:ode-linear-solution}
:::

::: proof
由@thm:ftc-first可知，$P$可导，且$P' = p$；又因为$e^{P} q$连续，函数$Q(x) = \int_{x_0}^x e^{P(t)} q(t)\,dt$也可导，且$Q' = e^{P} q$。所以$y = e^{-P}(y_0 + Q)$可导，并且
$$ y' = -p\, e^{-P} (y_0 + Q) + e^{-P} e^{P} q = -p\,y + q . $$
此外，$y(x_0) = e^0 (y_0 + 0) = y_0$。现在设$z$是$I$上的任意解。则$(e^{P} z)' = e^{P}(z' + pz) = e^{P} q = Q'$，所以由@prop:zero-derivative-constant可知，$e^{P} z - Q$在$I$上是常数。在$x_0$处，它的值为$y_0$。因此$e^{P} z = y_0 + Q$，且$z = y$。
:::

::: lean thm:linear-first-order
:::

与@ex:ode-separable-blowup中$y' = y^2$的解不同，线性方程的解在$p$和$q$都连续的整个区间上都存在。公式@eq:ode-linear-solution也显示了所有解的结构。把$y_0$换成任意常数$C$，就得到一个特解加上$Ce^{-P}$，而函数$Ce^{-P}$是齐次方程的解。@eq:ode-linear的两个解之差满足齐次方程，就像代数中线性方程组的情形一样。

::: example ex:ode-linear-direction (方向场的方程)
@fig:ode-direction-field对应的方程$y' = y - x$可以写成$y' - y = -x$，其中$p = -1$，$q = -x$。一个积分因子是$e^{-x}$，且$(e^{-x} y)' = -x e^{-x}$。分部积分得$\int -x e^{-x}\,dx = (x + 1) e^{-x} + C$，所以$e^{-x} y = (x + 1)e^{-x} + C$，并且
$$ y = x + 1 + Ce^x . $$
这些是@fig:ode-direction-field中的曲线，而$C = 0$给出直线$y = x + 1$。
:::

::: example ex:ode-forced (一个非齐次方程)
解$y' + y = \sin x$。这里$P = x$，我们先找一个形如$a \sin x + b \cos x$的解。它的导数是$a \cos x - b \sin x$，所以$y' + y = (a - b)\sin x + (a + b)\cos x$。这等于$\sin x$，因此需要$a - b = 1$和$a + b = 0$，即$a = \tfrac12$和$b = -\tfrac12$。所有解为
$$ y(x) = \tfrac12 (\sin x - \cos x) + Ce^{-x}, \qquad C = y(0) + \tfrac12 . $$
$Ce^{-x}$这一项记录初始值的影响，并逐渐减弱。经过几个单位的$x$后，每个解都跟随周期解$\tfrac12(\sin x - \cos x)$，如@fig:ode-integrating-factor所示。当$x = 5$时，这一项小于$e^{-5}|C| = 0.0067\,|C|$。
:::

::: figure fig:ode-integrating-factor {fig=n1-integrating-factor width=0.8}
$y' + y = \sin x$在$[0, 12]$上满足$y(0) = -2, -1, 0, 1, 2$的解，以及周期解$\tfrac12(\sin x - \cos x)$（彩色）。一个解与周期解之差是$Ce^{-x}$，所以所有曲线都趋近于那条彩色的曲线。
:::

这类模型的一个例子是靠阳光加热的房间，其温度$y$会随着外界温度变化而延迟变化。另一个是物体在温度为$A$的房间中遵循牛顿冷却定律$T' = -k(T - A)$（@exr:ode-cooling）。

::: check chk:ode-linear
1. 解 $y' + 2y = 4$，$y(0) = 0$。
2. 解 $y' - y/x = x$ 在 $(0, \infty)$ 上。使用积分因子 $1/x$。
3. 用@ex:ode-forced说明为何$y' + y = \sin x$的每一个解都满足$\left| y(x) - \tfrac12 (\sin x - \cos x) \right| = \left| y(0) + \tfrac12 \right| e^{-x}$。
:::
