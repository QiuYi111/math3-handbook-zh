---
title: 平面
---

Stein-Tomas 定理在曲面上的指数是$2$。对于$q < 2$，第 11.3 节的两个条件允许更大的$p$。在平面上，这两个条件也是充分的。

::: theorem thm:hrs-plane (平面曲线上的限制) {lean="none: Mathlib has no restriction estimates"}
设$S$是$\mathbb{R}^2$中的一条光滑曲线。设$\psi \ge 0$是$S$上的连续函数，具有紧支撑，并且$S$在$\operatorname{supp} \psi$的每一点处曲率非零，再设$\mu = \psi\sigma$。设$1 \le p < \frac43$和$1 \le q \le \frac{p'}{3}$。那么存在常数$C$，使得
$$ \lVert \hat f \rVert_{L^q(\mu)} \le C \, \lVert f \rVert_p \qquad (f \in \mathcal{S}(\mathbb{R}^2)) . $$ {#eq:hrs-plane}
:::

对于圆和$p = \frac43$，由@eq:hrs-dual-bounds且因为$E1 \notin L^4$，对每个$q$界都不成立。对于$p = \frac65$，我们有$\frac{p'}{3} = 2$，这就是 Stein-Tomas 定理在$n = 2$中的情形。

证明用到：对偶侧的指数大于$4$。$Eg$在$L^{p'}$中的范数是$(Eg)^2$的范数的平方根；两个$S$上的积分的乘积，是一个关于点对的积分。曲线上的点对有两个参数，和平面的参数个数一样多。所以$(Eg)^2$是平面上某个函数的变换，而不再是曲线上的测度的变换（@fig:hrs-plane）。

::: figure fig:hrs-plane {fig=n13-hrs-plane width=0.95}
左图：一个满足$0 < |m| < 2$的点$m$表为单位圆上两个点的和时，除顺序外只有一种方式。右图：圆周上$40$个等距点两两之和$\omega + \omega'$。它们填满半径为$2$的圆盘，并且在中心附近和边缘附近最密。
:::

::: proof thm:hrs-plane
*约化。* 当$p = 1$时，界是平凡的，所以设$p > 1$。测度$\mu$是有限的，所以由 Hölder 不等式，只需证明$q = \frac{p'}{3}$。我们使用有限多个形如@eq:hos-partition的函数$\eta_j$，它们的支撑集都很小。通过旋转，我们可以假设$S$是紧区间$I$上的图形$\{(s, h(s)) : s \in I\}$，并且在$I$上有$|h''| \ge c_0 > 0$。通过反射，可以取$h'' \ge c_0$。$\mu$关于$ds$的密度有界。因此，由@eq:hrs-dual-bounds，只需证明
$$ \lVert Eg \rVert_{p'} \le C \, \lVert g \rVert_{L^{q'}(I)} , \qquad Eg(x) = \int_I e^{2\pi i (x_1 s + x_2 h(s))} \, g(s) \, ds , $$ {#eq:hrs-plane-dual}
其中$g$是$I$上的有界 Borel 函数。注意，$4 < p' < \infty$。

*正方形。* 设$D = \{(s, t) \in I \times I : s < t\}$和$\Phi(s, t) = (s + t, \, h(s) + h(t))$。两个积分的乘积是
$$ (Eg(x))^2 = 2 \iint_D e^{2\pi i x \cdot \Phi(s, t)} \, g(s) \, g(t) \, ds \, dt . $$
映射$\Phi$在$D$上的雅可比行列式为$J(s, t) = h'(t) - h'(s) \ge c_0 (t - s) > 0$。它在$D$上是一一的：若$s + t = s' + t'$且$s < s' < t' < t$，则$h(s) + h(t) > h(s') + h(t')$，因为$h$严格凸。$D$的边界测度为$0$。因此，可以在$D$的内部作代换$\xi = \Phi(s, t)$（@thm:cvar-change-of-variables）。我们得到
$$ (Eg(x))^2 = 2 \int_{\mathbb{R}^2} e^{2\pi i x \cdot \xi} \, G(\xi) \, d\xi , \qquad G(\Phi(s, t)) = \frac{g(s) \, g(t)}{J(s, t)} , $$ {#eq:hrs-square-plane}
其中$G = 0$在$\Phi(D)$之外成立。

*Hausdorff-Young 不等式。* 设$r$是$\frac{p'}{2}$的对偶指数。则$1 < r < 2$，由@cor:hip-hausdorff-young得$\lVert Eg \rVert_{p'}^2 = \lVert (Eg)^2 \rVert_{p'/2} \le 2 \lVert G \rVert_r$。代回得：
$$ \lVert G \rVert_r^r = \iint_D |g(s)|^r |g(t)|^r \, J(s, t)^{1 - r} \, ds \, dt \le c_0^{1-r} \int_I \int_I |g(s)|^r \, |g(t)|^r \, |s - t|^{-(r-1)} \, ds \, dt . $$ {#eq:hrs-plane-energy}

*Hardy-Littlewood-Sobolev 不等式。* 右边是$\varphi = |g|^r$的阶为$a = 2 - r$、维数为$1$的分数次积分。设$b = \frac{2}{3 - r}$。则$\frac1b - \frac{1}{b'} = \frac2b - 1 = a$，并且$1 < b < \frac1a$，因为$1 < r < 2$。所以由@thm:hip-hls和 Hölder 不等式，二重积分不超过$\lVert \varphi \rVert_b \lVert T_a \varphi \rVert_{b'} \le C \lVert \varphi \rVert_b^2 = C \lVert g \rVert_{rb}^{2r}$。取$r = \frac{p'}{p' - 2}$，得到
$$ rb = \frac{2r}{3 - r} = \frac{p'}{p' - 3} = q' . $$
综上，$\lVert Eg \rVert_{p'}^2 \le C \lVert g \rVert_{q'}^2$，即@eq:hrs-plane-dual。
:::

曲率在哪里出现？它通过两点间的距离从下方界定了雅可比行列式。对于一条直线$J = 0$，所有点的和都位于同一条直线上。在$\mathbb{R}^3$中，曲面上点对具有四个参数，每个和都来自一组完整的点对曲线。平方后则给出较少信息，因此该证明无法解决该情形的问题。

::: check chk:hrs-plane
1. 对于$p = \frac54$，@thm:hrs-plane中$q$的最大值是多少？
2. 对于单位圆，$J$在@eq:hrs-square-plane中变为$|{\sin(\theta' - \theta)}|$。它在何处为$0$？为什么证明要用小弧段？
3. 对于$p = \frac43$，哪一步不成立？
:::
