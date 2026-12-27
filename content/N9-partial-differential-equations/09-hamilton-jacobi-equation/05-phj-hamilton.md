---
title: 柯西问题
---

从现在起，一个变量是时间。给定$H \colon \mathbb{R}^n \to \mathbb{R}$和$g \colon \mathbb{R}^n \to \mathbb{R}$。**哈密顿-雅可比方程的柯西问题**是
$$ u_t + H(\nabla u) = 0 \quad \text{in } \mathbb{R}^n \times (0, \infty) , \qquad u(x, 0) = g(x) . $$ {#eq:phj-cauchy}
函数$H$称为哈密顿量。该名称源自力学，其中$H$是能量，也依赖于$x$。我们的主要例子是$H(p) = \frac12 |p|^2$。本节中解是光滑的。

## 哈密顿方程

先设$H = H(p, x)$是$C^2$类的，并且也依赖于$x$。方程是关于$n + 1$个变量$(x, t)$的@eq:phj-general，其中$F = p_t + H(p, x)$，$p_t$表示斜率$u_t$。方程组@eq:phj-system包含$t' = 1$，所以我们用$t$作参数。其他方程是
$$ x' = D_pH(p, x) , \qquad p' = -D_xH(p, x) , \qquad z' = p \cdot D_pH(p, x) - H(p, x) . $$ {#eq:phj-hamilton}
对于$z'$我们用了$p_t = -H$。前两个是力学中的哈密顿方程，其中位置是$x$，动量是$p$。这时值$z = u$是沿路径的积分。

在问题@eq:phj-cauchy中，$H$不依赖于$x$。因此$p$沿每条特征线是常数，$x' = DH(p)$也是常数。从$\xi$出发的特征线有$p = \nabla g(\xi)$，并且
$$ x = X(\xi, t) = \xi + tDH(\nabla g(\xi)) , \qquad u = g(\xi) + t \big( p \cdot DH(p) - H(p) \big) . $$ {#eq:phj-lines}
所以特征线是直线。它们使斜率保持不变，值以恒定速率变化。

::: proposition prop:phj-smooth (光滑解) {lean="none: needs the method of characteristics for the Hamilton-Jacobi equation, which Mathlib does not have"}
设$H, g \in C^2(\mathbb{R}^n)$，设$V = DH \circ \nabla g$，并假设对所有$\xi \in \mathbb{R}^n$有$\lVert DV(\xi) \rVert \le M$，其中$M > 0$。那么@eq:phj-cauchy在$\mathbb{R}^n \times [0, \frac1M)$上恰有一个$C^2$类解。它由@eq:phj-lines给出。
:::

::: proof
存在性。设$0 \le t < \frac1M$。映射$V$是利普希茨的，常数为$M$（@cor:chain-convex-lipschitz）。对每个$x$，映射$\xi \mapsto x - tV(\xi)$是$\mathbb{R}^n$上的压缩映射，并且恰有一个不动点（@thm:cmap-banach）。因此$X(\cdot, t)$是$\mathbb{R}^n$的双射。它的导数$I + tDV$可逆，因为对$w \ne 0$有$|tDV w| \le tM|w| < |w|$。对$(\xi, t) \mapsto (X(\xi, t), t)$应用@thm:inverse-function，逆映射$\xi(x, t)$是$C^1$类的，在$t = 0$处也是，因为同样的论证对$-\frac1M < t < 0$也成立。

设$p = \nabla g(\xi)$和$Z(\xi, t) = g(\xi) + t(p \cdot DH(p) - H(p))$，并设$u(x, t) = Z(\xi(x, t), t)$。对$u(X, t) = Z$在$\xi_j$中求导。由于$\partial_j H(p) = DH(p) \cdot \partial_j p$，两项相消：
$$ \nabla u \cdot \partial_j X = p_j + t \big( \partial_j p \cdot DH(p) + p \cdot \partial_j V - \partial_j p \cdot DH(p) \big) = p_j + tp \cdot \partial_j V = p \cdot \partial_j X . $$
向量$\partial_j X$构成一组基，因此$\nabla u = p = \nabla g(\xi(x, t))$。式$t$中的导数得到$u_t + \nabla u \cdot V = p \cdot DH(p) - H(p)$，所以$u_t = -H(p) = -H(\nabla u)$。两个导数均为$C^1$类，因此$u$为$C^2$类，且$u(x, 0) = g(x)$。

唯一性。设$v$是另一个$C^2$解，设$x(t)$满足$x' = DH(\nabla v(x, t))$，且$x(0) = \xi$。如同@prop:phj-characteristics中，$\nabla v(x(t), t)$是常数，等于$\nabla g(\xi)$。所以只要它存在，就有$x(t) = X(\xi, t)$。它保持有界，所以它在$[0, \frac1M)$上存在。于是$\frac{d}{dt}v(x(t), t) = p \cdot DH(p) - H(p)$，且$v(X(\xi, t), t) = Z(\xi, t)$。由于$X(\cdot, t)$是满射，$v = u$。
:::

## 光滑解的终结

在一维情形下，精确时间已经知道。设$u$是$C^2$类的，并设$w = u_x$。方程$u_t + H(u_x) = 0$对$x$求导得
$$ w_t + H'(w)w_x = 0 , \qquad w(x, 0) = g'(x) . $$ {#eq:phj-slope}
这是关于@thm:pfo-breaking、带有$a = H'$的方程。如果$\inf (H' \circ g')'$为负且有限，那么$w$存在到$T = -1/\inf (H' \circ g')'$为止，而在更长的区间上不存在$C^2$解$u$。到$T$为止，解是$u(x, t) = g(0) + \int_0^x w(y, t) \, dy - \int_0^t H(w(0, \tau)) \, d\tau$，因为这给出$u_x = w$和$u_t = -H(w)$。

例如，$H(p) = \frac12 p^2$和$g(x) = \arctan x$给出$w_t + ww_x = 0$，其中$w(x, 0) = \frac{1}{1 + x^2}$，并给出$T = \frac{8}{3\sqrt3} = 1.5396$。此时$u_{xx} = w_x$变得无界，但$0 < u_x \le 1$。因此人们希望把$u$继续为有角的连续函数。下一个例子说明一个角会怎样。@sec:phj-hopf-lax推导了它的公式。

::: example ex:phj-corners (数据中的角)
设$n = 1$和$H(p) = \frac12 p^2$。对于数据$g(x) = |x|$，设
$$ u(x, t) = \begin{cases} |x| - \frac t2 , & |x| \ge t , \\ \frac{x^2}{2t} , & |x| \le t . \end{cases} $$ {#eq:phj-ramp}
对于$|x| > t$有$u_t = -\frac12$和$u_x = \pm 1$。对于$|x| < t$有$u_t = -\frac{x^2}{2t^2}$和$u_x = \frac xt$。所以方程在两个区域都成立。在直线$|x| = t$上，值和斜率一致，所以$u$对$t > 0$是$C^1$类的。数据的角立刻消失。

对于数据 $g(x) = -|x|$ 设
$$ u(x, t) = -|x| - \tfrac t2 . $$ {#eq:phj-corner}
方程对$x \ne 0$成立。位于$x = 0$的角在所有时间都存在。@fig:phj-corner显示了两个解。
:::

::: figure fig:phj-corner {fig=n9-phj-corner width=0.95}
$u_t + \frac12 (u_x)^2 = 0$在时间$t = 0, 1, 2$的两个解。(a) 数据$g = |x|$，有一个向下的角。对于$t > 0$，它在$|x| \le t$上被抛物线$\frac{x^2}{2t}$替代。(b) 数据$g = -|x|$，有一个向上的角。它保持存在，图像以速度$\frac12$向下移动。
:::

特征线解释了区别。对于$g = |x|$，它们左边从速度$u_x = -1$出发，右边从速度$1$出发。它们留下一个空区域$|x| < t$，直线$x = pt$以$|p| \le 1$填满它。对于$g = -|x|$，它们彼此靠近，终止于角处。

::: check chk:phj-hamilton
1. 写出 $H(p, x) = \frac12 p^2 + x$ 的哈密顿方程，其中 $n = 1$，并求解。
2. 设$H(p) = \frac12 p^2$，并设$g \in C^2(\mathbb{R})$为凸函数，且$g''$有界。该光滑解能存在多久？
:::
