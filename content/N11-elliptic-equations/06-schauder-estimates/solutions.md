---
title: 答案与解法
---

## 检查题的答案

::: answer chk:esc-opening
1. $r g' = -1$不趋于$0$。拉普拉斯算子是$-\frac{4xy}{r^2}$。它有界，但在$0$处没有极限。
2. $u(x_1, x_2, x_3) = x_1 x_2 \sqrt{-\log r}$，其中$r^2 = x_1^2 + x_2^2$，在$x_3$轴附近。
3. 不是。在对角线$\eta$上大约为$\frac{1}{2s} = \frac{1}{2 |\log r|}$，对任何$\gamma > 0$它都不会至多为$C r^\gamma$。
4. $\partial_{11}(xy \, g) = 3xy \, \frac{g'}{r} + \frac{x^3 y}{r} \big( \frac{g'}{r} \big)'$。在轴上它是$0$。在对角线上，以及处处，它至多为$C s^{-1/2}$。所以它有界并趋于$0$。只有混合导数无界。
:::

::: answer chk:esc-spaces
1. 对于$m = 0$和$m = 1$，对所有$\gamma \le 1$成立；对于$m = 2$，对所有$\gamma \le \frac12$成立。$m$阶导数是$\frac52 - m$次齐次的。
2. 一个常数。它的所有导数都存在，且为$0$。
3. 设$v(x) = u(\lambda x)$在$G_{r/\lambda}$上，并用$\delta / \lambda$代替$\delta$。第一个不等式的每一项都乘上因子$\lambda$，第二个不等式的每一项都乘上$\lambda^2$。
4. 最后一步。对$\beta = \gamma$，上确界的指数$1 - \frac\beta\gamma$是$0$，所以这个界不会变小。
:::

::: answer chk:esc-campanato
1. 平均值为$0$，且$J = \frac{|p|^2}{n} \int_{B_r} |x|^2 \, dx = \frac{\omega_n}{n+2} |p|^2 r^{n+2}$。指数是$\gamma = 1$。
2. 若$r < \frac12 |y|$，则$\log |x|$在球上的梯度至多为$\frac{2}{|y|}$，所以$\big| \log|x| - \log|y| \big| \le 1$，且$J \le \omega_n r^n$。若$r \ge \frac12 |y|$，则$B_r(y) \subset B_{3r}(0)$，且$J \le (3r)^n J(\log|x|, B_1)$。
3. 一个常数。对$r \le R_0$，该条件给出$J \le M^2 R_0^{2(\gamma - 1)} r^{n+2}$。由指数为$1$的定理，$u$在球上是 Lipschitz 连续的，常数$C M R_0^{\gamma - 1}$，且$R_0 \to 0$。
4. 在尖点$U_r(x)$处测度太小，所以对一个坏函数来说$J$很小。在$\{ 0 < x_1 < 1, \ 0 < x_2 < x_1^m \}$中，函数$x_1^{-\epsilon}$在$0$处有$J \le C r^{m + 1 - 2\epsilon}$。对$m \ge 1 + 2\gamma + 2\epsilon$，这至多为$C r^{2 + 2\gamma}$，但该函数无界。
:::

::: answer chk:esc-decay
1. $\frac\pi4 r^4$和$\frac\pi6 r^6$。第一个能说明这一点，因为$n + 2 = 4$。
2. 对$\varphi \in H_0^1(B_R)$，常量场与$\nabla \varphi$的积分是$0$。所以$F$与$F$减去其均值给出同一个方程。
3. 是的。选取$\theta$，使$A \theta^a \le \frac1{10}$成立。于是$\varphi(\theta R) \le \frac15 \varphi(R)$，且$\varphi(\theta^k R) \le 5^{-k} \varphi(R)$。但$r$的幂可以小于$b$。
4. 是的，常数矩阵的反对称部分在弱形式中消失，因此可以将$A_0$替换为其对称部分。
:::

::: answer chk:esc-interior
1. @lem:esc-iteration需要$b < a$，而这里$a = n$，且$b = n - 2\delta$。
2. 在$w$式的方程中：导数$\partial_k$越过$a_{ij}(x_0)$。
3. $[D^2 u]_\gamma \le C [f]_\gamma$在$\mathbb{R}^n$上成立。该算子没有低阶项，因此这个估计对所有$R$成立。除以$R^{2+\gamma}$。
4. $u = 1$，或$u = x_1$，用于$L = -\Delta$。
:::

::: answer chk:esc-boundary
1. $\partial_n u$在平直部分不是$0$，我们也不知道它在那里的值。所以不能对它做反射。方程由其他项给出$\partial_{nn} u$。
2. 那些满足$i, j < n$的。
3. $\tilde b_k$。它们包含$\partial_{ij} \Psi_k$，其仅是有界的。
4. 在长度为 $\ell$ 的区间上存在 $\lVert u \rVert_{C^{2,\gamma}} \le C ( \lVert f \rVert_{C^{0,\gamma}} + \lVert G \rVert_{C^{2,\gamma}} )$。对于 $v = u - G$，我们有 $-v'' = h$ 与 $h = f + G''$。由罗尔定理可知 $v'$ 有一个零点，因此 $|v'| \le \ell \sup |h|$ 和 $|v| \le \ell^2 \sup |h|$。
:::

::: answer chk:esc-continuity
1. 在Neumann级数中，其部分和构成$X$中的柯西序列。
2. 不，它成立。$L_0$是有界的双射，且满足$\lVert x \rVert \le K \lVert L_0 x \rVert$。因此，$Y$中的柯西序列来自$X$中的柯西序列，并收敛。
3. 是的。取复值函数和$L_\tau u = -u'' - 20 \tau u$，让$\tau$在复平面上从$0$到$1$，绕点$\frac{\pi^2}{20}$一周。在这条路径上，每个$L_\tau$都有逆算子，且其范数是紧集上的连续函数。
4. $L_t$的最后一个系数是$(1 - t) \cdot 0 + tc$。
:::

::: answer chk:esc-bootstrap
1. $\Delta \log |x| = \frac{n-2}{|x|^2}$和$e^u = |x|^{-2}$。$|\nabla u| = \frac{2}{|x|}$的平方恰好当$n \ge 3$时可积。在$B_\varepsilon$外部做分部积分时，球面的贡献至多为$C \varepsilon^{n-1} \cdot \frac1\varepsilon \to 0$。
2. 在$u \ne 0$的地方，函数$f$是光滑的，所以$u$光滑。在$u$的零点附近，我们知道$u \in C^{1,\gamma}$，所以$f(u)$属于$C^{0,1/2}$；再由@exr:esc-strong可知，$u \in H^2$属于$C^{2,1/2}$类。阶梯到此为止。
3. 沿$e_n$方向的平移会把半球的点移出半球，而且$D_n^h w$在平直部分不等于$0$。
4. 六个：$C^{1,\gamma}$，$C^{3,\gamma}$，$C^{5,\gamma}$，$C^{7,\gamma}$，$C^{9,\gamma}$，$C^{11,\gamma}$。
:::

::: answer chk:esc-computing
1. $1$和$\frac12$。常数不改变振幅。
2. 当$r \to 0$时，振幅趋于一个正数。所以商趋于$1$，其对数趋于$0$。
3. $L_{t+d} = L_t - d (L_0 - L_1) = (I - dE) L_t$。取逆算子，并对$(I - dE)^{-1}$使用 Neumann 级数。
4. 除最后一步外，每一步的长度至少为$\frac{1}{2M}$。因此至多有$2M + 1$步。
:::

## 习题解答

::: solution exr:esc-root
对于$0 \le s \le t$，我们有$t^\gamma - s^\gamma \le (t - s)^\gamma$：取$\lambda = \frac st$，这就等于$1 \le \lambda^\gamma + (1 - \lambda)^\gamma$，它成立是因为$\lambda^\gamma \ge \lambda$。所以$\big| |x|^\gamma - |y|^\gamma \big| \le \big| |x| - |y| \big|^\gamma \le |x - y|^\gamma$。第一步取等需要$\lambda = 0$或$\lambda = 1$。因此，对$x \ne y$，商恰好为$1$，当且仅当其中一点是$0$。
:::

::: solution exr:esc-log
对所有$p < \infty$，$u' = \log |x| + 1$都在$L^p(-1, 1)$中。由 Hölder 不等式，$|u(x) - u(y)| \le \int_y^x |u'| \, dt \le |x - y|^{1 - 1/p} \lVert u' \rVert_{L^p}$。取$p = \frac{1}{1 - \gamma}$。但$\frac{u(x) - u(0)}{x} = \log |x|$无界，所以$u$不是 Lipschitz 连续的。
:::

::: solution exr:esc-composition
$|f(u(x)) - f(u(y))| \le [f]_\beta |u(x) - u(y)|^\beta \le [f]_\beta \, [u]_\gamma^\beta \, |x - y|^{\beta\gamma}$。对$[-1, 1]$上的$u = |x|^\gamma$和$f(s) = \min(|s|^\beta, 1)$，我们得到$f(u) = |x|^{\beta\gamma}$；由@exr:esc-root及其在$0$处的值可知，更大的指数不可能。
:::

::: solution exr:esc-not-dense
比较点$x > 0$和$0$：$[u - v]_\gamma \ge x^{-\gamma} \, |x^\gamma - (v(x) - v(0))| \ge 1 - x^{-\gamma} |v(x) - v(0)|$。由于$|v(x) - v(0)| \le x \sup |v'|$，当$x \to 0$时，右边趋于$1$。因此，$C^{0,\gamma}[-1, 1]$中以$u$为中心、半径为$1$的球内没有$C^1$类的函数，光滑函数不稠密。
:::

::: solution exr:esc-product-laplacian
$\Delta(Hg) = g \, \Delta H + 2 \nabla H \cdot \nabla g + H \, \Delta g$。这里$\Delta H = 0$。由于$\nabla g = g' \frac xr$，且由 Euler 齐次关系得$x \cdot \nabla H = mH$，第二项是$\frac{2m}{r} g' H$。第三项是$H \big( g'' + \frac{n-1}{r} g' \big)$。对平面中的$H = xy$，$n = m = 2$，且$n - 1 + 2m = 5$。

对$n \ge 2$，取$H = x_1 x_2$和$g = (-\log r)^{1/2}$，其中$r = |x|$。由@prop:esc-counterexample证明中的公式，$|g''| + \frac1r |g'| \le C r^{-2} s^{-1/2}$，其中$s = -\log r$。所以$\Delta(Hg)$在$0$处趋于$0$。在$\partial_{12}(Hg)$中，项$g$无界；其余各项都含$g'$或$g''$，且至多为$C s^{-1/2}$。
:::

::: solution exr:esc-no-solution
设$v$是这样的函数，且$\rho \le \frac14$。那么对所有$\varphi \in C_c^\infty(B_\rho)$，$\int v \, \Delta \varphi \, dx = -\int f \varphi \, dx$。由@prop:esc-counterexample，同样的等式对$u$成立。所以$\int (u - v) \, \Delta \varphi \, dx = 0$；由 Weyl 引理和@thm:plp-weyl，$u - v$在$B_\rho$内是调和的。于是$\partial_{12} u = \partial_{12} v + \partial_{12}(u - v)$在$0$附近有界。这与事实矛盾。
:::

::: solution exr:esc-interpolation-line
1. 设$x \in I$，并设$[p, p + \delta] \subset \bar I$包含$x$。由中值定理，其中存在$\xi$，使得$|u'(\xi)| = \frac1\delta |u(p + \delta) - u(p)| \le \frac2\delta M_0$。于是$|u'(x)| \le |u'(\xi)| + \delta M_2$。同样地，存在$\xi$，使得$|u''(\xi)| \le \frac2\delta M_1$，并且$|u''(x) - u''(\xi)| \le \delta^\gamma [u'']_\gamma$。
2. 把第一个不等式中的$\delta$换成$\frac\delta4$：$M_1 \le \frac8\delta M_0 + \frac\delta4 M_2$。然后第二个不等式给出$M_2 \le \frac{16}{\delta^2} M_0 + \frac12 M_2 + \delta^\gamma [u'']_\gamma$。把$\frac12 M_2$移到左边。
:::

::: solution exr:esc-liouville
缩放后的函数$v(y) = u(Ry)$满足同一方程，因为$A$是常数，且没有低阶项。所以@thm:esc-interior对$v$成立，常数与$R$无关；这就是@eq:esc-interior-scaled中$f = 0$的情形。取指数$\gamma \in (\beta, 1)$应用它：
$$ [D^2 u]_{\gamma; B_{R/2}} \le C R^{-2-\gamma} \sup_{B_R} |u| \le C K R^{-2-\gamma} (1 + R)^{2 + \beta} \to 0 \qquad (R \to \infty) . $$
所以$[D^2 u]_\gamma = 0$在$\mathbb{R}^n$上成立。二阶导数是常数，而$u$是次数至多为$2$的多项式。
:::

::: solution exr:esc-harmonic-decay
1. $\Delta(v^2) = 2 |\nabla v|^2 \ge 0$。次调和函数在以$0$为中心的球面上的平均值随半径增大而增大，在球上的平均值也是如此。
2. $s'(r) = \int 2 w \, \partial_r w \, d\theta = 2 r^{1-n} \int_{\partial B_r} w \, \partial_r w \, dS = 2 r^{1-n} \int_{B_r} |\nabla v|^2 \, dx$，因为$\operatorname{div}(w \nabla w) = |\nabla v|^2$。每个$\partial_i v$都是调和的。所以由第 1 部分，$q(r) = r^{-n} \int_{B_r} |\nabla v|^2 \, dx$递增，且$s'(r) = 2 r q(r)$。由于$s(0) = 0$，$\frac{s(r)}{r^2} = 2 \int_0^1 \tau \, q(\tau r) \, d\tau$递增。
3. 由平均值性质，$v(0)$是$v$在$B_r$上的平均值。所以
$$ J(v, B_r) = \int_0^r \rho^{n-1} s(\rho) \, d\rho = r^{n+2} \int_0^1 \tau^{n+1} \, \frac{s(\tau r)}{(\tau r)^2} \, d\tau , $$
且最后一个积分随$r$递增。只有当$q$为常数时它才保持不变。这时$|\nabla v|^2$在$B_r$上的所有平均值都相等，所以$\Delta |\nabla v|^2 = 2 |D^2 v|^2$等于$0$，而$v$是次数至多为$1$的多项式。
:::

::: solution exr:esc-uniqueness-needed
1. 函数$t u_1$具有数据$f = 0$和$G = 0$，但它们的范数无界。
2. 由@eq:esc-global，只需证明$\sup |u| \le C ( \lVert f \rVert + \lVert G \rVert )$。若不然，存在$u_j$，满足$\sup |u_j| = 1$，以及数据$f_j$、$G_j$，使它们的范数趋于$0$。由@eq:esc-global，$u_j$在$C^{2,\gamma}(\bar U)$中有界。由@prop:esc-compact，有一子列在$C^2(\bar U)$中收敛到函数$u$，满足$Lu = 0$，在$\partial U$上$u = 0$，且$\sup |u| = 1$。由@thm:esc-global，$u \in C^{2,\gamma}(\bar U)$。矛盾。
:::

::: solution exr:esc-dini
1. 由@thm:edq-interior，$u$在每个紧子集上属于$H^2$。函数$w = \partial_k u$在弱意义下满足$-\Delta w = -\operatorname{div}(-f e_k)$。由于$J(f e_k, B_R) \le \omega_n R^n \omega(R)^2$，对$k$求和后，由@lem:esc-comparison即得结论。
2. 令$r = \theta R$，除以$|B_r|$。则$h_1^2 \le C_1 \theta^2 h_0^2 + C \theta^{-n} \omega(R)^2$。取$\theta \le \frac12$，使$C_1 \theta^2 \le \frac14$。对每个$k$都同样成立。求和得$\sum_{k \ge m} h_k \le 2 h_m + C \sum_{k \ge m} \omega(\theta^k R)$。右边的和经过积分比较：$\omega(\theta^k R) \log \frac1\theta \le \int_{\theta^k R}^{\theta^{k-1} R} \frac{\omega(r)}{r} \, dr$。所以它收敛。
3. 设$K$在$B_1$中紧致，对每个$x_0 \in K$选同一个$R$。设$m_k(x_0)$为平均值。如@thm:esc-campanato的证明中那样，$|m_{k+1} - m_k| \le \theta^{-n/2} h_k$。数$h_0$在$K$上有界。由递推式$h_m \le 2^{-m} h_0 + C \sum_{j < m} 2^{j - m} \omega(\theta^j R)$，它一致趋于$0$。所以由第 2 部分，尾部$\sum_{k \ge m} h_k$在$K$上一致趋于$0$。每个$m_k$关于$x_0$连续，所以极限连续。由 Lebesgue 定理，它几乎处处等于$D^2 u$。所以$u$的二阶弱导数连续。经光滑化，$u \in C^2$。
:::

::: solution exr:esc-fredholm
由@thm:esc-solvability，$L + \sigma$是从$X = \{ u \in C^{2,\gamma}(\bar U) : u = 0 \text{ on } \partial U \}$到$Y$的双射，且$S \colon Y \to X$有界。

$S$在$Y$上是紧算子。设$f_j$在$Y$中有界。则$S f_j$在$C^{2,\gamma}(\bar U)$中有界，且存在一个子列在$C^2(\bar U)$中收敛。因此，对每个$p$，它在$W^{1,p}(U)$中收敛。对于$1 - \frac np \ge \gamma$，由@thm:esm-embedding可知它在$C^{0,\gamma}(\bar U)$中收敛。

*方程*。对于$u \in X$，$Lu = f$表示$(L + \sigma) u = f + \sigma u$，即$u - \sigma S u = S f$。反之，每一个满足此方程的$u \in Y$都属于$X$，因为$S$的值域在$X$中。所以齐次问题的解是$I - \sigma S$在$Y$上的核，且由@thm:fred-alternative可知其维数有限。

*二者择一*。如果核是$\{0\}$，则$I - \sigma S$是满射。因此，对每个$f \in Y$，$Lu = f$在$X$中恰好有一个解。对于边界值$G$，求解$L v = f - LG$且$v \in X$，再令$u = v + G$。如果核不是$\{0\}$，则对所有数据都失去唯一性。因此，两种情况恰好有一种成立。
:::

::: solution exr:esc-strong
固定$x_0 \in B_{3/4}$，并令$g = f + \sum_{i,j} (a_{ij} - a_{ij}(x_0)) \, \partial_{ij} u$。如同@thm:esc-interior的证明，$w = \partial_k u \in H^1(B_1)$满足$-\operatorname{div}(A_0 \nabla w) = -\operatorname{div}(-g e_k)$。对$u \in H^2$，两次分部积分都成立，可由逼近得到。在以$x_0$为心的球上
$$ J(g e_k, B_R) \le C R^{n + 2\gamma} [f]_\gamma^2 + C R^{2\gamma} \int_{B_R} |D^2 u|^2 \, dx . $$
这是@eq:esc-frozen-error，其中以$D^2 u$代替$\nabla u$。设$\varphi(r) = \int_{B_r} |D^2 u|^2 \, dx$和$\psi(r) = J(D^2 u, B_r)$，并设$K = \lVert D^2 u \rVert_{L^2(B_1)} + \lVert f \rVert_{C^{0,\gamma}}$。将@lem:esc-comparison的两个不等式对$k$求和。@thm:esc-divergence的证明中的第1、2、3步完全适用。它们给出$\varphi(r) \le C K^2 r^{n - 2\delta}$，进而说明$D^2 u$在$B_{3/4}$中有界且连续，再得到$\psi(r) \le C K^2 r^{n + 2\gamma}$对$x_0 \in B_{1/2}$成立。因此，$D^2 u$在$\bar B_{1/2}$上、$\gamma$为指数是赫尔德连续的。
:::

::: solution exr:esc-neumann
1. 对$\varphi \in C_c^\infty(B_R)$设$\varphi^*(x) = \varphi(x', x_n) + \varphi(x', -x_n)$。它在圆弧部分附近为零，所以是允许的，且$\int_{B_R} \nabla v \cdot \nabla \varphi \, dx = \int_{B_R^+} \nabla v \cdot \nabla \varphi^* \, dx = 0$。偶延拓属于$H^1(B_R)$，因此由@thm:plp-weyl可知它是调和的。
2. 现在$\partial_i v$在$i < n$时为偶函数，而$\partial_n v$为奇函数。所以$J(\partial_i v, B_r^+) = \frac12 J(\partial_i v, B_r)$，且$\int_{B_r^+} |\partial_n v|^2 \, dx = \frac12 J(\partial_n v, B_r)$。使用@lem:esc-decay研究$\nabla v$。
3. 设$k < n$和$w = \partial_k u$。对$\varphi$，它在圆弧部分附近为零，但在平直侧不为零，沿方向$e_k$分部积分，该方向平行于平直侧。于是得到$\int \nabla w \cdot \nabla \varphi \, dx = -\int f \, \partial_k \varphi \, dx$，因为在平直侧$\partial_n u = 0$。所以$w$满足弱诺伊曼条件，场的取值为$F = -f e_k$。在比较中，取$z$为$H^1(B_R^+)$中在圆弧部分迹为$0$的函数。由于$k < n$，仍可从$F$中减去$e_k$的常数倍。庞加莱不等式在此空间成立：将$z$通过反射延拓为$H_0^1(B_R)$中的函数。以$J'$代替$J_n$后，其余部分相同。远离平直侧的球无需改变，且$\partial_{nn} u = -f - \sum_{k<n} \partial_{kk} u$。
:::

::: solution exr:esc-potential
1. $\nabla \Phi(x) = -\frac{1}{n \omega_n} |x|^{-n} x$，所以$K(x) = -\frac{1}{n \omega_n} |x|^{-n} \big( \delta_{ij} - n \frac{x_i x_j}{|x|^2} \big)$。$\frac{x_i x_j}{|x|^2}$在球面上的平均值是$\frac{\delta_{ij}}{n}$。
2. $\partial_{ij} u(x) = \int \partial_i \Phi(x - y) \, \partial_j f(y) \, dy$。在$B_\varepsilon(x)$外部积分。这给出$\int_{|x - y| > \varepsilon} K(x - y) f(y) \, dy$和一个球面上的积分。后一项趋于$f(x)$乘以$\int_{\partial B_1} \partial_i \Phi \, \nu_j \, dS = -\frac{\delta_{ij}}{n}$。由第1部分，在每个球$B_R(x)$中可以以$f(y) - f(x)$代替$f(y)$，其中$R$足够大，于是$\varepsilon \to 0$成立，因为$|K(x - y)| \, |f(y) - f(x)| \le C |x - y|^{1-n}$。
3. 设$\rho = |x - x'|$和$H = [f]_\gamma$。最后一项的变化至多为$H \rho^\gamma$。在两个积分中，$B_{2\rho}(x)$上的部分至多为$C H \int_0^{3\rho} s^{-n + \gamma} s^{n-1} \, ds = C H \rho^\gamma$；这里需要$\gamma > 0$。在$x'$处的积分中，以$B_R(x)$代替$B_R(x')$。当$R \to \infty$时误差趋于$0$，因为在两球之差上$|K| \le C R^{-n}$，而该测度至多为$C \rho R^{n-1}$。在$B_{2\rho}(x)$外，两积分之差是
$$ \int_{2\rho < |x - y| < R} \big( K(x - y) - K(x' - y) \big) \big( f(y) - f(x') \big) \, dy + \big( f(x') - f(x) \big) \int_{2\rho < |x - y| < R} K(x - y) \, dy . $$
最后一个积分为$0$。在第一个积分中，含$K$的括号至多为$C \rho |x - y|^{-n-1}$，且$|f(y) - f(x')| \le C H |x - y|^\gamma$。因此它至多为$C H \rho \int_{2\rho}^\infty s^{\gamma - 2} \, ds = C H \rho^\gamma$；这里需要$\gamma < 1$。
:::

::: solution exr:esc-kellogg
1. 设$z = |z| e^{i\theta}$。由泊松公式，$u(z) = \frac{1}{2\pi} \int P(z, t) \, g(\theta + t) \, dt$，其中$P = \frac{1 - |z|^2}{|e^{i(\theta + t)} - z|^2}$。固定$\theta$时，$P$在$z$中的梯度对$|t| \le \pi$至多为$C (d + |t|)^{-2}$。$P$在$t$上的积分与$z$无关，所以可以减去$g(\theta)$：
$$ |\nabla u(z)| \le C [g]_\gamma \int_{-\pi}^\pi \frac{|t|^\gamma}{(d + |t|)^2} \, dt \le C [g]_\gamma \, d^{\gamma - 1} . $$
由柯西–黎曼方程，$|F'| = |\nabla u|$。
2. 设 $\rho = |z - z'|$。若 $\rho \ge \frac14$，将两个点与 $0$ 比较。若 $\rho < \frac14$，则将两个点沿 $\rho$ 移动向 $0$，或移至 $0$ 若它们更接近。在这样的路径上，$|F'|$ 的积分最多为 $C [g]_\gamma \int_0^\rho t^{\gamma - 1} \, dt = C [g]_\gamma \rho^\gamma$。新点到圆的距离为 $d \ge \rho$，彼此距离最多为 $3\rho$。在两点之间的线段上，$|F'| \le C [g]_\gamma \rho^{\gamma - 1}$。
3. 函数$\partial_\theta^2 u$是调和的，其边界值为$g''$。它是$F_2 = -z (z F')'$的实部，因为$\partial_\theta F = i z F'$。由第2部分，$F_2$在圆上具有指数为$\gamma$的赫尔德连续性。因此$(zF')' = -\frac{F_2}{z}$对$|z| \ge \frac12$具有这一性质。于是$zF'$在该处是利普希茨的，所以$F'' = \frac1z \big( (zF')' - F' \big)$是赫尔德连续的。$u$的二阶导数为$\pm \operatorname{Re} F''$和$-\operatorname{Im} F''$。
:::

::: solution exr:esc-gradient-exponent
1. 方程是$\frac1r (r A g')' = \frac{A g}{r^2}$。令$m_j = 1 + \frac j2$。$r^{j/2 - 1}$的系数给出$m_j ( m_j \alpha_j + m_{j-1} \alpha_{j-1} ) = \alpha_j + \alpha_{j-1}$，所以
$$ \alpha_j = \frac{1 - m_j m_{j-1}}{m_j^2 - 1} \, \alpha_{j-1} , \qquad \alpha_1 = -\frac25 , \quad \alpha_2 = \frac{4}{15} . $$
所以$\partial_1 u = g' \cos^2 \theta + \frac gr \sin^2 \theta = 1 - \frac25 r^{1/2} \big( 1 + \frac12 \cos^2 \theta \big) + \dots$。梯度具有与@thm:esc-divergence中一样的系数指数$\frac12$，且不会更大。
2. 级数的$60$项：

| $k$ | $2$ | $4$ | $6$ | $8$ | $10$ | $12$ |
| --- | --- | --- | --- | --- | --- | --- |
| 指数 | $0.324$ | $0.398$ | $0.445$ | $0.471$ | $0.485$ | $0.493$ |

极限是$\frac12$，但收敛很慢。级数的下一项只小$r^{1/2}$倍。因此尺度$2^{-k}$上的误差约为常数乘以$2^{-k/2}$，对$k = 4$则为$0.1$。从$k$到$k + 2$，误差几乎除以$2$。这比单个数值更能说明极限。
:::

::: solution exr:esc-lean-scales
设 $C = y_0 + \frac{B}{\sigma - \theta}$。则 $\theta C + B \le \sigma C$，由数学归纳法可得结论。

```lean
import Mathlib

theorem scales_decay {y : ℕ → ℝ} {θ σ B : ℝ} (hθ : 0 ≤ θ) (hσ : θ < σ)
    (hB : 0 ≤ B) (h₀ : 0 ≤ y 0) (h : ∀ k, y (k + 1) ≤ θ * y k + B * σ ^ k) (k : ℕ) :
    y k ≤ (y 0 + B / (σ - θ)) * σ ^ k := by
  have hd : 0 < σ - θ := sub_pos.mpr hσ
  have hs : 0 < σ := hθ.trans_lt hσ
  have hq : 0 ≤ B / (σ - θ) := div_nonneg hB hd.le
  have hC : θ * (y 0 + B / (σ - θ)) + B ≤ (y 0 + B / (σ - θ)) * σ := by
    have e : B / (σ - θ) * (σ - θ) = B := div_mul_cancel₀ B hd.ne'
    nlinarith [mul_nonneg h₀ hd.le]
  induction k with
  | zero => simpa using hq
  | succ k ih =>
    calc y (k + 1) ≤ θ * y k + B * σ ^ k := h k
      _ ≤ θ * ((y 0 + B / (σ - θ)) * σ ^ k) + B * σ ^ k := by gcongr
      _ = (θ * (y 0 + B / (σ - θ)) + B) * σ ^ k := by ring
      _ ≤ (y 0 + B / (σ - θ)) * σ * σ ^ k := by gcongr
      _ = (y 0 + B / (σ - θ)) * σ ^ (k + 1) := by ring
```
:::
