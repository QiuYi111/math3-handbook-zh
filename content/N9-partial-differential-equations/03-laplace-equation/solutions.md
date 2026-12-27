---
title: 答案与解法
---

## 自我检测

::: answer chk:plp-opening
1. 对于每一个$c$：拉普拉斯算子是$2 - 2 = 0$，而$xy$和$z$没有贡献。
2. 该函数是$\frac{A}{r} + B$，具有$A + B = 1$和$\frac{A}{2} + B = 0$。因此$A = 2$，$B = -1$，以及在$r = \frac32$处的值为$\frac43 - 1 = \frac13$。
3. 第一个是调和的，由@prop:plp-rotation与$R = -I$得出。第二个的拉普拉斯算子为$2|\nabla u|^2$。它仅在$\nabla u = 0$处处成立时才是调和的，因此仅当$u$为常数时成立。
:::

::: answer chk:plp-mean-values
1. 由对称性，$x_1^2, \dots, x_n^2$的平均值相等，它们的和为$r^2$。所以每个平均值是$\frac{r^2}{n}$。$x_2$的平均值是$0$，所以$3x_1^2 - x_2$的平均值是$\frac{3r^2}{n}$。
2. 不对。球包含点 $0$，其中 $u$不一定有定义。对于 $u = \log |x|$，在这样的圆上的平均值是 $\log r$，且为 $\log r > \log |x|$。确实，设 $s = |x|/r < 1$，并设 $e$为一个单位向量。由对称性可知，函数 $\log|x + r\xi| - \log r$在单位圆上的平均值等于函数 $\log |e + s\xi|$的平均值。函数 $y \mapsto \log |e + y|$在 $|y| < 1$上是调和的，因此该平均值为 $\log |e| = 0$。
3. 在@eq:plp-mollified中，因子$\psi_\varepsilon(s)$在围绕$x$的每个球面上是常数。因此它可以提出积分之外，剩下$u$的平均值。
:::

::: answer chk:plp-maximum
1. 不。否则$1$将是$\bar U$上的最大值，在$U$中取得，从而$u$在$U$上和$\bar U$上都是常数。但$0$和$1$都是边界值。
2. 最多为$0.01$，这由@cor:plp-uniqueness得出。
3. 由@eq:plp-bound与$F = 1$，以及$R = 1$和$n = 3$，得$|u(x)| \le \frac16 (1 - |x - c|^2) \le \frac16$。
:::

::: answer chk:plp-hopf
1. 它是负的。强最大值原理对$-u$给出$u > u(z)$在球内部成立。因此霍夫引理适用于$-u$，并给出$\partial_\nu(-u)(z) > 0$。
2. 数据必须满足 $n\omega_n = \int h \, dS = -\int f \, dx = -f \omega_n$，所以 $f = -n$。然后 $u = \frac12 |x|^2$ 是一个解，因为 $\Delta u = n$ 和 $\partial_\nu u = |x| = 1$ 在球面上。
3. 靠近中心$\Delta v < 0$，因此最大值原理不适用于$u + \eta v$那里。该环也提供了内部一个球面，在该球面上$u$比$u(z)$低一个固定量$m$。
:::

::: answer chk:plp-derivatives
1. 对每一个$r < 1$，$|\nabla u(0)| \le \frac{4}{\pi r}$。所以$|\nabla u(0)| \le \frac4\pi \approx 1.27$。对于$u = x_1$的值是$1$。
2. 是的。由于$5 + \sqrt{|x|} \le 6(1 + |x|)$，@cor:plp-liouville的第2部分表明$u$是仿射函数。一个非常数的仿射函数沿某条直线的增长速度约为$|x|$，这比$\sqrt{|x|}$更快。
3. 它是$0$，根据@prop:plp-analytic后的注记：$\mathbb{R}^2$是连通的。
:::

::: answer chk:plp-harnack
1. 随着$\frac{\rho}{R} = \frac13$，界限@eq:plp-harnack-r3是$\frac{2/3}{16/9} = \frac38$和$\frac{4/3}{4/9} = 3$。因此$\frac34 \le u(x) \le 6$。
2. 这个序列在$x_1 < 0$处并不递增。不等式$u_k \le u_{k+1}$必须在整个$U$上成立。
3. 在$(-1, 1)$上，若仿射函数$u \ge 0$取形式$a + bx$，则必有$|b| \le a$。商$\frac{a + |b|/2}{a - |b|/2}$在$|b| = a$时最大，此时等于$3$。所以$C = 3$。
:::

::: answer chk:plp-weyl
1. 是的。使$x_1$为有理数的点集是零测集，因此这些积分就是调和函数$x_2$的积分。所以$v = x_2$。
2. 设$\varphi \in C_c^\infty(U)$在紧集$K$之外为零。则$\int_U u_k \, \Delta\varphi \, dx = 0$，且$\big| \int_U (u - u_k) \Delta\varphi \, dx \big| \le \max |\Delta\varphi| \int_K |u - u_k| \, dx \to 0$。所以@eq:plp-weyl对$u$成立，而@thm:plp-weyl得出结论。
3. 函数$u$不必在$U$上可积，仅在紧子集上可积。此外，在$x$接近$\partial U$时，球$B(x, \varepsilon)$离开$U$，于是$\psi$不再属于$C_c^\infty(U)$。
:::

::: answer chk:plp-subharmonic
1. 拉普拉斯是$2 + 2a$。由@prop:plp-subharmonic-rules可知，它在$a \ge -1$处是亚调和的。
2. 不对。函数$\max(x_1, 0)$在$\mathbb{R}^n$上是亚调和的，且在半空间上是$0$。
3. 球面上的值是$1$，所以$h = 1$。提升在球内为$1$，在球外为$|x|^2$。
:::

::: answer chk:plp-discrete
1. 有四个未知数。由对称性可知，上方两个未知数的值为$a$，下方两个未知数的值为$b$。然后得到$4a = 1 + a + b$和$4b = a + b$。因此得到$a = 3b$和$9b = 1 + b$。这得出$b = \frac18$和$a = \frac38$。
2. 我们需要$N^2 \ge \frac{\pi^4}{48} \cdot 10^6$，所以$N \ge 1425$。由表可见，该函数的实际误差更小。
3. 由@eq:plp-energy-step可知，它不会改变$J$。解是$J$的唯一极小点，因此另一个初始值会对应更大的$J$。由于$J$是连续的，数值无法收敛到解；也无法收敛到其他值。在极限情况下，所有变化$2d$都将趋于$0$，此时所有方程都成立，极限即为解。
:::

::: answer chk:plp-c1-link
1. $\omega_{\mathrm{opt}} = 1.9391$和$\rho = 0.9391$。扫掠次数约为$\log 10 / (-\log 0.9391) = 37$。
2. 由$|\Delta_h E| \le \tau$可知$AE = -h^2 \Delta_h E$。因此$|E| \le \frac{\tau}{8}$说明$A^{-1}$的最大范数至多为$\frac{1}{8h^2} = \frac{N^2}{8}$。
:::

## 练习题

::: solution exr:plp-which
1. $6x - 6x = 0$：调和。
2. $4e^{2x} \sin y - e^{2x} \sin y = 3e^{2x} \sin y$: 不是调和的。
3. $2 + 2 - 4 = 0$：调和。
4. 调和：这是$|x|^{2 - n}$在$n = 4$的情形。由@eq:plp-radial-laplacian可得拉普拉斯为$6r^{-4} + \frac3r (-2r^{-3}) = 0$。
5. $2r^{-3} + \frac1r (-r^{-2}) = r^{-3}$: 不是调和的。
:::

::: solution exr:plp-constant
拉普拉斯算子是 $2 + 2 + 2a$。它在 $a = -2$中是 $0$。若函数是亚调和函数，则当且仅当 $4 + 2a \ge 0$，因此对于 $a \ge -2$。
:::

::: solution exr:plp-mean
由对称性可知，$x^2$、$y^2$和$z^2$的平均值相等，它们的和为$1$。$y$的平均值是$0$。因此，平均值为$\frac13$。

第二个球面上的点可写成$(1 + 2\xi_1, 2 + 2\xi_2, 2\xi_3)$，其中$|\xi| = 1$。该点处的函数值为$1 + 4\xi_1 + 4\xi_1^2 + 6 + 6\xi_2$。它的平均值为$1 + \frac43 + 6 = \frac{25}{3}$。球心处的值为$7$。函数$x^2$不调和，所以这两个数不相等。
:::

::: solution exr:plp-max-disc
该函数是调和的，因此最大值和最小值位于圆周上。存在$x^2 - y^2 = \cos 2\theta$。最大值$1$在$(\pm 1, 0)$处取得，最小值$-1$在$(0, \pm 1)$处取得。该函数不是常数，且区域连通，因此内部不存在其他点。
:::

::: solution exr:plp-radial
1. 当$x \ne 0$时，$\frac{\partial r}{\partial x_j} = \frac{x_j}{r}$，所以$u_{x_j} = \varphi'(r) \frac{x_j}{r}$。然后
$$ u_{x_j x_j} = \varphi''(r) \frac{x_j^2}{r^2} + \varphi'(r) \Big( \frac1r - \frac{x_j^2}{r^3} \Big) . $$
相加得 $j$。由于 $\sum x_j^2 = r^2$，和为 $\varphi'' + \varphi' \big( \frac{n}{r} - \frac1r \big)$。
2. 我们有 $\frac{d}{dr} \big( r^{n-1} \varphi' \big) = r^{n-1} \big( \varphi'' + \frac{n-1}{r} \varphi' \big)$。所以 $u$是调和的，当且仅当 $r^{n-1} \varphi'(r)$在 $(a, b)$上是常数 $c$，这意味着 $\varphi'(r) = c r^{1-n}$。对于 $n = 2$，这是 $\varphi = c \log r + B$。对于 $n \ge 3$，它是 $\varphi = \frac{c}{2 - n} r^{2-n} + B$。由 $A = c$和 $A = \frac{c}{2-n}$可得 @eq:plp-radial。
:::

::: solution exr:plp-square-harmonic
有 $\Delta(u^2) = 2|\nabla u|^2 + 2u \Delta u = 2|\nabla u|^2$。因此在 $U$ 上 $\nabla u = 0$，且 $u$ 在连通集 $U$ 上为常数。若 $U$ 不连通，则 $u$ 在每个连通分支上为常数，且常数可以不同：此时 $u$ 和 $u^2$ 都是调和函数。
:::

::: solution exr:plp-ball-source
@prop:plp-bound的第二部分与$g = 0$、$F = 1$、$c = 0$、$R = 1$结合得到$u \le \frac{1 - |x|^2}{2n}$。第一部分与$0$和$u$结合得到$u \ge 0$。函数$v = \frac{1 - |x|^2}{2n}$本身是一个解：在球面上满足$-\Delta v = \frac{2n}{2n} = 1$和$v = 0$。由唯一性$u = v$，且上界处处取得。
:::

::: solution exr:plp-gradient-subharmonic
记 $u_i$ 和 $u_{ij}$ 为导数。由 @cor:plp-smooth 可知，每个 $u_i$ 都是调和的，所以 $\Delta(u_i^2) = 2|\nabla u_i|^2$。对 $i$ 求和得到
$$ \Delta |\nabla u|^2 = 2 \sum_{i,j} u_{ij}^2 \ge 0 . $$
由@prop:plp-subharmonic-rules可知，$|\nabla u|^2$是亚调和函数。若它在连通集$U$内的某点取得最大值，则它为常数函数。因此所有$u_{ij}$均为$0$，所有$u_i$均为常数，且$u$是仿射函数。对于其他$u$，函数$|\nabla u|$在$U$内无最大值。对于无源场，最大强度出现在边界上。
:::

::: solution exr:plp-positive
设 $x, y \in \mathbb{R}^n$，且设 $d = |x - y|$。当 $R > 0$ 时，有 $B(x, R) \subseteq B(y, R + d)$。由于 $u > 0$，对两个球应用平均值性质可得
$$ u(x) \le \frac{1}{\omega_n R^n} \int_{B(y, R + d)} u \, d\xi = \Big( \frac{R + d}{R} \Big)^n u(y) . $$
令 $R \to \infty$。则 $u(x) \le u(y)$。两点可以互换，故 $u(x) = u(y)$。

若$u \le M$，则$M + 1 - u$是调和且正的，因此为常数。
:::

::: solution exr:plp-gradient
1. 设 $B = B(x, r)$。由 @cor:plp-smooth 可知，函数 $e \cdot \nabla u = \operatorname{div}(ue)$ 是调和的。由平均值性质以及 @eq:plp-divergence（取 $F = ue$），
$$ e \cdot \nabla u(x) = \frac{1}{\omega_n r^n} \int_B \operatorname{div}(ue) \, dy = \frac{1}{\omega_n r^n} \int_{\partial B} u \, (e \cdot \nu) \, dS . $$
这里 $|e \cdot \nu| \le 1$，$\partial B$的面积是 $n \omega_n r^{n-1}$。所以 $|e \cdot \nabla u(x)| \le \frac{n}{r} \max_{\partial B} |u|$。如果 $\nabla u(x) \ne 0$，取 $e = \nabla u(x)/|\nabla u(x)|$。
2. 同一公式给出 $|e \cdot \nabla u(x)| \le \frac{n}{r} \max_{\partial B} |u| \cdot \mu$，其中 $\mu$ 是 $|e \cdot \nu|$ 在球面上的平均值。对 $n = 3$，取 $t = e \cdot \nu$ 如 @ex:plp-shell 所示，则 $\mu = \frac12 \int_{-1}^1 |t| \, dt = \frac12$。这个界为 $\frac{3}{2r} \max_{\partial B} |u|$。
:::

::: solution exr:plp-polynomial
设 $|\alpha| = m = k + 1$、$x \in \mathbb{R}^n$ 和 $r > 0$。在 $\bar B(x, r)$ 上有 $|u| \le C(1 + |x| + r)^k$。由 @eq:plp-derivative-bound
$$ |D^\alpha u(x)| \le \Big( \frac{nm}{r} \Big)^{k+1} C (1 + |x| + r)^k . $$
当 $r \to \infty$ 时，右边趋于 $0$。因此，所有 $k + 1$ 阶导数在 $\mathbb{R}^n$ 上都为 $0$。在 $0$ 处的泰勒公式（@thm:taylor-higher-order-rn 的第1部分）的余项为 $0$，故 $u$ 是它的次数不超过 $k$ 的泰勒多项式。
:::

::: solution exr:plp-removable
1. 设 $w = u - h$，其中 $0 < |x| < \rho$。两个函数都有界，故 $|w| \le K$，且 $w$ 在 $|x| = \rho$ 上连续，在那里取值为 $0$。当 $n = 2$ 时设 $G(x) = \log \frac{\rho}{|x|}$，当 $n \ge 3$ 时设 $G(x) = |x|^{2-n} - \rho^{2-n}$。由 @prop:plp-radial 可知，$G$ 是调和的。它在 $0 < |x| < \rho$ 上为正，在 $|x| = \rho$ 上为 $0$，且当 $x \to 0$ 时 $G \to \infty$。
   设 $\varepsilon > 0$。当 $\delta > 0$ 充分小时，在球面 $|x| = \delta$ 上有 $\varepsilon G \ge K$。因此在环域 $\delta < |x| < \rho$ 的两个边界球面上都有 $\pm w - \varepsilon G \le 0$。由最大值原理，在环域内 $|w| \le \varepsilon G$。由于 $\delta$ 可以任意小，这对 $0 < |x| < \rho$ 都成立。令 $\varepsilon \to 0$。则 $w = 0$，故当 $0 < |x| < \rho$ 时 $u = h$。函数 $h$ 在 $0$ 处也是调和的，因此可将 $u$ 延拓到那里。
2. 这个界只在小球上用于 $\varepsilon G \ge |w|$。对 $n \ge 3$，只需当 $x \to 0$ 时 $|x|^{n-2} u(x) \to 0$。函数 $|x|^{2-n}$ 说明，不能要求低于这个极限。
:::

::: solution exr:plp-exterior
1. 由@prop:plp-radial取$\log |x|$为$n = 2$，$1 - |x|^{2-n}$为$n \ge 3$。利用$u = 0$可得两个具有相同边界值的解。
2. 设 $w$ 为两个解的差。它在 $E$ 上是调和的，在 $|x| = 1$ 上为 $0$，并在无穷远处趋于 $0$。设 $\varepsilon > 0$，取 $S$，使其满足 $|w| \le \varepsilon$ 对 $|x| \ge S$ 成立。在 $1 < |x| < S$ 上由最大值原理得 $|w| \le \varepsilon$。因此对每个 $\varepsilon$，在 $E$ 上都有 $|w| \le \varepsilon$，从而 $w = 0$。
3. 设 $|w| \le K$ 为两个有界解的差，并设 $\varepsilon > 0$。当 $S > 1$ 满足 $\varepsilon \log S \ge K$ 时，对 $|x| = 1$ 和对 $|x| = S$ 都有 $\pm w \le \varepsilon \log |x|$。因此这在 $1 < |x| < S$ 上成立。由于 $S$ 可以任意大，故在 $E$ 上有 $|w| \le \varepsilon \log |x|$。令 $\varepsilon \to 0$。
:::

::: solution exr:plp-corner
1. $\Delta(xy) = 0$。在 $Q$ 内两个坐标都为正，所以 $u < 0 = u(0)$，且在 $\bar Q$ 上有 $u \le 0$。梯度 $(-y, -x)$ 在原点处为 $0$。
2. 设$B(c, \rho) \subseteq Q$在其边界上为$0$。则$|c| = \rho$。该球位于$x > 0$内，所以$c_1 \ge \rho$，同样地$c_2 \ge \rho$。于是得$|c| \ge \sqrt2 \, \rho > \rho$，这是一矛盾。因此@thm:plp-hopf在$0$处不成立。
3. 令 $u = -r^{\pi/\alpha} \sin \frac{\pi\theta}{\alpha}$，即减去 $z^{\pi/\alpha}$ 的虚部。它在 $S$ 上是调和的且为负，在两条直边上为 $0$。由于 $\frac{\pi}{\alpha} > 1$，当 $r \to 0$ 时 $\frac{u}{r} \to 0$。因此 $0$ 处沿各方向的方向导数都为 $0$。当 $\alpha = \frac\pi2$ 时，该导数为 $-2xy$。
:::

::: solution exr:plp-harnack-1887
1. 设 $r < S < R$。半径为 $S$ 的圆盘中的泊松公式为
$$ u(re^{i\theta}) = \frac{1}{2\pi} \int_0^{2\pi} \frac{S^2 - r^2}{S^2 - 2Sr \cos(\theta - t) + r^2} \, u(Se^{it}) \, dt . $$
分母介于 $(S - r)^2$ 和 $(S + r)^2$ 之间。因此核介于 $\frac{S - r}{S + r}$ 和 $\frac{S + r}{S - r}$ 之间。由于 $u \ge 0$，且 $u(Se^{it})$ 的均值为 $u(0)$，我们得到以 $S$ 替代 $R$ 的界限。令 $S \to R$。
2. 记 $q = q(r)$。函数 $M - u$ 至少为 $0$，且对 $|z| \le r$ 有 $q(|z|) \le q$。所以 $M - u(z) \ge \frac1q (M - u(0))$。同理 $u(z) - m \ge \frac1q (u(0) - m)$。因此
$$ \max_{|z| \le r} u \le M - \frac{M - u(0)}{q} , \qquad \min_{|z| \le r} u \ge m + \frac{u(0) - m}{q} . $$
其差最多为 $(M - m) \big( 1 - \frac1q \big)$，且 $1 - \frac{R - r}{R + r} = \frac{2r}{R + r}$。
3. 由第2部分，对每个 $R > r$ 都有 $\omega(r) \le \frac{2r}{R + r} \, \omega(R) \le 2r \, \frac{\omega(R)}{R}$。如果 $\frac{\omega(R)}{R}$ 不能保持大于某个正数，那么对某个大的 $R$，它可以任意小。因此对每个 $r$ 都有 $\omega(r) = 0$，故 $u$ 为常数。函数 $x$ 满足 $\omega(R) = 2R$，说明该条件是精确的。
:::

::: solution exr:plp-hopf-1952
1. 设 $w$ 在 $x$ 处取得局部最大值。则 $\nabla w(x) = 0$，且二阶导数矩阵 $H$ 对每个 $e$ 都满足 $e^{\mathsf T} H e \le 0$。设 $e_1, \dots, e_n$ 是矩阵 $(a_{ij}(x))$ 的正交归一特征向量，对应特征值为 $\mu_k \ge \lambda > 0$。则 $Lw(x) = \sum_{i,j} a_{ij} H_{ij} = \sum_k \mu_k \, e_k^{\mathsf T} H e_k \le 0$。
2. $e^{-\alpha|x|^2}$ 的导数是 $-2\alpha x_i e^{-\alpha|x|^2}$ 和 $(4\alpha^2 x_i x_j - 2\alpha \delta_{ij}) e^{-\alpha|x|^2}$，其中当 $i = j$ 时 $\delta_{ij}$ 为 $1$，否则为 $0$。每个 $a_{ii}$ 至多为 $\Lambda$。因此对 $\frac R2 < |x| < R$，
$$ Lv \ge 2\alpha e^{-\alpha|x|^2} \big( 2\alpha\lambda|x|^2 - n\Lambda - \beta|x| \big) \ge 2\alpha e^{-\alpha|x|^2} \Big( \frac{\alpha\lambda R^2}{2} - n\Lambda - \beta R \Big) . $$
   当 $\alpha > \frac{2(n\Lambda + \beta R)}{\lambda R^2}$ 时，这是正的。在 @thm:plp-hopf 的证明中，函数 $w = u - u(z) + \eta v$ 现在在环域内满足 $Lw > 0$。由第1部分，它在环域内没有最大值，所以它在闭环域上的最大值位于两个球面之一上。在那里 $w \le 0$。证明的其余部分不变。
3. 设 $M$ 为最大值，令 $W = \{ x \in U : u(x) = M \}$。假设 $W \ne U$。由于 $U$ 连通，而 $W$ 是 $U$ 中的闭非空子集，因此 $W$ 不是开集。所以存在 $y \in W$，使以 $y$ 为中心的每个球都含有 $U \setminus W$ 中的点。取 $d > 0$，使 $B(y, 2d) \subseteq U$，并取一点 $p \in B(y, d)$，使 $u(p) < M$。从 $p$ 到 $W$ 的距离 $\rho$ 满足 $0 < \rho \le |p - y| < d$。球 $\bar B(p, d)$ 位于 $U$ 内。因此该距离在点 $z \in W$ 处取得，且在 $B(p, \rho)$ 上有 $u < M$。
   由第2部分，函数 $u$ 在 $z$ 处沿方向 $z - p$ 的方向导数为正。但 $z$ 是 $U$ 中的点，$u$ 在该点取得最大值，故 $\nabla u(z) = 0$。矛盾，因此 $W = U$。
:::

::: solution exr:plp-best-factor
软件包中的函数 `BestFactor` 给出这些数。

| $N$ | 最佳 $\omega$ | 扫描次数 | $\omega = 1$ 时的扫描次数 | $\frac{2}{\omega} - 1$ | $\sin\frac{\pi}{N}$ |
| --- | --- | --- | --- | --- | --- |
| $8$ | $1.45$ | $33$ | $131$ | $0.379$ | $0.383$ |
| $16$ | $1.68$ | $67$ | $491$ | $0.190$ | $0.195$ |
| $32$ | $1.83$ | $135$ | $1820$ | $0.093$ | $0.098$ |

当 $N$ 增大时，最佳因子趋近于 $2$。每当 $N$ 翻倍，最佳因子的扫描次数也翻倍；对 $\omega = 1$，扫描次数以接近 $4$ 的倍数增长。最后两列很接近，这表明 $\omega = \frac{2}{1 + \sin(\pi/N)}$。这就是杨氏公式 [@young1954]。扫描次数最少的因子略大于该公式，因为停止规则只看到有限次扫描。
:::

::: solution exr:plp-lean-add
在 Mathlib 中，`HarmonicOnNhd f s`指出：`f`在`s`的每一点处都是调和的：它在该点二阶连续可微，且其拉普拉斯算子在该点附近为$0$。对于开集，这就是我们的定义。

```lean
import Mathlib.Analysis.InnerProductSpace.Harmonic.Basic

open InnerProductSpace

theorem harmonic_sum {U : Set (EuclideanSpace ℝ (Fin 3))}
    {u v : EuclideanSpace ℝ (Fin 3) → ℝ}
    (hu : HarmonicOnNhd u U) (hv : HarmonicOnNhd v U) :
    HarmonicOnNhd (u + v) U :=
  hu.add hv
```

在纸上，证明就是$\Delta(u + v) = \Delta u + \Delta v = 0$。
:::
