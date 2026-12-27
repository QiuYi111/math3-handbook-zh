---
title: 答案与解法
---

## 自我检测

::: answer chk:pne-opening
1. 例如 $\partial_\nu w = -a w$与$a \ge 0$，或在$\partial U$的一部分上使用$w = 0$，在其余部分上使用$\partial_\nu w = 0$。
2. 它是$-\int_U |\nabla w|^2 \, dx - \int_U w^2 \, dx$，所以能量比热的情形下降得更快。
3. 这里$|\nabla w|^2 = x^2 + y^2 = r^2$，左边是$2\pi \int_0^1 r^3 \, dr = \frac\pi2$。取$r = 1$时，有$w = \frac12 \sin 2\theta$和$\partial_\nu w = 2w$。右边是$\int_0^{2\pi} \frac12 \sin^2 2\theta \, d\theta = \frac\pi2$。
:::

::: answer chk:pne-laplace
1. 两个，每个圆盘一个。
2. 调和函数$u = x$，其中$D(u) = 1$。取$v = x^2$时，有$D(v) = \frac43$和$D(v - u) = \int_0^1 (2x - 1)^2 \, dx = \frac13$。确实$\frac43 = 1 + \frac13$。
3. 由@eq:pne-pythagoras，$\int_U |\nabla v - \nabla u|^2 \, dx = D(v) - D(u) \le \varepsilon$。梯度在均方意义下接近。
:::

::: answer chk:pne-counterexample
1. 这个积分是$\pi \sum_k 2^k 2^{-2sk}$，在$s > \frac12$时是有限的。
2. $u = \frac12 x(1 - x)$。由定理的第1部分，$D(u) = \int_0^1 u \, dx = \frac{1}{12}$，所以$J(u) = \frac{1}{24} - \frac{1}{12} = -\frac{1}{24}$。
3. 在第1部分中，用到的是里兹-弗雷歇定理。在不完备的空间里，有界泛函不一定具有形式$D(u, \cdot)$。
:::

::: answer chk:pne-waves
1. $\frac12 \int_0^\pi (g'^2 + h^2) \, dx = \frac12 \big( 4 \cdot \frac\pi2 + \frac\pi2 \big) = \frac{5\pi}{4}$.
2. $E + \frac12 \kappa \int_{\partial U} u^2 \, dS$，因为$E' = -\kappa \int_{\partial U} u \, u_t \, dS$。增加的部分是弹簧的能量。
3. 不，除非$u = 0$始终成立。静止于$u = 0$时，能量为$0$，且保持不变。
:::

::: answer chk:pne-cone
1. 速度是$2$，所以两者在以$0$为圆心、$6$为半径的闭圆盘上必须相同。
2. 设$u = F(x + t) + G(x - t)$。被积函数在右端为$(u_t - u_x)^2 = 4G'(x - t)^2$，在左端为$(u_t + u_x)^2 = 4F'(x + t)^2$。在右端$x - t = x_0 + t_0 - 2t$，它遍历$(x_0 - t_0, x_0 + t_0)$。所以$G$在那里是常数，同样地$F$也是常数。这些都是出现在锥中的情形。
3. 它是$5$。常数$5$在这个球上具有相同的边界数据。
:::

::: answer chk:pne-heat
1. $\lambda_1 = \frac{3\pi^2}{a^2}$，所以速率是$\frac{6\pi^2}{a^2}$。对于$2a$来说，它是这一数值的四分之一。
2. $\frac{d}{dt} \lVert u \rVert^2 = -2D(u) + 6 \lVert u \rVert^2 \le -2(\lambda_1 - 3) \lVert u \rVert^2$。所以对$\lambda_1 > 3$成立。
3. 在最后一步：$D(s) \ge D(t)$对于$\varepsilon \le s \le t$。
:::

::: answer chk:pne-backward
1. $y = \frac12 e^{-2\pi^2 t}$、$y' = -\pi^2 e^{-2\pi^2 t}$和$y'' = 2\pi^4 e^{-2\pi^2 t}$。所以$(y')^2 = \pi^4 e^{-4\pi^2 t} = y \, y''$，等号成立。
2. 是的。这时$\partial_\nu w = 0$在$\partial U$上成立，所有边界积分又都是$0$。
3. 这个上界是$\delta^{t}$。对于$t = \frac12$，它是$10^{-3}$，对于$t = \frac{1}{10}$，它是$10^{-0.6} = 0.25$。
:::

::: answer chk:pne-damping
1. $\lambda_1 = 2\pi^2$，所以 $a = 2\sqrt2 \, \pi = 8.89$，这也是最佳速率（未达到，因为根是重根）。
2. 该函数是$e^{-zt} \sin \pi x$的实部，其中$z = \beta + i\omega$，$z^2 - 3z + \pi^2 = 0$。所以$\beta = \frac32$和$\omega = \sqrt{\pi^2 - \frac94} = 2.760$。由于$3 < 2\pi$，速率是$3$。
3. 在$t = 0$时，总能量$\frac12 \int h^2$全是动能。在$t = R$时，各占一半，为$\frac14 \int h^2$。
:::

::: answer chk:pne-schemes
1. 积是 $\lVert U^{k+1} - U^k \rVert^2 = -\frac\mu2 \langle D(U^{k+1} + U^k), D(U^{k+1} - U^k) \rangle = \frac\mu2 \big( \lVert DU^k \rVert^2 - \lVert DU^{k+1} \rVert^2 \big)$，它至少为 $0$。
2. $s = \sin^2 \frac{19\pi}{40} = 0.99384$，所以因式是 $\frac{1 - 19.877}{1 + 19.877} = -0.904$。
3. 取$V = U_1^k$和$W = U_1^{k+1}$，能量为$\frac{\delta}{2\tau^2} \big( (W - V)^2 + 2\lambda^2 VW \big) = \frac{\delta}{2\tau^2} \big( V^2 + W^2 - 2(1 - \lambda^2) VW \big)$。它恰在$|1 - \lambda^2| < 1$时为正，即当$\lambda < \sqrt2$时。在细网格上，该上界接近$1$。
:::

::: answer chk:pne-n11-link
1. 是的。对$0 < x < 1$，有$u(x)^2 = \big( \int_0^x u' \, ds \big)^2 \le \int_0^1 u'^2 \, ds$。
2. $B(v, v) \ge a_0 D(v)$需要$a_0 > 0$。对于$A = 0$和$f \ne 0$，没有解。
:::

## 练习题

::: solution exr:pne-sine-energy
动能是 $\frac12 \int_0^\pi \sin^2 x \sin^2 t \, dx = \frac\pi4 \sin^2 t$，势能是 $\frac12 \int_0^\pi \cos^2 x \cos^2 t \, dx = \frac\pi4 \cos^2 t$。总能量是 $\frac\pi4$。当绳子拉直时，$\cos t = 0$的全部能量都是动能。
:::

::: solution exr:pne-insulated
$m' = \int_0^1 u_{xx} \, dx = u_x(1, t) - u_x(0, t) = 0$。函数$w = u - m$解同一个问题，且由@eq:pne-heat-energy，有$\frac{d}{dt} \frac12 \int_0^1 w^2 \, dx = -\int_0^1 w_x^2 \, dx \le 0$。两个起点相同的解之差，解的是起点$0$的问题，所以$m = 0$和$\int_0^1 w^2 \, dx \le 0$。因此它为$0$。
:::

::: solution exr:pne-saddle
$|\nabla u|^2 = 4(x^2 + y^2)$，所以 $D(u) = 2\pi \int_0^1 4r^3 \, dr = 2\pi$。在圆 $x^2 = 1 - y^2$上，所以 $v = 1 - 2y^2$具有相同的边界值。我们有 $D(v) = 16 \int y^2 = 16 \cdot \frac\pi4 = 4\pi$。最后 $v - u = 1 - x^2 - y^2$有 $D(v - u) = 2\pi$，且 $4\pi = 2\pi + 2\pi$。
:::

::: solution exr:pne-neumann-condition
由散度定理 $-\int_U f \, dx = \int_U \Delta u \, dx = \int_{\partial U} \partial_\nu u \, dS = \int_{\partial U} b \, dS$。在平衡状态下，$U$中产生的热量与通过$\partial U$流入的热量之和等于 $0$。
:::

::: solution exr:pne-robin
差$w$满足：在$\partial U$上$\Delta w = 0$且$\partial_\nu w = -aw$。由@eq:pne-laplace-energy得$\int_U |\nabla w|^2 \, dx = -\int_{\partial U} a w^2 \, dS \le 0$。所以两个积分都等于$0$，且$w$是常数$c$，因为$U$连通。于是$c^2 \int_{\partial U} a \, dS = 0$。该积分是正的，因为$a \ge 0$连续且不恒为$0$。所以$c = 0$。若$U$有一个分支，其边界上$a = 0$，则可在该分支上加一个常数。
:::

::: solution exr:pne-klein-gordon
设$E = \frac12 \int_U (u_t^2 + |\nabla u|^2 + u^2) \, dx$。若在$\partial U$上$u_t = 0$，则由@eq:pne-by-ut得$E' = \int_U u_t (u_{tt} - \Delta u + u) \, dx = 0$。两个初值相同的解之差在$t = 0$处有$E = 0$，所以对所有$t$都有$E = 0$。$u^2$这一项直接说明它为$0$。
:::

::: solution exr:pne-heat-decay
设 $y(t) = \lVert u(\cdot, t) \rVert^2$ 和 $D(t) = D(u(\cdot, t))$。对于 $t > 0$，@eq:pne-heat-energy 得到 $y' = -2D$。函数 $u(\cdot, t)$ 在 $\bar U$ 上属于类 $C^2$，在 $\partial U$ 上属于类 $0$，因此由 @prop:psv-classical 知其属于 $V(U)$。设 $c_k$ 为其关于特征函数 $\varphi_k$ 的系数。则 $D = \sum \lambda_k c_k^2 \ge \lambda_1 y$ 由 @thm:psv-eigenfunctions 得出。所以 $(e^{2\lambda_1 t} y)' \le 0$ 在 $(0, T]$ 上成立。由于 $u$ 在紧集 $\bar U \times [0, T]$ 上连续，故 $y$ 在 $0$ 处连续，且具有 $y(0) = \lVert g \rVert^2$。这给出了第一个界。

对于$t > 0$，我们在$\partial U$上有$u_t = 0$。由@eq:pne-by-ut得$D' = -2 \int_U u_t \, \Delta u \, dx = -2 \int_U u_t^2 \, dx \le 0$。对于$0 < \varepsilon < t$，这得到@eq:pne-heat-balance，因此$2(t - \varepsilon) D(t) \le y(\varepsilon) \le \lVert g \rVert^2$。设$\varepsilon \to 0$。
:::

::: solution exr:pne-density
令$E = \frac12 \int_0^L (\rho u_t^2 + u_x^2) \, dx$。则$E' = \int_0^L (u_t u_{xx} + u_x u_{xt}) \, dx = [u_t u_x]_0^L = 0$。具有相同数据的两个解之差$w$满足$E = 0$。所以$w_t = 0$，从而$w = 0$。密度至少为$\rho_0 = \min \rho > 0$，故$\int_0^L u_t^2 \, dx \le \frac{2E(0)}{\rho_0}$。由于$u(0, t) = 0$，有$|u(x, t)| \le \int_0^L |u_x| \, dx \le \sqrt{2L \, E(0)}$。
:::

::: solution exr:pne-source
设 $\varphi = v - u$，故 $\varphi = 0$ 在 $\partial U$ 上成立。如同证明 @thm:pne-dirichlet 一样，$\int_U \nabla u \cdot \nabla\varphi \, dx = -\int_U \varphi \, \Delta u \, dx = \int_U f \varphi \, dx$。因此 $J(u + \varphi) = J(u) + \int_U \nabla u \cdot \nabla\varphi \, dx - \int_U f\varphi \, dx + \frac12 D(\varphi) = J(u) + \frac12 D(\varphi)$。
:::

::: solution exr:pne-equipartition
设 $H(x) = \int_{-R}^x h \, ds$、$F = \frac12 (g + H)$ 和 $G = \frac12 (g - H)$。达朗贝尔公式为 $u = F(x + t) + G(x - t)$。由 @cor:pne-support 知 $u$ 在 $|x| > R + t$ 上为 $0$，因此积分是有限的。我们有
$$ u_x^2 - u_t^2 = (F' + G')^2 - (F' - G')^2 = 4 F'(x + t) \, G'(x - t) . $$
由于$F'$和$G'$在$0$之外的$(-R, R)$区域内，乘积为$0$，除非$|x + t| < R$和$|x - t| < R$。然后$2t = (x + t) - (x - t) < 2R$。因此对于$t \ge R$，乘积在所有$x$上均为$0$，两个积分相等。它们的和为$2E$，是一个常数。

对于$h = 0$，两半之差为$\frac12 \int g'(x + t) \, g'(x - t) \, dx$。设$0 < s < R$，且设$g$由两个相等的窄峰组成，中心位于$\pm s$。在$t = s$处，差值为$\frac12 \int \psi'^2 \, dx > 0$，其中$\psi$为一个峰，若峰的宽度小于$s$。由于$s$可接近$R$，因此不存在更小的时间适用于所有数据。
:::

::: solution exr:pne-cubic
*第一部分.* 设 $q = \frac12 u_t^2 + \frac12 |\nabla u|^2 + \frac14 u^4$。则 $q_t = u_t (\Delta u - u^3) + \nabla u \cdot \nabla u_t + u^3 u_t = \operatorname{div}(u_t \nabla u)$。如同证明 @thm:pne-cone一样，导数是 $-\int_{\partial B} (q - u_t \, \partial_\nu u) \, dS$，带有 $B = B_{t_0 - t}$，且至多为 $0$，由 @eq:pne-flux 和 $u^4 \ge 0$ 得出。

*第二部分.* 设 $w = u - \tilde u$。则 $w_{tt} = \Delta w - pw$，其中 $p = u^2 + u\tilde u + \tilde u^2$，且 $0 \le p \le M$在锥内。设 $e(t) = \frac12 \int_{B_{t_0 - t}} (w_t^2 + |\nabla w|^2 + w^2) \, dx$。如同之前，边界上的项至多为 $0$，因此当 $0 < t < t_0$时，
$$ e'(t) \le \int_{B_{t_0 - t}} (1 - p) \, w \, w_t \, dx \le (1 + M) \int_{B_{t_0 - t}} |w \, w_t| \, dx \le (1 + M) \, e(t) . $$
所以$e^{-(1 + M)t} e(t)$不会增加。它在$t = 0$处为$0$，因此$e = 0$，并在锥体内$w = 0$。
:::

::: solution exr:pne-damped
设 $z = u_t + \beta u$。方程给出 $z_t = \Delta u - (a - \beta) u_t = \Delta u - (a - \beta) z + \gamma u$。另外 $z = 0$ 在 $\partial U$ 上成立，且 $u_t = z - \beta u$。因此
$$ \frac{d}{dt} \, \tfrac12 \lVert z \rVert^2 = -\int_U \nabla z \cdot \nabla u \, dx - (a - \beta) \lVert z \rVert^2 + \gamma \langle z, u \rangle , $$
$$ \frac{d}{dt} \, \tfrac12 \big( D(u) - \gamma \lVert u \rVert^2 \big) = \int_U \nabla u \cdot \nabla z \, dx - \beta D(u) - \gamma \langle u, z \rangle + \beta\gamma \lVert u \rVert^2 . $$
和是 $F' = -(a - \beta) \lVert z \rVert^2 - \beta D(u) + \beta\gamma \lVert u \rVert^2 = -2\beta F - (a - 2\beta) \lVert z \rVert^2 \le -2\beta F$。所以 $F(t) \le e^{-2\beta t} F(0)$。

现在进行比较。对于每一个$t$，我们有$u \in V(U)$由@prop:psv-classical得出，因此得到$\lambda_1 \lVert u \rVert^2 \le D(u)$，如同解@exr:pne-heat-decay所示。设$\theta = 1 - \frac{\gamma}{\lambda_1} \in (0, 1)$。则$F \ge \frac12 \lVert z \rVert^2 + \frac\theta2 D(u)$。由$\beta \le a - \beta$得$\beta^2 \le \gamma < \lambda_1$。所以$\lVert u_t \rVert^2 \le 2 \lVert z \rVert^2 + 2\beta^2 \lVert u \rVert^2 \le 2 \lVert z \rVert^2 + 2D(u)$，并
$$ E \le \lVert z \rVert^2 + \tfrac32 D(u) \le \tfrac3\theta F . $$
另一边 $\frac12 \lVert z \rVert^2 \le \lVert u_t \rVert^2 + \beta^2 \lVert u \rVert^2$ 和 $\beta^2 - \frac\gamma2 \le \frac{\beta^2}{2} \le \frac{\lambda_1}{2}$。所以 $F \le \lVert u_t \rVert^2 + \frac12 D(u) + \frac12 D(u) = 2E$。合起来 $E(t) \le \frac3\theta F(t) \le \frac3\theta e^{-2\beta t} F(0) \le \frac6\theta e^{-2\beta t} E(0)$。
:::

::: solution exr:pne-caccioppoli
*第一部分.* 场 $\eta^2 u \nabla u$在 $B(x_0, 2R)$ 的边界附近为 $0$，其散度为 $\eta^2 |\nabla u|^2 + 2\eta u \nabla u \cdot \nabla\eta$。散度的积分是 $0$，所以
$$ \int \eta^2 |\nabla u|^2 \, dx = -2 \int \eta u \nabla u \cdot \nabla\eta \, dx \le \frac12 \int \eta^2 |\nabla u|^2 \, dx + 2 \int u^2 |\nabla\eta|^2 \, dx . $$
因此 $\int \eta^2 |\nabla u|^2 \, dx \le 4 \int u^2 |\nabla\eta|^2 \, dx \le \frac{16}{R^2} \int_{B(x_0, 2R)} u^2 \, dx$。

*第二部分.* 设 $|u| \le M$。$u$的所有导数都是调和的。设 $v$是$u$的阶数为$k$的导数。将第一部分应用于阶数为$k - 1, \dots, 0$、半径为$R, 2R, \dots, 2^{k-1}R$的导数。这得到
$$ \int_{B(0, R)} v^2 \, dx \le \frac{16^k}{R^{2k}} \int_{B(0, 2^k R)} u^2 \, dx \le 16^k \, M^2 \omega_n 2^{kn} R^{n - 2k} . $$
对于$2k > n$，当$R \to \infty$趋近于某值时，右边趋近于$0$，因此$v = 0$成立。所有阶数为$k$的导数都是$0$，且$u$是多项式。有界多项式在每条线上为常数，因此$u$为常数。
:::

::: solution exr:pne-maxwell
设 $q = \frac12 (|E|^2 + |B|^2)$。则 $q_t = E \cdot \operatorname{curl} B - B \cdot \operatorname{curl} E = -\operatorname{div}(E \times B)$。如同证明 @thm:pne-cone一样，函数 $q$ 在区域 $B_{t_0 - t}$ 上的积分 $e(t)$ 的导数为 $-\int_{\partial B_{t_0 - t}} \big( q + (E \times B) \cdot \nu \big) \, dS$。由于 $|E \times B| \le |E| |B| \le q$，可得 $e' \le 0$。由 $e(0) = 0$ 和 $e \ge 0$ 得到 $e = 0$。因此，在锥体内有 $E = B = 0$。方程 $\operatorname{div} E = \operatorname{div} B = 0$ 并不需要。
:::

::: solution exr:pne-weierstrass
*第一部分.* 设 $A = \arctan \frac1\varepsilon$。则 $v_\varepsilon(-1) = 0$、$v_\varepsilon(1) = 1$ 和 $v_\varepsilon' = \frac{1}{2A} \cdot \frac{\varepsilon}{x^2 + \varepsilon^2}$。具有 $x^2 \le x^2 + \varepsilon^2$
$$ J(v_\varepsilon) \le \frac{1}{4A^2} \int_{-1}^1 \frac{\varepsilon^2}{x^2 + \varepsilon^2} \, dx = \frac{2 \varepsilon A}{4A^2} = \frac{\varepsilon}{2A} \le \frac{2\varepsilon}{\pi} , $$
因为$A \ge \frac\pi4$。若$J(v) = 0$，则$v' = 0$对$x \ne 0$成立，并在处处连续。于是$v$为常数，与$v(-1) \ne v(1)$矛盾。

*第二部分.* 差异是 $\int_0^l \int_0^{l'} W_y \, dy \, dx$。由 $\big( |W_y| - \frac12 \big)^2 \ge 0$ 得到 $|W_y| \le W_y^2 + \frac14$。在矩形区域上积分，并使用 $\iint W_y^2 \le D$。

*第三部分.* 均值$\frac12 (v_j + v_k)$位于$\mathcal{A}$内，因此其狄利克雷积分至少为$d$。由形式$\int \nabla v \cdot \nabla w \, dx$的平行四边形法则
$$ D(v_j - v_k) = 2D(v_j) + 2D(v_k) - 4D\big( \tfrac12 (v_j + v_k) \big) \le 2D(v_j) + 2D(v_k) - 4d \to 0 . $$
所以梯度在平均意义下构成一个柯西序列。类 $\mathcal{A}$不完备，必须在别处寻找极限。希尔伯特用矩形上的积分找到了它。差值的极限 $v_j - v_1$根据空间 $V(U)$的定义属于该空间。
:::

::: solution exr:pne-friedrichs-lewy
第一部分：我们有$2u_t (u_{tt} - u_{xx}) = (u_t^2 + u_x^2)_t - (2u_t u_x)_x$。区域$G$位于曲线$\varphi$与曲线$t_1 - |x - x_1|$之间，且由$|\varphi'| < 1$可知，过点$P$的每条直线与该图形仅有一个交点。根据格林公式（@thm:green-general），取外法向量$(\nu_x, \nu_t)$，
$$ 0 = \int_{\partial G} \big( (u_t^2 + u_x^2) \, \nu_t - 2u_t u_x \, \nu_x \big) \, dS . $$
在图形$u = 0$上，函数$u$沿图形的导数是$u_x + \varphi' u_t = 0$。由$u_t = 0$可得$u_x = 0$，该积分部分为$0$。在左边界上，法向量是$\frac{1}{\sqrt2} (-1, 1)$，被积函数是$\frac{1}{\sqrt2} (u_t + u_x)^2$。在右边界上，它是$\frac{1}{\sqrt2} (u_t - u_x)^2$。因此，在左边界上$u_t + u_x = 0$。这是函数$u$在方向$(1, 1)$上的导数。所以$u$在该边界上为常数，且$u(P) = 0$。

*第二部分.* 设 $I_t = (x_0 - t_0 + t, x_0 + t_0 - t)$ 和 $e(t) = \frac12 \int_{I_t} (u_t^2 + u_x^2 + u^2) \, dx$。如同在 @exr:pne-cubic 中，两端的项至多为 $0$。设 $M$ 限制 $|\alpha|$、$|\beta|$ 和 $|\gamma|$。则
$$ e'(t) \le \int_{I_t} u_t \, (\alpha u_t + \beta u_x + \gamma u + u) \, dx \le (3M + 1) \int_{I_t} (u_t^2 + u_x^2 + u^2) \, dx = (6M + 2) \, e(t) . $$
由于$e(0) = 0$，可知$e = 0$，且$u = 0$在三角形中。
:::

::: solution exr:pne-leapfrog-energy
用`Energies`在`examples/N9/energy`中计算。对于$\lambda = 0.9$，能量是$2.637867$，而对于$\lambda = 1$，能量是$2.631111$。在$10^5$步内，两者的变化都小于$10^{-12}$。对于$\lambda = 1.05$，能量是$2.627467$，并在$20$步内保持为$10^{-7}$。经过$40$步后，程序给出的能量约为$-330$。这个值是舍入误差，因此换一种运算顺序会得到不同的值。很快数值就大到机器无法表示。精确行的能量是恒定的。但这里是两个大数之差，因为这些行在增长，而这些大数的舍入误差比能量本身还大。只有当能量为正时，恒定的能量才能控制各行。
:::

::: solution exr:pne-lean-energy
该函数在$[0, \infty)$上是反单调的，因为其导数在内部至多为$0$。所以$E(t) \le E(0) = 0$。

```lean
import Mathlib.Analysis.Calculus.Deriv.MeanValue

open Set

theorem energy_zero {E : ℝ → ℝ} (hd : Differentiable ℝ E)
    (h0 : E 0 = 0) (hpos : ∀ t, 0 ≤ E t) (h' : ∀ t, 0 < t → deriv E t ≤ 0) :
    ∀ t, 0 ≤ t → E t = 0 := by
  have hanti : AntitoneOn E (Ici 0) :=
    antitoneOn_of_deriv_nonpos (convex_Ici 0) hd.continuous.continuousOn
      hd.differentiableOn fun t ht => h' t (by simpa using ht)
  intro t ht
  have h1 : E t ≤ E 0 := hanti self_mem_Ici ht ht
  exact le_antisymm (h0 ▸ h1) (hpos t)
```
:::
