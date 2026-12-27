---
title: 球
---

## 像点

设$x$为球$B(0, r)$$x \ne 0$内的一个点。位于球外的任意点到球上各点的距离均不与$x$相同。但存在一个点，其到各点的距离与$x$的距离成恒定比例，这已足够。设
$$ \tilde x = \frac{r^2}{|x|^2} \, x . $$ {#eq:pgn-image-point}
这是从$0$出发经过$x$的射线上满足$|x| \, |\tilde x| = r^2$的点。对于$|y| = r$，我们进行计算
$$ |x|^2 |y - \tilde x|^2 = |x|^2 r^2 - 2 r^2 \, x \cdot y + r^4 = r^2 \big( |x|^2 - 2 x \cdot y + r^2 \big) = r^2 |y - x|^2 . $$
因此
$$ |y - x| = \frac{|x|}{r} \, |y - \tilde x| \qquad \text{for } |y| = r . $$ {#eq:pgn-ratio}
@fig:pgn-ball-image展示了原因。三角形$0xy$和$0y\tilde x$在$0$处及$\frac{|x|}{r} = \frac{r}{|\tilde x|}$处有相同的角。因此它们是相似的。

::: figure fig:pgn-ball-image {fig=n9-pgn-ball-image width=0.7}
点$\tilde x$是点$x$关于半径为$r$的圆的像，且满足$|x| \, |\tilde x| = r^2$。三角形$0xy$与三角形$0y\tilde x$相似，相似比为$\frac{|x|}{r}$，对圆上任意一点$y$均成立。
:::

所以对于$|y| = r$，值$\Phi(y - x)$等于$\Phi\big( \frac{|x|}{r} (y - \tilde x) \big)$，作为$y$的函数，在球外除了$\tilde x$之外是调和的。因子$\frac{|x|}{r}$不会影响这一点，由@prop:plp-rotation可知。对于$x = 0$，球面上的值是常数$\Phi(r e_1)$。因此，该球具有格林函数。
$$ G(x, y) = \Phi(y - x) - \Phi\Big( \frac{|x|}{r} (y - \tilde x) \Big) \quad (x \ne 0) , \qquad G(0, y) = \Phi(y) - \Phi(r e_1) . $$ {#eq:pgn-ball-green}
对于$n = 3$，第二项是电荷$-\frac{r}{|x|}$在$\tilde x$处的势。像电荷的绝对值大于$1$。上述计算，现在对所有$y$成立，给出
$$ \frac{|x|^2}{r^2} |y - \tilde x|^2 = \frac{|x|^2 |y|^2}{r^2} - 2 x \cdot y + r^2 . $$ {#eq:pgn-symmetric-form}
它在$x$和$y$上对称，正如@prop:pgn-symmetry所要求的，也涵盖了$x = 0$。

## 泊松核

接下来我们在球面上计算$-\partial_\nu G$。设$|y| = r$和$x \ne 0$。由@eq:pgn-gradient及链式法则，结合$\lambda = \frac{|x|}{r}$，
$$ \nabla_y G(x, y) = -\frac{y - x}{n\omega_n |y - x|^n} + \frac{\lambda^2 (y - \tilde x)}{n\omega_n \lambda^n |y - \tilde x|^n} = -\frac{(y - x) - (\lambda^2 y - x)}{n\omega_n |y - x|^n} , $$
因为 $\lambda |y - \tilde x| = |y - x|$ 和 $\lambda^2 \tilde x = x$。分子是 $(1 - \lambda^2) y$。法线是 $\nu = \frac{y}{r}$，且 $y \cdot \frac{y}{r} = r$。所以 $-\partial_\nu G = \frac{(1 - \lambda^2) r}{n\omega_n |x - y|^n}$，这是下一个定义中的函数。对于 $x = 0$，同样的公式由 $G(0, y)$ 得出。

::: definition def:pgn-poisson-ball (球体的泊松核)
**球体的泊松核** $B(0, r)$是
$$ K(x, y) = \frac{r^2 - |x|^2}{n\omega_n r \, |x - y|^n} , \qquad |x| < r , \ |y| = r . $$ {#eq:pgn-kernel}
:::

::: lean def:pgn-poisson-ball
:::

对于$n = 2$和$r = 1$，这是$\frac{1}{2\pi} \, \frac{1 - |x|^2}{|x - y|^2}$，即单位圆盘的泊松核。对于$x = 0$，核为$\frac{1}{n\omega_n r^{n-1}}$，此时积分是球面上的平均值。当$x$接近球面时，核的质量会聚集在点$\frac{r}{|x|} x$（@fig:pgn-kernel）附近。

::: figure fig:pgn-kernel {fig=n9-pgn-kernel width=0.8}
单位球中$\mathbb{R}^3$的泊松核，乘以面积$4\pi$，再乘以$x$与$y$之间的夹角，适用于$|x| = 0.2$、$0.5$和$0.8$。对球面的平均值为$1$，对应每个$x$。纵轴为对数刻度。
:::

## 连续数据的可存在性

::: theorem thm:pgn-poisson-ball (泊松公式在球体中的形式) {lean="none: Mathlib has no Poisson formula for a ball in R^n and no surface integrals on a sphere with the normal derivative"}
设$g$在球面$\partial B(0, r)$上于$\mathbb{R}^n$$n \ge 2$处连续。设
$$ u(x) = \int_{\partial B(0, r)} K(x, y) \, g(y) \, dS(y) \ \ (|x| < r) , \qquad u(x) = g(x) \ \ (|x| = r) . $$ {#eq:pgn-poisson-ball}
则$u$在$B(0, r)$上是调和的，并在$\bar B(0, r)$上是连续的。
:::

::: proof
*第一步：$K$在$x$中是调和的。* 固定$y$，满足$|y| = r$，并令$z = x - y$。由$x = y + z$得到$r^2 - |x|^2 = -2 y \cdot z - |z|^2$，并且
$$ n \omega_n r \, K(x, y) = -2 \sum_{i=1}^n y_i \, \frac{z_i}{|z|^n} - |z|^{2 - n} . $$ {#eq:pgn-kernel-split}
函数$|z|^{2-n}$在$z \ne 0$上是调和的，若$n = 2$成立，则它是常数。由@eq:pgn-gradient可知，$\frac{z_i}{|z|^n}$是$\partial_i \Phi(z)$的常数倍，且调和函数的导数仍是调和的。因此，$K$在$x$上的$B(0, r)$内是调和的。此外，$K > 0$。

*第二步：总质量为$1$。* 设$m(x) = \int_{\partial B(0, r)} K(x, y) \, dS(y)$。对于满足$|x| \le \rho < r$和$|y| = r$的点，有$|x - y| \ge r - \rho$。因此$K$及其在$x$中的各阶导数在该处有界，测度$dS$也是有限的。由@thm:mct-parameter-derivative，可以在积分号下求导两次，且各阶导数连续。由第一步，$m$是调和的。若$R$是正交矩阵，则$K(Rx, Ry) = K(x, y)$，且$dS$在$R$下不变（@thm:cvar-polar）。因此$m(Rx) = m(x)$，且$m$在围绕$0$的每个球面上都是常数。由平均值性质，这个常数是$m(0)$。由于$K(0, y) = \frac{1}{n\omega_n r^{n-1}}$，得到$m(0) = 1$。

*第三步：$u$是调和的。* 设$M = \max |g|$。$K(x, y) g(y)$的各阶导数在$x$中的界，是第二步中的界乘以$M$。因此可以再次在积分号下求导，得到$\Delta u(x) = \int \Delta_x K(x, y) g(y) \, dS(y) = 0$。

*第四步：边界值。* 设$|x_0| = r$和$\varepsilon > 0$。选择$\delta > 0$，满足$|g(y) - g(x_0)| \le \varepsilon$；该条件对$|y| = r$和$|y - x_0| < \delta$成立。设$|x| < r$和$|x - x_0| < \frac{\delta}{2}$。由第二步，
$$ |u(x) - g(x_0)| = \Big| \int K(x, y) \big( g(y) - g(x_0) \big) \, dS(y) \Big| \le \varepsilon + 2M \int_{|y - x_0| \ge \delta} K(x, y) \, dS(y) . $$ {#eq:pgn-near-boundary}
在最后一个积分中，$|x - y| \ge \frac{\delta}{2}$。因此它至多为$\frac{r^2 - |x|^2}{n\omega_n r} \big( \frac{2}{\delta} \big)^n \cdot n\omega_n r^{n-1}$。由于$x \to x_0$，$|x| \to r$，且它趋近于$0$。所以$|u(x) - g(x_0)| \le 2\varepsilon$在$x$接近$x_0$时成立。在球面上，$u = g$是连续的。因此$u$在$\bar B(0, r)$上是连续的。
:::

证明不使用亚调和函数。这一点很重要，因为@prop:plp-lift的调和提升需要求解球内的狄利克雷问题。所以，对于每个球$\bar B \subset U$，提升都存在。

::: theorem thm:pgn-dirichlet-ball (球内的狄利克雷问题) {lean="none: Mathlib has no Poisson integral for a ball in R^n and no boundary limits of it"}
设$B = B(a, r)$是$\mathbb{R}^n$中的一个球，且$n \ge 2$，设$g$在$\partial B$上连续。

1. 存在唯一一个函数 $u$，在 $\bar B$上连续，在 $B$上调和，并且在 $\partial B$上等于 $g$。它是
$$ u(x) = \frac{r^2 - |x - a|^2}{n\omega_n r} \int_{\partial B} \frac{g(y)}{|x - y|^n} \, dS(y) , \qquad x \in B . $$ {#eq:pgn-poisson-general}
2. 如果$u_1$和$u_2$属于数据$g_1$和$g_2$，那么$\max_{\bar B} |u_1 - u_2| = \max_{\partial B} |g_1 - g_2|$。
:::

::: proof
对于$a = 0$，@thm:pgn-poisson-ball给出的函数是一个解。对于一般的$a$，作平移：$u(x + a)$在$B(0, r)$上是调和的，当且仅当$u$在$B$上是调和的。由@cor:plp-uniqueness可知，解至多有一个，且第2部分成立。
:::

这是本卷里程碑的第一部分。球内的狄利克雷问题是适定的：解存在，唯一，且连续依赖于数据（@def:pcl-well-posed）。此外，每个在$\bar B$上连续且在$B$上调和的函数，都是其边界值的泊松积分。因此，@eq:pgn-poisson-general能从球面上的值给出内部的所有值，正如柯西公式对全纯函数所做的那样。

::: remark rem:pgn-bounded-data (有跳跃的数据)
第1至第3步只需假设$g$有界且可测。第4步需要假设$g$在一点$x_0$处连续。因此，对于一个有界贝尔函数$g$，泊松积分是调和的，介于$\inf g$与$\sup g$之间，并且在$g$连续的每一点处趋于$g(x_0)$。
:::

::: example ex:pgn-hemisphere (上半部分较热的球)
设$n = 3$，$r = 1$，设$g = 1$在球体的上半部分，$0$在下半部分。在点$x = (0, 0, h)$处，有$0 < |h| < 1$，对于位于高度为$t$的球面上一点$y$，有$|x - y|^2 = 1 + h^2 - 2ht$。球体在$t$与$t + dt$之间的带状区域的面积为$2\pi \, dt$。所以
$$ u(0, 0, h) = \frac{1 - h^2}{2} \int_0^1 \frac{dt}{(1 + h^2 - 2ht)^{3/2}} = \frac12 \Big( 1 + \frac1h \Big( 1 - \frac{1 - h^2}{\sqrt{1 + h^2}} \Big) \Big) . $$ {#eq:pgn-hemisphere}
对于$h = \frac12$的值是$\frac12 \big( 1 + 2 \big( 1 - \frac{0.75}{1.118034} \big) \big) = 0.8291796$。在$h = -\frac12$时温度为$1 - 0.8291796 = 0.1708204$。对于小的$h$，约为$\frac12 + \frac34 h$。随着$h \to 1$它趋近于$1$，正如@rem:pgn-bounded-data所说。在赤道处$g$跳跃，而且在那里$u$没有极限。
:::

::: check chk:pgn-ball
1. 求$x = (0, 0, \frac12)$在单位球内的$\tilde x$。检验北极点$y = (0, 0, 1)$以及对$y = (1, 0, 0)$，@eq:pgn-ratio是否成立。
2. 在证明中，因子$r^2 - |x|^2$在哪里发挥作用？
3. $\int_{\partial B(0, 1)} K(x, y) \, y_1 \, dS(y)$对于$|x| < 1$是什么？
:::
