---
title: 答案与解法
---

## 自我检测

::: answer chk:jac-opening
1. 至多$\varepsilon = \frac{\pi}{180} = 0.01745$，之后是长度$\frac{\pi}{2}$。
2. $\sinh r = 100$，所以 $r = 5.298$。
3. $f(r) = a \sin\frac{r}{a}$.
:::

::: answer chk:jac-equation
1. $J = \cos t \, E(t)$。设$\sigma$是具有$\sigma'(0) = E(0)$的大圆。在$\gamma$和$\sigma$的大的$S^2$中，与$\sigma$正交出发的所有大圆都在$\sigma$的两个极点处相交，对$t = \pm\frac{\pi}{2}$而言。
2. 只有$(t - a)\gamma'(t)$。
3. $J'' - R(J, \gamma')\gamma' = 0$解保持不变。
:::

::: answer chk:jac-dexp
1. 由$\frac{\sinh 2}{2} = 1.813$可知，与$v$平行的向量保持其长度。
2. $J(t) = t\gamma'(t)$，带有$J(1) = \gamma'(1)$的长度$|v|$。
3. $\frac{\pi}{\sqrt{k}}$（对于$n \ge 2$）。在这一距离$\mathrm{sn}_k = 0$处，所以$d\exp_p$不可逆。
:::

::: answer chk:jac-conjugate
1. $\gamma(\pi), \gamma(2\pi), \dots, \gamma(5\pi)$，每个的重数为$n - 1$。
2. 不对。$\exp_p$的导数在$B_\rho(0)$的每一点上都是可逆的。
3. 一个点，因为 $c' = 0$ 除以 @eq:jac-envelope。
:::

::: answer chk:jac-growth
1. $0.01 \, (\frac{1}{2} - \frac{4}{6} \cdot \frac{1}{8}) = 0.00417$.
2. $|J(2)| \ge 6$，因为$|J|$是凸函数，且具有$|J(0)| = 0$。
3. 它在小$t > 0$时给出$(|J|^2)' > 0$。场$(1 - t)w$在$\mathbb{R}^n$中有零点，但$J(0) \ne 0$。
:::

::: answer chk:jac-volume
1. $U = \frac{1}{a} \cot\frac{t}{a}$乘以单位矩阵，和$\theta = \big( a \sin\frac{t}{a} \big)^{n-1}$。
2. 函数$\varphi = \theta^{1/(n-1)}$在$\varphi = t + O(t^2)$附近是凹的，靠近$0$。因此它位于其切线$t$之下，在$0$处。
3. 特征值是实数，所以$\operatorname{tr} U^2$是平方和$\mu_a^2$。对于旋转角$90^\circ$，有$\operatorname{tr} U^2 = -2$。
:::

::: answer chk:jac-cartan
1. 对所有$q \in B_\rho(p)$有$\bar{K}(\varphi(q)) = K(q)$，其中映射$\varphi$指的是@eq:jac-cartan-map的映射。
2. 有$n$个$\bar{p}$，有$\frac{n(n-1)}{2}$个$L$。总数是$\frac{n(n+1)}{2}$。
3. 地图$\varphi$需要$(\exp_p)^{-1}$，最后一步需要每个位于$q$的向量是某个$J(1)$。
:::

::: answer chk:jac-killing
1. 第一个给出$\gamma'$，至一个常数。第二个关于$\gamma(0)$，给出$\sin t \, E(t)$，伴随平行单位场$E \perp \gamma'$。
2. $\gamma(\frac{\pi}{2})$和$\gamma(\frac{3\pi}{2})$的重数为$1$，以及$\gamma(\pi)$和$\gamma(2\pi)$的重数为$5$。
3. 这里$S_\nu$是数字$\frac{\cos\beta}{r}$。如果$\cos\beta > 0$，则焦点位于$t = \frac{r}{\cos\beta}$，在圆的轴上。否则不存在。
:::

::: answer chk:jac-computing
1. 对于偶数$n$，由于其重数是$n - 1$。
2. 是的，重数$2n - 1$是奇数。
3. 取$v = \nu$和$E_a$的基$T_pS$，从$A = 1$和$B = -S_\nu$开始。
:::

## 练习题

::: solution exr:jac-euclidean
$R = 0$和常数域是平行的，因此$J'' = 0$和$J(t) = u + tw$结合$u, w \in \mathbb{R}^n$。对于$\gamma(t) = p + tv$，取直线$f(s, t) = p + su + t(v + sw)$。
:::

::: solution exr:jac-equator
沿赤道有$K = \frac{1}{4}$，所以$f'' + \frac{1}{4} f = 0$和$f = 2\sin\frac{t}{2}$。第一个零点在$2\pi$，此时赤道回到它的第一个点。一般地，零点在$c\pi$。这恰好是在半圈之后，当且仅当$c > 1$。
:::

::: solution exr:jac-tangential
$(f\gamma')'' = f''\gamma'$和$R_\gamma(f\gamma') = 0$。因此方程是$f'' = 0$，且$f = \alpha + \beta t$。如果$f$有两个零点，则$f = 0$。
:::

::: solution exr:jac-product-conjugate
设$s$为$\gamma'$与$S^2$相切部分的长度。对于$s = 0$，所有雅可比场都是线性的，且不存在共轭点。对于$s > 0$，@ex:jac-product-density的场是$\frac{\sin st}{s} E_1$和$tE_2$。一个组合仅在$t > 0$处消失，当且仅当其沿$E_2$的部分为$0$和$\sin st = 0$。因此，对于$k = 1, 2, \dots$，共轭点位于$t = \frac{k\pi}{s}$，重数为$1$。
:::

::: solution exr:jac-wronskian
这个联络是度量的，所以
$$ \big( \langle J', V \rangle - \langle J, V' \rangle \big)' = \langle J'', V \rangle + \langle J', V' \rangle - \langle J', V' \rangle - \langle J, V'' \rangle = -\langle R_\gamma J, V \rangle + \langle J, R_\gamma V \rangle = 0 $$
由@eq:jac-symmetric。若$J$和$V$在一点处为零，则常数为$0$，且$\langle J', V \rangle = \langle J, V' \rangle$在整个$\gamma$上成立。
:::

::: solution exr:jac-two-zeros
由@eq:jac-tangential$\langle J, \gamma' \rangle$可知是一个线性函数$\alpha + \beta t$。它有两个零点，因此是$0$。
:::

::: solution exr:jac-sphere-determinant
设$r = |v| > 0$和$\gamma(t) = \exp_p(tv/r)$。导数将$v/r$变为$\gamma'(r)$。由@prop:jac-dexp和@prop:jac-constant可知，它将单位向量$w \perp v$变为$\frac{\sin r}{r} E(r)$。正交基的像相互垂直，因此行列式为$\pm\big( \frac{\sin r}{r} \big)^{n-1}$，若在$\gamma(r)$处的基是通过平行移动选取的，则符号为$+$。对于$n \ge 2$，它等于$0$当且仅当$|v| = k\pi$满足$k = 1, 2, \dots$。
:::

::: solution exr:jac-conjugate-symmetric
让$\gamma \colon [0, b] \to M$从$p$到$q$，并让$\bar{\gamma}(t) = \gamma(b - t)$。对于沿$\gamma$的场$J$，定义$\bar{J}(t) = J(b - t)$。则$\bar{J}'' (t) = J''(b - t)$成立。项$R(J, \gamma')\gamma'$含有因子$\gamma'$两次，因此其符号的变化无影响。故$J \mapsto \bar{J}$是将沿$\gamma$且两端为零的雅可比场映射到沿$\bar{\gamma}$的雅可比场的同构。这两个空间具有相同的维度。
:::

::: solution exr:jac-revolution
1. 设 $e = \frac{1}{f} \partial_\theta$。则 $\gamma' = \cos\psi \, \partial_r + \sin\psi \, e$，且 $N = -\sin\psi \, \partial_r + \cos\psi \, e$是与 $\gamma'$正交的平行单位场。因此 $\partial_\theta = f \sin\psi \, \gamma' + f \cos\psi \, N$。第一个系数是 @eq:rgeo-clairaut的常数 $c$，符合 @eq:jac-tangential的要求。第二个系数是 $f r'$。
2. 由第1部分可知，该场$f(r(t)) \, r'(t) \, N$是雅可比场。它在$t_1$和$t_2$处为零。它不是零场，因为$f > 0$和$r$不是常数。
:::

::: solution exr:jac-boundary-values
从雅可比场的空间到$T_{\gamma(0)}M \times T_{\gamma(b)}M$的映射$J \mapsto (J(0), J(b))$是线性的，且这两个空间的维数都是$2n$。其核中的场在两端都为零，因此它是$0$，因为两端不共轭。所以该映射是双射的。

在大圆上，每个雅可比场满足$b = \pi$，且具有$J(0) = 0$，则具有$J(\pi) = \beta\pi\gamma'(\pi)$。对于$w \perp \gamma'(\pi)$、$w \ne 0$，不存在具有$u = 0$的场。对于$w = 0$，存在所有平行$E \perp \gamma'$的场$\sin t \, E$。
:::

::: solution exr:jac-cpn-ball
由@ex:rgeo-cpn$\exp_p$在半径为$\frac{\pi}{2}$的球内是微分同胚。@eq:jac-cpn中的密度在所有方向上相同。因此由@eq:jac-polar-volume可知体积为
$$ \mathrm{vol}(S^{2n-1}) \int_0^r \sin^{2n-1} t \cos t \, dt = \frac{2\pi^n}{(n-1)!} \cdot \frac{\sin^{2n} r}{2n} = \frac{\pi^n}{n!} \sin^{2n} r . $$
对于$r = \frac{\pi}{2}$而言，这就是$\frac{\pi^n}{n!}$，即$\mathbb{C}P^n$的体积。球所排除的部分是一个$\mathbb{C}P^{n-1}$，其体积为$0$。
:::

::: solution exr:jac-linear-growth
取 $dx^2 + f(x)^2 dy^2$ 与 $\mathbb{R}^2$ 的 $f(x) = 1 + x^4$。然后 $K = -\frac{f''}{f} = -\frac{12x^2}{1 + x^4} \le 0$，且 $K = 0$ 仅对 $x = 0$ 成立。设 $\gamma(t) = (0, t)$。它是单位速度的测地线，因为 $f(0) = 1$ 和 $f'(0) = 0$。沿它有 $K = 0$，所以 $J'' = 0$ 和 $J = tE$ 与平行场 $E$ 相伴。因此 $|J(t)| = t \, |J'(0)|$。$\gamma$ 中每一点的邻域都包含具有 $K < 0$ 的点。
:::

::: solution exr:jac-biinvariant
1. 对于左不变场 $R(X, Y)Z = -\frac{1}{4} [[X, Y], Z]$（@exr:lcc-lie-group带 $c = \frac{1}{2}$）。因此 $R_\gamma Y = -\frac{1}{4} [[Y, X], X] = -\frac{1}{4} [X, [X, Y]]$。在左不变框架中的矩阵是常数。在此框架中，分量为 $y(t)$的场的导数为 $y' + \frac{1}{2} (\operatorname{ad} X) y$。所以平行场为 $e^{-\frac{t}{2} \operatorname{ad} X} y_0$。该矩阵与 $(\operatorname{ad} X)^2$可交换，因此 $R_\gamma$在平行框架中仍是相同的常数矩阵。
2. 映射$\operatorname{ad} X$是斜对称的。因此其特征值为$0$，以及成对出现的$\pm i\lambda_j$，对应$\lambda_j > 0$，每一对在李代数中给出一个平面，在该平面上$R_\gamma = \frac{1}{4} \lambda_j^2$。具有$J(0) = 0$的雅可比场是若干个在这些平面中平行于$\sin(\frac{1}{2} \lambda_j t) E$且具有$E$的场之和，以及在核中具有$tE$且具有$E$的场。因此共轭点出现在$t = \frac{2\pi k}{\lambda_j}$处，对应于$k = 1, 2, \dots$。重数是成对的$j$与$\lambda_j t \in 2\pi\mathbb{Z}$数量的两倍，因此是偶数。
3. 对于单位球面 $S^3$，我们有 $K = 1 = \frac{1}{4} |[X, Y]|^2$ 对于正交基 $X, Y$（@prop:rcur-biinvariant）。因此 $\lambda = 2$，共轭点位于 $k\pi$，重数为 $2$。
:::

::: solution exr:jac-hypersurface-focal
1. 由@eq:jac-centres可知，正$\kappa_i$的焦点位于$t = \frac{1}{\kappa_i}$。这些数值中最小的一个属于最大的$\kappa_i$，即$\kappa$。
2. 设$x(s)$为$S$中的曲线，具有$x(0) = p$和$x'(0) = X$，且设$h(s) = |x(s) - q|^2$。则$h'(0) = -2t \langle X, \nu \rangle = 0$和
$$ h''(0) = 2|X|^2 + 2 \langle x''(0), p - q \rangle = 2|X|^2 - 2t \langle x''(0), \nu \rangle = 2 \big( |X|^2 - t \langle S_\nu X, X \rangle \big) , $$
因为$x''(0)$的法向部分是$\mathrm{II}(X, X)$。所以$p$是$|x - q|^2$在$S$上的临界点，其在方向$e_i$上的二阶导数为$2(1 - t\kappa_i)$。对于$\kappa > 0$和$t < \frac{1}{\kappa}$，以及对于$\kappa \le 0$和所有$t > 0$，它在所有方向上均为正，因此$p$是一个严格局部极小值。对于$t > \frac{1}{\kappa} > 0$，它在$\kappa$的特征向量方向上为负。
:::

::: solution exr:jac-four-cusps
1. 设$p$为第一轴的终点，并从第二轴量出$\alpha$。关于第一轴的两个坐标平面的反射是$E$的等距变换，且固定$p$。它们将测地线映射到测地线，将共轭点映射到共轭点。因此$\rho(-\alpha) = \rho(\alpha)$和$\rho(\pi - \alpha) = \rho(\alpha)$。在$0$和$\pi$处对第一个方程求导，以及在$\pm\frac{\pi}{2}$处对第二个方程求导，得到$\rho' = 0$。

    在这些方向的每个邻域内，函数$\rho'$是奇函数。函数$\rho$是解析且非常数的，因此$\rho'$在那里改变符号。根据该定理，这些就是所有的尖点。
2. `TestCusps`在每种情况下都找到四个尖点，方向为$180$。对于半轴$1, 1.2, 1.5$，$\rho$的值在$(1, 0, 0)$处从$3.12016$变到$4.56143$，在$(0, 1.2, 0)$处从$2.88773$变到$4.75553$，在$(0, 0, 1.5)$处从$3.57073$变到$4.41406$。其他点是这个椭球面上的点$(0.7821, 0.5127, 0.6804)$、$(-0.1621, 0.4249, 1.3816)$和$(0.6442, 0, 1.1473)$，以及椭球面$2, 1.5, 1$和$1, 1.1, 3$上各一点。
3. $\rho$的取值区间收缩为一个点。脐点是$(0.59330, 0, 1.20748)$。在$(0.6442, 0, 1.1473)$处，数值从$3.76254$变为$4.03088$，而在较近的点$(0.5972, 0.0072, 1.2031)$处，数值从$3.94474$变为$3.97905$。仍然存在四个尖点，位于一条越来越小的曲线上。在脐点处，所有长度都是$3.96636$，曲线到达相反的点。
:::

::: solution exr:jac-analytic
1. 设$c \colon [0, 1] \to M$为从$p \in U$出发的曲线。由@lem:rgeo-uniformly-normal及紧致性可知，存在$\rho > 0$，使得对每个$s$，$\exp$是从半径为$\rho$的球到$B_\rho(c(s))$的微分同胚。

    *一步。* 设$\psi$是从$c(s)$的一个邻域到$M'$的开集的等距映射。设$\varphi_s = \exp_{\psi(c(s))} \circ \, d\psi \circ (\exp_{c(s)})^{-1}$在$B_\rho(c(s))$上成立。由@eq:rgeo-exp-isometry可知，在$c(s)$附近$\varphi_s = \psi$成立。形式$\varphi_s^* g' - g$在球内是解析的，并在球心附近为零。球是连通的，所以该形式为$0$，$\varphi_s$在整个球上是局部等距映射。

    *沿着一条曲线。* 选取满足$c([s_i, s_{i+1}]) \subset B_\rho(c(s_i))$的$0 = s_0 < \dots < s_k = 1$。从$s_0$处的$\psi = \varphi$开始。在$s_{i+1}$这一步中，取$c(s_{i+1})$附近的映射$\varphi_{s_i}$作为$\psi$。结果在每个点$c(s)$附近都是局部等距。由@thm:rgeo-isometry-rigidity可知，结果与划分无关：使两个结果在$c(s)$附近一致的$s$构成的集合既开又闭。

    *曲线的独立性。* 若一条曲线$\tilde{c}$具有相同的端点且接近$c$，则$\tilde{c}([s_i, s_{i+1}]) \subset B_\rho(c(s_i))$也接近。映射$\varphi_{s_i}$与$\varphi_{s_{i+1}}$在$\tilde{c}(s_{i+1})$附近一致，因为它们在与$c(s_{i+1})$相连的球交集部分具有刚性。因此，$\tilde{c}$在端点处给出相同的结果。故具有固定端点的同伦不会改变结果。由于$M$是单连通的，$\Phi(c(1)) = \varphi_{s_k}(c(1))$仅依赖于$c(1)$。它是一个局部等距映射，并且$\Phi = \varphi$取决于$U$，由$U$中的曲线决定。
2. 对$\varphi^{-1}$使用第1部分，得到一个局部等距映射$\Psi \colon M' \to M$。映射$\Psi \circ \Phi$在$U$上是恒等映射，所以由刚性，它是$M$上的恒等映射。同样，$\Phi \circ \Psi$也是恒等映射。去掉对$M'$的条件后结论不成立：对于平面$M$和环面$M'$，映射$\Phi$是投影，而投影不是单射。
3. 设$M = S^2$，并设$M'$是$S^2$把一个小圆盘内的度量改变后得到的，使$K$不是常数。圆盘外一个开集上的恒等映射是等距映射。局部等距映射$\Phi \colon M \to M'$的像是开集且紧致。所以$\Phi$是满射，并且$M'$处处有$K = 1$。安布罗斯改为假设：$\varphi$沿从$p$出发的所有折线测地线具有类似@eq:jac-cartan的性质：沿对应折线测地线的平行移动把$R$带到$R'$。
:::

::: solution exr:jac-hundred
检验`TestHundred`使用点`Point(p, q)`，其中$\cos p = 1 - \frac{2i - 1}{100}$且$q = 2\pi i\sqrt{2}$，并对$i = 1, \dots, 100$使用方向角$2\pi i\sqrt{3}$。最短长度为$2.85839$，最长为$4.84296$，平均值为$3.89149$。每走半步，长度的改变都不超过$10^{-8}$。

在这个椭球上，$K$从$\frac{a^2}{b^2 c^2} = 0.30864$变到$\frac{c^2}{a^2 b^2} = 1.56250$。数$\pi/\sqrt{K}$是$5.65487$和$2.51327$，所有长度都介于它们之间。这总是成立的。例如设$K \le k$，设$f$是方程@eq:jac-surface满足第一个零点为$t_0$的解，并设$g = \mathrm{sn}_k$。那么只要$f, g \ge 0$成立，就有$(f'g - fg')' = (k - K)fg \ge 0$。若$t_0 < \frac{\pi}{\sqrt{k}}$，则$f'(t_0) g(t_0) \ge 0$。但$f'(t_0) < 0$且$g(t_0) > 0$。交换$f$和$g$的角色，就得到另一个界。
:::

::: solution exr:jac-lean
乘积法则给出$(-kf)g + f'g' - \big( f'g' + f(-kg) \big)$，而`ring`表明这等于$0$。

```lean
example (k f g f' g' : ℝ → ℝ) (hf : ∀ t, HasDerivAt f (f' t) t)
    (hf' : ∀ t, HasDerivAt f' (-k t * f t) t) (hg : ∀ t, HasDerivAt g (g' t) t)
    (hg' : ∀ t, HasDerivAt g' (-k t * g t) t) (t : ℝ) :
    HasDerivAt (fun s => f' s * g s - f s * g' s) 0 t :=
  (((hf' t).mul (hg t)).sub ((hf t).mul (hg' t))).congr_deriv (by ring)
```
:::
