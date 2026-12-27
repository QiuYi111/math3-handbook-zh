---
title: 答案与解法
---

## 自我检测

::: answer chk:pfs-opening
1. 这个符号是$4\pi^2|\xi|^2 + q$。恰好在$q > 0$时，它没有实零点。在$q = 0$时，它在$0$处为零；在$q < 0$时，它在一个球面上为零。
2. $u(x) = \int_0^\pi \sin(x - y) \, dy = \cos(x - \pi) - \cos x = -2\cos x$.
3. $\frac13 E$，以及反射分布 $E(-x)$。
:::

::: answer chk:pfs-heat
1. $t > 0$时$E(x, t) = K_{\kappa t}(x)$，$t \le 0$时为$0$。$x$中的变换是$e^{-4\pi^2\kappa t|\xi|^2}$。
2. $E(x, -t)$，因为$t$的反射将$\partial_t$变为$-\partial_t$。
3. 仅在$(0, 0)$处。在$(x, 0)$附近（$x \ne 0$），当$t \to 0$时，值$K_t(x)$趋近于$0$。在$(0, 0)$处，$K_t(0) \to \infty$。
:::

::: answer chk:pfs-wave
1. 仅适用于$n = 1$。对于$n = 2$，密度在边界处无界，对于$n = 3$则不存在密度。
2. $\int_{\mathbb{R}^3} \frac{\varphi(x - y)}{4\pi|y|} \, dy = (\Phi * \varphi)(x)$。这是牛顿势，是$-\Delta u = \varphi$的稳态解。
3. $D = F(x - t)$，其中$F = \mathbf{1}_{(0, \infty)}$。用变量$p = x - t$和$q = x + t$，我们有$\Box\varphi = -4\varphi_{pq}$；对每个$p$，$\varphi_{pq}$在$q$上的积分是$0$。所以$\Box D = 0$。但$D$在$\{ t < 0 \}$上不等于$0$，所以该命题不适用。
:::

::: answer chk:pfs-helmholtz
1. 符号。函数$\Phi$属于$-\Delta$，所以$\Delta\Phi = -\delta$。
2. 它是$E_k$和$\overline{E_k}$的平均值，因此为$-\Delta u - k^2 u = \delta$。它并不具有外向性，因为它包含入射波$\overline{E_k}$。
3. 当$k = 0$时，积分$J$不再能界定$I$。条件是$r\partial_r u \to 0$。函数$r\partial_r u = x \cdot \nabla u$也是调和的，所以由最大值原理，它是$0$，且$u$为常数。所有常数都满足该条件。
:::

::: answer chk:pfs-malgrange
1. 这里$a_0 = 1$是空积，商为常数$\bar c/c$，其中$T_0 = \frac{\bar c}{c} \delta$。所以$E = \frac{1}{\bar c} \cdot \frac{\bar c}{c} \, \delta = \frac1c \delta$。
2. 不对。首项部分是$P_2(z, z_{n+1}) = z_{n+1}^2 - \sum_l z_l^2$，并且$P_2(e_1, 1) = 0$。我们可以取$\eta = (0, 1)$。
3. 看符号：系数依赖于$x$时，变换不会把$P$变成乘积。而且$\overline P(2\lambda\eta - \partial)\delta$的系数还会依赖于$x$。
:::

::: answer chk:pfs-regularity
1. 是。$H(x) \sin x$是一个在$0$之外光滑的基本解。它在$0$处不光滑，但右端$\delta$在那里也不光滑。
2. 是。$E_k$是$-\Delta - k^2$的基本解，并且在$0$之外光滑。
3. 不对。在与$t = 0$相交的开集上，分布$u_t - \Delta u$不是$0$：它是$\varphi \mapsto \int \varphi(x, 0) \, dx$。
:::

::: answer chk:pfs-dispersion
1. $(-i\omega)^2 + (ik)^4 = 0$，所以 $\omega = \pm k^2$。相速度是 $\pm k$，群速度是 $\pm 2k$。
2. 对于$1 - 3k^2 < 0$，即$|k| > \frac{1}{\sqrt3}$。
3. $\frac{k}{\omega} \to 0$等于$k \to 0$，且$\big| \frac k\omega \big| \to 1$等于$|k| \to \infty$。短波几乎像光一样传播。
:::

::: answer chk:pfs-computing
1. $\alpha = e^{-ickt}$，$\beta = 0$。那个因子是复数，而程序给出的是实因子。
2. $\ell \ge 20 + 1 + 3 = 24$.
3. 它在$t$上不取任何步长。每个系数都乘以时间$t$对应的精确因子，因此不会累积误差。
:::

## 练习题

::: solution exr:pfs-symbols
$\frac{d}{dx} + 2$ 的符号是 $2\pi i\xi + 2$，没有实零点。$\Delta^2$ 的符号是 $16\pi^4|\xi|^4$，零点为 $0$。$\partial_x\partial_y$ 的符号是 $-4\pi^2\xi_1\xi_2$，它在两条坐标轴上为零。$\partial_x + i\partial_y$ 的符号是 $2\pi i(\xi_1 + i\xi_2)$，零点为 $0$。$i\partial_t + \Delta$ 的符号是 $-2\pi\tau - 4\pi^2|\xi|^2$，它在抛物面$\tau = -2\pi|\xi|^2$上为零。$\partial_t^2 - \Delta + \mu^2$ 的符号是 $-4\pi^2\tau^2 + 4\pi^2|\xi|^2 + \mu^2$，它在双曲面$\tau^2 = |\xi|^2 + \frac{\mu^2}{4\pi^2}$上为零。
:::

::: solution exr:pfs-first-order
设$E = H(x)e^{-ax}$。则$E' = \delta - aE$，因为$e^0 = 1$。另一个是$E - e^{-ax} = -H(-x)e^{-ax}$。第一个恰好对$a \ge 0$是缓增的，第二个恰好对$a \le 0$是缓增的。
:::

::: solution exr:pfs-third-order
$-i\omega + (ik)^3 = 0$给出$\omega = -k^3$。相速度是$-k^2$，群速度是$-3k^2$。所有波包向左移动，短波移动得更快。
:::

::: solution exr:pfs-heat-semigroup
由@thm:ftr-gaussian$\hat K_t(\xi) = e^{-4\pi^2 t|\xi|^2}$。在$\xi = 0$处，这是$\int K_t \, dx = 1$。$K_s * K_t$的变换是$\hat K_s \hat K_t = e^{-4\pi^2(s + t)|\xi|^2} = \hat K_{s+t}$（@thm:ftr-convolution）。两个函数均可积且连续，因此由反演可知它们相等。
:::

::: solution exr:pfs-exponential
对于$E = -\frac{1}{2a} e^{-a|x|}$，当$x > 0$时，$E' = \frac12 e^{-a|x|}$；当$x < 0$时，$E' = -\frac12 e^{-a|x|}$。$E'$在$0$处的跳跃为$1$，所以$E'' = \delta - \frac a2 e^{-a|x|} = \delta + a^2 E$。另一个是$H(x) \frac{\sinh ax}{a}$，它在$0+$处的值为$0$，斜率为$1$。第二个减第一个在$0$两侧为$\frac{e^{ax}}{2a}$。第二个减第一个满足$u'' = a^2 u$。

没有其他解在两端都趋于$0$，因为$c_1 e^{ax} + c_2 e^{-ax}$仅在$c_1 = c_2 = 0$时如此。
:::

::: solution exr:pfs-heat-proof
设$\varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$，其在$x$中的变换为$\hat\varphi(\xi, t)$。它比$|\xi|$的每一项衰减得更快，且在$t$上一致成立，包括其在$t$中的导数。我们通过逆变换公式写出$\varphi$，并使用$\hat K_t(-\xi) = \hat K_t(\xi)$。由此得到$\int K_t(x) \varphi(x, t) \, dx = \int e^{-4\pi^2 t|\xi|^2} \hat\varphi(\xi, t) \, d\xi$（对$t > 0$成立）。函数$-\varphi_t - \Delta\varphi$的变换为$-\hat\varphi_t + 4\pi^2|\xi|^2 \hat\varphi$。由菲比尼定理
$$ \langle E, -\varphi_t - \Delta\varphi \rangle = \int_{\mathbb{R}^n} \int_0^\infty e^{-4\pi^2 t|\xi|^2} \big( -\hat\varphi_t + 4\pi^2|\xi|^2 \hat\varphi \big) \, dt \, d\xi . $$
被积函数的内层部分是 $-\frac{\partial}{\partial t} \big( e^{-4\pi^2 t|\xi|^2} \hat\varphi \big)$，对于大的 $t$，有 $\hat\varphi = 0$。因此内层积分是 $\hat\varphi(\xi, 0)$，结果为 $\int \hat\varphi(\xi, 0) \, d\xi = \varphi(0, 0)$。
:::

::: solution exr:pfs-complex
$E$是局部可积的，因为$|E| = \frac{1}{2\pi r}$。设$\varphi$为一个检验函数。$L = \partial_x + i\partial_y$的转置是$-L$。在极坐标下$x + iy = re^{i\theta}$和$L = e^{i\theta} \big( \partial_r + \frac ir \partial_\theta \big)$。所以
$$ \langle LE, \varphi \rangle = -\lim_{\varepsilon \to 0} \int_\varepsilon^\infty \int_0^{2\pi} \frac{e^{-i\theta}}{2\pi r} \, e^{i\theta} \Big( \varphi_r + \frac ir \varphi_\theta \Big) r \, d\theta \, dr . $$
$\varphi_\theta$在圆上的积分是$0$。$\varphi_r$在$r > \varepsilon$上的积分在半径$\varepsilon$处为$-\varphi$。因此我们得到半径为$\varepsilon$的圆上$\varphi$的平均值，它趋近于$\varphi(0)$。
:::

::: solution exr:pfs-difference
1. $P(\partial)(E_1 - E_2) = \delta - \delta = 0$，以及$P(\partial)(E + u) = \delta$若$P(\partial)u = 0$。函数$xH(x)$是$\frac{d^2}{dx^2}$的一个基本解，因为它的导数是$H$。具有$u'' = 0$的分布是$a + bx$。因此它们都是$xH(x) + a + bx$，而$\frac12|x|$是具有$a = 0$、$b = -\frac12$的那个。
2. 设$D$为两个温顺前向函数的差。则$(2\pi i\tau + 4\pi^2|\xi|^2)\hat D = 0$。该因子是光滑的，并且仅在$(0, 0)$处消失。一个支撑远离$(0, 0)$的测试函数$\chi$是该因子乘以另一个测试函数，因此$\hat D(\chi) = 0$。所以$\hat D$的支撑为空或原点。由@prop:lcvx-point-support可知，$\hat D$是$\delta$的有限阶导数之和，且$D$是多项式。由于$D = 0$对$t < 0$成立，故其为零多项式。
:::

::: solution exr:pfs-tensor
$E_1(x)E_2(y)$是局部可积的。对于一个测试函数$\varphi(x, y)$和固定的$x$，函数$y \mapsto P_1(-\partial_x)\varphi(x, y)$也是一个测试函数。所以
$$ \int E_1(x) \int E_2(y) \, P_2(-\partial_y) P_1(-\partial_x) \varphi(x, y) \, dy \, dx = \int E_1(x) \, (P_1(-\partial_x)\varphi)(x, 0) \, dx = \varphi(0, 0) . $$
对于$\partial_x\partial_y$我们得到$H(x)H(y)$，这是象限的指示量。
:::

::: solution exr:pfs-laplace-proof
设 $n \ge 3$，设 $\varphi$ 为一个检验函数。对于 $t > 0$，设 $m(t) = \int K_t\varphi \, dx$，即 $K_t * \varphi$ 在 $0$ 处的值（其中 $K_t$ 为偶函数）。由 @thm:pht-cauchy 得 $m(t) \to \varphi(0)$ 为 $t \to 0$。由于 $K_t \le (4\pi t)^{-n/2}$，故 $m(t) \to 0$ 也为 $t \to \infty$。由于 $\partial_t K_t = \Delta K_t$，两次分部积分得到 $m'(t) = \int K_t \, \Delta\varphi \, dx$。

由第1部分及Tonelli定理得$\int_0^\infty \int K_t|\Delta\varphi| \, dx \, dt = \int \Phi|\Delta\varphi| \, dx$。这是有限的，因为$\Phi$是局部可积的。所以由Fubini定理
$$ \langle -\Delta\Phi, \varphi \rangle = -\int \Phi \, \Delta\varphi \, dx = -\int_0^\infty m'(t) \, dt = \varphi(0) . $$
:::

::: solution exr:pfs-bilaplacian
对于$r = |x| > 0$在$\mathbb{R}^n$中，有$\Delta r^p = p(p + n - 2) r^{p - 2}$。对于$n = 3$，这得到$\Delta r = \frac2r$。它也成立于分布意义下。对于一个测试函数$\varphi$，我们对$\int_{|x| > \varepsilon} r\Delta\varphi \, dx$应用格林公式。球面上的项$|x| = \varepsilon$包含$r$和$\partial_r r = 1$，面积为$4\pi\varepsilon^2$，因此它们趋于$0$。所以$\Delta^2\big( -\frac{r}{8\pi} \big) = -\Delta \frac{1}{4\pi r} = -\Delta\Phi = \delta$。

对于$n = 5$我们有$\Delta r^{-1} = -2r^{-3}$，再次在$0$处没有项，因为球面上的项规模为$\varepsilon^4 \cdot \varepsilon^{-2}$。由@eq:pfs-laplace得$\Phi = \frac{\Gamma(3/2)}{4\pi^{5/2}} r^{-3} = \frac{1}{8\pi^2} r^{-3}$。所以$\Delta^2(cr^{-1}) = -2c\Delta r^{-3} = 16\pi^2 c \, \delta$和$c = \frac{1}{16\pi^2}$。
:::

::: solution exr:pfs-three-weights
1. 设 $D = (\lambda_0 - \lambda_1)(\lambda_0 - \lambda_2)(\lambda_1 - \lambda_2)$。则 $a_0 = \frac{\lambda_1 - \lambda_2}{D}$、$a_1 = -\frac{\lambda_0 - \lambda_2}{D}$ 和 $a_2 = \frac{\lambda_0 - \lambda_1}{D}$。分子之和为 $0$。以因式 $\lambda_j$ 计算，和为 $\lambda_0\lambda_1 - \lambda_0\lambda_2 - \lambda_1\lambda_0 + \lambda_1\lambda_2 + \lambda_2\lambda_0 - \lambda_2\lambda_1 = 0$。以因式 $\lambda_j^2$ 计算，得 $\lambda_0^2(\lambda_1 - \lambda_2) - \lambda_1^2(\lambda_0 - \lambda_2) + \lambda_2^2(\lambda_0 - \lambda_1)$，展开 $D$ 后为 $D$。每个 $\lambda_j$ 是方程 $\lambda^3 = \sigma_1\lambda^2 - \sigma_2\lambda + \sigma_3$ 的根，其对应 $\sigma_1 = \lambda_0 + \lambda_1 + \lambda_2$ 以及其它对称和 $\sigma_2$、$\sigma_3$。乘以 $a_j$ 并加和。前三个和得到 $\sigma_1$。
2. 对于$s = 2\pi i\xi + \lambda$，商是$\frac{(2\lambda - s)^2}{s^2} = 1 - \frac{4\lambda}{s} + \frac{4\lambda^2}{s^2}$。函数$\frac1s$和$\frac{1}{s^2}$是$H(x)e^{-\lambda x}$和$xH(x)e^{-\lambda x}$的变换。因此$e^{\lambda x}T = \delta - 4\lambda H(x) + 4\lambda^2 xH(x)$。权重保持$4xH(x)$，且$P_2(2) = 4$。所以$E = xH(x)$。
:::

::: solution exr:pfs-plane-wave
$W_t$的密度仅依赖于$|x|$，因此我们可以取$\xi = (|\xi|, 0)$。设$|x_1| < t$和$b = \sqrt{t^2 - x_1^2}$。则
$$ \int_{-b}^b \frac{dx_2}{2\pi\sqrt{b^2 - x_2^2}} = \frac{1}{2\pi} \Big[ \arcsin\frac{x_2}{b} \Big]_{-b}^b = \frac12 . $$
所以变换是$\frac12 \int_{-t}^t e^{-2\pi i x_1|\xi|} \, dx_1 = S_t(\xi)$，由证明的第一步得出，质量是$S_t(0) = t$。

解为 $\hat u = \partial_t S_t \, \hat g + S_t \, \hat h$（@thm:fpde-wave）。所以
$$ u(x, t) = \frac{\partial}{\partial t} \int_{|y| < t} \frac{g(x - y)}{2\pi\sqrt{t^2 - |y|^2}} \, dy + \int_{|y| < t} \frac{h(x - y)}{2\pi\sqrt{t^2 - |y|^2}} \, dy , $$
这就是泊松公式 @eq:pwv-poisson。
:::

::: solution exr:pfs-liouville
1. 我们有 $P(2\pi i\xi)\hat u = 0$。如果 $\chi \in C_c^\infty(\mathbb{R}^n \setminus \{ 0 \})$，那么 $\chi/P(2\pi i\xi)$也是一个测试函数，因此 $\hat u(\chi) = 0$。所以 $\hat u$的支撑集为空或 $\{ 0 \}$，且 $\hat u$是 $\delta$（@prop:lcvx-point-support）的有限个导数之和。这样的和的逆变换是一个多项式。
2. $u$被其有界项所制约，符号$-4\pi^2|\xi|^2$仅在$0$处消失。因此$u$是一个多项式，$u = \sum_j u_j$且关于$u_j$齐次，次数为$j$。对于固定的$x$，多项式$u(rx) = \sum_j r^j u_j(x)$关于$r$的次数最多为$C(1 + r|x|)^N$。所以$u_j(x) = 0$对$j > N$成立。

第一部分也适用于热算子。在全体$\mathbb{R}^n \times \mathbb{R}$上，方程$u_t = \Delta u$的平稳解是多项式，例如$|x|^2 + 2nt$。
:::

::: solution exr:pfs-malgrange1956
1. 设 $p(z) = \sum_q c_q z^q$与$c_m = a$，且$p^*(z) = z^m \, \overline{p(1/\bar z)} = \sum_q \overline{c_q} z^{m - q}$。这是一个具有$p^*(0) = \bar a$的多项式，且$|p^*| = |p|$对$|z| = 1$成立。由平均值性质得$\bar aF(0) = \frac{1}{2\pi} \int p^*(e^{i\theta})F(e^{i\theta}) \, d\theta$。取模。
2. $z^m$在$p$中的系数是$P_m(\eta)$，且$F(0) = \hat\varphi(\xi)$。积$p(z)F(z)$是$e^{-z\eta \cdot x} P(\partial)\varphi$在$\xi$处的变换，通过分部积分得到。因此$|P_m(\eta)\hat\varphi(\xi)|$至多是$\theta$上这些变换模的平均值，加上$z = e^{i\theta}$。我们在$L^2$中取$\xi$的范数，使用积分的闵可夫斯基不等式和傅里叶变换的帕兰切尔定理，并注意到$|e^{-z\eta \cdot x}| \le e^{|\eta|R}$对$|x| \le R$和$|z| = 1$成立。
3. $P(-\partial)$有上部$(-1)^m P_m$。因此对所有$\varphi \in C_c^\infty(U)$成立$\lVert\varphi\rVert \le C\lVert P(-\partial)\varphi \rVert$。在$L^2(U)$中所有$P(-\partial)\varphi$的子空间上，映射$P(-\partial)\varphi \mapsto \int f\varphi \, dx$是良定义的、线性的，并且被$C\lVert f \rVert$有界。根据Hahn-Banach定理和Riesz定理，存在一个$u \in L^2(U)$，使得对所有$\varphi$有$\int u \, P(-\partial)\varphi \, dx = \int f\varphi \, dx$。这就是$P(\partial)u = f$。
:::

::: solution exr:pfs-lewy1957
1. 由格林公式得 $\int_{|z| = r} u \, dz = i \int_{|z| < r} (u_x + iu_y) \, dx \, dy$。$r$中的导数为 $i \int_0^{2\pi} (u_x + iu_y) \, r \, d\theta = i \int_0^{2\pi} (\psi' + 2izu_t) \, r \, d\theta = 2\pi ir\psi' - 2r \int_0^{2\pi} zu_t \, d\theta$。在圆周 $dz = iz \, d\theta$上，因此最后的积分是 $-iV_t$。$r$中的导数为 $2\pi ir\psi' + 2irV_t$。我们除以 $\frac{ds}{dr} = 2r$。
2. 设 $U = V + \pi\psi$。由第1部分 $U_s = i(\pi\psi' + V_t) = iU_t$，即为 $U_t + iU_s = 0$。这是 $t + is$ 的柯西-黎曼方程。由于 $s \to 0$，$V \to 0$ 且 $U \to \pi\psi$，其为实数。由施瓦茨反射原理，$U$ 可延拓为在 $0$ 附近的一个全纯函数，而 $\pi\psi$ 是该函数在实轴上的限制。
3. 取 $f = \psi'(t)$ 与 $\psi'(t) = e^{-1/t}$ 对应 $t > 0$，并将 $0$ 对应 $t \le 0$。这很平滑且真实。在 $0$ 处的所有导数都是 $0$，但 $\psi'$ 在 $0$ 附近不是 $0$。因此 $\psi$ 在 $0$ 附近不可解析，且不存在解 $u$。
:::

::: solution exr:pfs-period
1. 最大的误差出现在时期两端。

   | $\ell$ | $8$ | $12$ | $16$ | $20$ |
   | --- | --- | --- | --- | --- |
   | 错误 | $1.8 \cdot 10^{-2}$ | $3.3 \cdot 10^{-4}$ | $1.2 \cdot 10^{-6}$ | $9.2 \cdot 10^{-10}$ |

   公式@eq:pfs-period-error给出相同的数字。
2. 错误是 $2.5 \cdot 10^{-6}$。它来自两个最近的副本，中心为 $\pm 8$，而 $\frac{2}{\sqrt5} e^{-64/5}$就是这个数值。
3. 我们需要$\frac{1}{\sqrt{17}} e^{-\ell^2/68} < 10^{-6}$，也就是$\ell > 29.04$。有了$\ell = 30$，程序会给出$4.3 \cdot 10^{-7}$。
:::

::: solution exr:pfs-lean
差异不等于$0$乘以`sub_ne_zero`，然后和是一个多项式恒等式。

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring

example (x y z : ℝ) (hxy : x ≠ y) (hxz : x ≠ z) (hyz : y ≠ z) :
    1 / ((x - y) * (x - z)) + 1 / ((y - x) * (y - z))
      + 1 / ((z - x) * (z - y)) = 0 := by
  have h1 := sub_ne_zero.mpr hxy
  have h2 := sub_ne_zero.mpr hxz
  have h3 := sub_ne_zero.mpr hyz
  have h4 := sub_ne_zero.mpr hxy.symm
  have h5 := sub_ne_zero.mpr hxz.symm
  have h6 := sub_ne_zero.mpr hyz.symm
  field_simp
  ring
```
:::
