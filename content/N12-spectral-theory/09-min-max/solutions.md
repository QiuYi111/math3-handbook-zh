---
title: 答案与解法
---

## 自我检测

::: answer chk:mmax-opening
1. 设 $I_j = \int x^{2j} e^{-ax^2} \, dx$，则 $I_{j+1} = \frac{2j+1}{2a} I_j$。对于 $u = x e^{-ax^2/2}$，$\lVert u \rVert^2 = I_1$，$u' = (1 - a x^2) e^{-ax^2/2}$得 $\lVert u' \rVert^2 = I_0 - 2a I_1 + a^2 I_2 = \frac{3a}{2} I_1$，且 $\lVert x^2 u \rVert^2 = I_3 = \frac{15}{4a^2} I_1$。商的导数 $\frac32 - \frac{15}{2a^3}$在 $a^3 = 5$处为零，该处的值为 $\frac32 5^{1/3} + \frac34 5^{1/3} = \frac94 \cdot 5^{1/3} \approx 3.8475$。
2. 取兰兰的最佳偶试函数与本的最佳奇试函数的线性张成。这两个函数在$L^2$中正交，在$q$下也正交，因为$u_1' \overline{u_2'}$和$x^4 u_1 \overline{u_2}$都是奇函数。因此在这个张成空间上，商是$1.0817$和$3.8475$的加权平均，不超过$3.8475$；而将@eq:mmax-mu与$k = 2$结合可得$\mu_2 \le 3.85$。
:::

::: answer chk:mmax-principle
1. $\sigma(A) = [0, 1]$ 没有孤立点，因此 $\sigma_{ess}(A) = [0, 1]$ 和 $\Sigma = 0$。在 $0$ 以下没有特征值，因此根据 @thm:mmax-min-max 的第 2 部分，每一个 $\mu_k(A) = 0$。对于 $u \ne 0$，$q(u) = \int_0^1 x |u|^2 \, dx > 0$，因此在任何子空间上的上确界 $L \ne 0$ 为正，而下确界 $0$ 并未达到。
2. 具有紧预解式$\sigma_{ess}(A) = \emptyset$，所以$\Sigma = \infty$，每个$\mu_k$都是特征值，并由@thm:mmax-min-max得到$\mu_k \to \Sigma = \infty$。
:::

::: answer chk:mmax-consequences
1. $N(\lambda, A)$表示满足$\pi k < \sqrt\lambda$的$k \ge 1$的个数（其中$\lambda > 0$），而$0$对于$\lambda \le 0$成立。由于$\sqrt{100}/\pi \approx 3.18$，所以$N(100, A) = 3$。
2. 设$L \subset Q(A')$以$q'(u) < \lambda \lVert u \rVert^2$为$u \in L$，$u \ne 0$。则$L \subset Q(A)$且$q(u) \le q'(u) < \lambda \lVert u \rVert^2$。因此，在@lem:mmax-glazman中被计为$A'$的每一个子空间也被计为$A$，且$N(\lambda, A') \le N(\lambda, A)$。
:::

::: answer chk:mmax-bracketing
1. 每块的狄利克雷特征值为$\pi^2 k^2$、$k \ge 1$，相应的诺伊曼特征值为$\pi^2 k^2$、$k \ge 0$。因此$N_D(\lambda) = 2 \# \{ k \ge 1 : \pi^2 k^2 < \lambda \}$和$N_N(\lambda) = 2 \# \{ k \ge 0 : \pi^2 k^2 < \lambda \}$。对于$(0, 2)$，其特征值为$\pi^2 k^2 / 4$。在$\lambda = 50$处，$\lambda / \pi^2 \approx 5.07$处，故$N_D = 4$、$N(\lambda, -\Delta_{(0,2)}) = 4$（$k = 1, \ldots, 4$），诺伊曼计数为$(0, 2)$的个数是$5$（$k = 0, \ldots, 4$）且$N_N = 6$：$4 \le 4 \le 5 \le 6$。
2. 每个诺伊曼块的特征值为$0$，所以对每个$\lambda > 0$都有$N_N(\lambda) \ge m$。若要得到下界$\mu_1 \ge \lambda$，就需要$N(\lambda) = 0$，而$N(\lambda) \le N_N(\lambda)$永远给不出这一点。
:::

::: answer chk:mmax-ritz
1. $e^{-x^2/2}$和$x^2 e^{-x^2/2}$张成的空间与 Hermite 函数$g_0$和$g_2$相同，后者是特征值为$1$和$5$的特征向量。在正交归一基$g_0, g_2$下，压缩矩阵为$\operatorname{diag}(1, 5)$，因此 Ritz 值为$1$和$5$，两者均精确。
2. $e = \frac{1 + 3}{2} = 2$、$\lVert A u \rVert^2 = \frac{1 + 9}{2} = 5$以及公式给出$2 - \frac{1}{3} = \frac53 > 1 = \mu_1$。假设$\nu \le \inf(\sigma(A) \setminus \{ \mu_1 \}) = 3$不成立：$u$在$g_1$方向上有分量，而$\nu = 5$仅允许作用于偶函数上。
:::

::: answer chk:mmax-bound-states
1. 在支撑域重叠的情况下，交叉项$\langle \varphi_{R_j}, H \varphi_{R_k} \rangle$不消失，且可能为正。于是跨度上的商无法由单个函数的商来控制，这些函数甚至不必相互独立。
2. $c = 2$，所以$E(0.01) \approx -\frac{10^{-4}}{4} \cdot 4 = -10^{-4}$。由$k \tan k = \kappa$和$k^2 + \kappa^2 = 0.01$可得，精确值约为$-0.99 \cdot 10^{-4}$。
:::

::: answer chk:mmax-computing
1. 取$k = 3$时，@eq:mmax-quartic-lower给出$\mu_4 \ge \frac34 \cdot 7^{4/3} \approx 10.04 > 10$，所以至多有$\mu_1, \mu_2, \mu_3$低于$10$。
2. 当$n = 2$时，里茨向量为$g_0$，因为$g_1$是奇函数。于是$e = \frac54$，而$\lVert A g_0 \rVert^2 - e^2 = \frac72$，相比间隙$\nu - e \approx 2.00$残差很大，所以界为$1.25 - 1.75 = -0.50$。
:::

::: answer chk:mmax-link-n11
1. 对于$c \ge 0$、$a(u, u) \ge 0$和$\langle u, u \rangle_\rho \le \langle u, u \rangle_{\tilde \rho}$，所以带有$\rho$的商至少等于带有$\tilde \rho$的商，对每一个$u$都成立。取$E$的最大值，然后取$E$的最小值。
2. 具有紧预解式时，最小值可在前$k$个特征函数张成的空间上取到；在有限维子空间上，商在其紧单位球面上取到最大值。在@eq:mmax-mu中，当$\mu_k = \Sigma$时，下确界不一定能取到（@chk:mmax-principle）。
:::

::: solution exr:mmax-interval-trial
对于$u = x(1 - x) \in H_0^1(0, 1)$、$\lVert u' \rVert^2 = \int_0^1 (1 - 2x)^2 \, dx = \frac13$和$\lVert u \rVert^2 = \frac{1}{30}$，所以商为$10$。对于$u = \sin \pi x + b \sin 3\pi x$，两项在$L^2$中正交，而对于$q$，所以商为$\pi^2 \frac{1 + 9 b^2}{1 + b^2}$。两个函数均属于$Q(A)$，因此由@eq:mmax-mu及$k = 1$可知，它们的商至少为$\mu_1 = \pi^2$；第二个仅在$b = 0$时等于$\pi^2$。
:::

::: solution exr:mmax-two-dimensional
$L$是@eq:mmax-mu中满足$k = 2$的一个子空间，所以$\mu_2 \le \sup_L q(u)/\lVert u \rVert^2$。设$u = x(1 - x)$，$v = x(1 - x)(1 - 2x)$。关于$x = \frac12$，$u$是偶函数，$v$是奇函数，所以$\langle u, v \rangle = 0$，$\langle u', v' \rangle = 0$。由$t = x - \frac12$、$v = -2t(\frac14 - t^2)$和$\lVert v \rVert^2 = \frac{1}{210}$得$\lVert v' \rVert^2 = \frac15$，所以$v$的商为$42$。对于$w = \alpha u + \beta v$，
$$ \frac{q(w)}{\lVert w \rVert^2} = \frac{\frac13 |\alpha|^2 + \frac15 |\beta|^2}{\frac1{30} |\alpha|^2 + \frac1{210} |\beta|^2} $$
它是$10$和$42$的加权平均，最大值是$42$。所以$\mu_2 \le 42$，而$4\pi^2 \approx 39.48$。
:::

::: solution exr:mmax-intervals
对$u \in C_c^\infty(a, b)$，按$0$扩张后属于$C_c^\infty(c, d)$，且$u$和$u'$的$L^2$范数不变。两个空间都是$H^1$范数下的闭包，所以该扩张将$H_0^1(a, b)$等距映到$H_0^1(c, d)$，并保持$\lVert u' \rVert^2$不变。@cor:mmax-monotone的第2部分给出$\mu_k(c, d) \le \mu_k(a, b)$，即$\frac{\pi^2 k^2}{(d - c)^2} \le \frac{\pi^2 k^2}{(b - a)^2}$，这由$d - c \ge b - a$成立。
:::

::: solution exr:mmax-square-count
由@ex:qfrm-box，函数$2 \sin \pi j x \sin \pi k y$（$j, k \ge 1$）构成一组正交归一的特征函数，特征值为$\pi^2 (j^2 + k^2)$。所以$\operatorname{ran} E((-\infty, \lambda))$由满足$\pi^2(j^2 + k^2) < \lambda$的这些函数张成，而$N(\lambda)$数的是这些配对。对$\lambda = 100$，$j^2 + k^2 < 10.13$给出$(1,1), (1,2), (2,1), (2,2), (1,3), (3,1)$，所以$N(100) = 6$。对$\lambda = 200$，$j^2 + k^2 < 20.26$再计入$(2,3), (3,2), (1,4), (4,1), (3,3), (2,4), (4,2)$，所以$N(200) = 13$。值$\lambda / (4\pi)$分别为$7.96$和$15.92$。计数比预期低，差值的大小约为@eq:eei-weyl-two的边界项$\sqrt\lambda / \pi$。
:::

::: solution exr:mmax-core
1. $C$属于$H_0^1(0, 1)$，即狄利克雷拉普拉斯算子的形式域，且在该域上诺伊曼形式与狄利克雷形式相同。$C$是狄利克雷形式的核心，所以由狄利克雷拉普拉斯算子的@prop:mmax-core，右边是它的第$k$个特征值$\pi^2 k^2$，而$\mu_k(A) = \pi^2 (k - 1)^2$。
2. 证明在形式范数下用$C$中的元素逼近任意有限维空间$L \subset Q(A)$的一组正交基。对由$1$张成的$L$，这一点不成立。此时形式范数就是$H^1(0, 1)$范数。$C$在该范数下的闭包是$H_0^1(0, 1)$，其中元素连续且两端取值为$0$，所以$1$不是极限。因此$C$不是$A$的形式核心。
:::

::: solution exr:mmax-monotone
1. 设$C \subset Q(A)$是$q'$的形式核心，且$q \le q'$在$C$上成立。由关于$A'$的@prop:mmax-core，$\mu_k(A')$是所有$k$维子空间$L \subset C$上$\sup_L q'(u)/\lVert u \rVert^2$的下确界。每个这样的$L$都属于$Q(A)$，所以由@eq:mmax-mu得$\mu_k(A) \le \sup_L q(u) / \lVert u \rVert^2 \le \sup_L q'(u)/\lVert u \rVert^2$。再对$L$取下确界。若$A \le A'$，则取$C = Q(A')$。
2. 由@prop:qfrm-domain-inclusion，按$0$扩张是一个保持范数和形式的单射线性映射$Q_U \to Q_V$。它把每个$k$维子空间$L \subset Q_U$映成$Q_V$中的$k$维子空间，且商不变，所以$\mu_k(-\Delta_V) \le \sup_L q_U(u)/\lVert u \rVert^2$。再对$L$取下确界。
:::

::: solution exr:mmax-ritz
对$u = \sum_j c_j \varphi_j$，有$q(u) = \langle c, h c \rangle$和$\lVert u \rVert = |c|$。设$c^{(1)}, \ldots, c^{(k)}$是$h$对应于$\nu_1, \ldots, \nu_k$的标准正交特征向量，并设$M \subset L$是相应的$u$张成的空间。它的维数是$k$，且在其上$\langle c, h c \rangle \le \nu_k |c|^2$，所以@eq:mmax-mu给出$\mu_k(A) \le \nu_k$。对$L \subset L'$，把$L$的基扩充为$L'$的标准正交基。那么$h$是$L'$的矩阵$h'$的左上$n \times n$块。由@thm:man-courant-fischer，$\nu'_k$是$\mathbb{C}^{n'}$中所有$k$维子空间上$h'$的最大 Rayleigh 商的最小值。$\mathbb{C}^n \times \{ 0 \}$的子空间给出$h$的值，所以$\nu'_k \le \nu_k$。
:::

::: solution exr:mmax-hydrogen
1. 由@thm:cvar-polar，得$\int_{\mathbb{R}^3} f(|x|) \, dx = 4\pi \int_0^\infty r^2 f(r) \, dr$。因此$\lVert u_a \rVert^2 = 4\pi \int_0^\infty r^2 e^{-ar^2} \, dr = (\pi/a)^{3/2}$。由于$\nabla u_a = -a x u_a$，且每个坐标项贡献$\frac{1}{2a} \lVert u_a \rVert^2$，故$\lVert \nabla u_a \rVert^2 = a^2 \cdot \frac{3}{2a} \lVert u_a \rVert^2 = \frac{3a}{2} \lVert u_a \rVert^2$。最后$\int |u_a|^2 / |x| \, dx = 4\pi \int_0^\infty r e^{-ar^2} \, dr = 2\pi/a$。
2. 对于$u = e^{-b|x|}$，$\lVert u \rVert^2 = 4\pi \int_0^\infty r^2 e^{-2br} \, dr = \pi / b^3$，$|\nabla u| = b u$给出$\lVert \nabla u \rVert^2 = \pi / b$和$\int u^2 / |x| \, dx = 4\pi \int_0^\infty r e^{-2br} \, dr = \pi / b^2$。因此商为$b^2 - b$，最小值出现在$b = \frac12$，其值为$-\frac14$。对于$r > 0$，$\Delta u = u'' + \frac2r u' = (b^2 - \frac{2b}{r}) u$，所以$-\Delta u - u/|x| = (-b^2 + \frac{2b - 1}{r}) u = -\frac14 u$适用于$b = \frac12$。该函数具有有界梯度，因此也是在$\mathbb{R}^3$上的分布拉普拉斯，且属于$L^2$，因为$1/r^2$在$0$附近可积。所以$u \in H^2(\mathbb{R}^3) = D(H)$和$H u = -\frac14 u$。
:::

::: solution exr:mmax-triangle
1. $T \subset S$，因此适用@cor:mmax-monotone的第2部分。
2. 称该函数为 $w$。每一项在 $x = 0$ 上消失，$y = 0$，$x = 1$ 和 $y = 1$，以及 $w(x, x) = 0$，因此 $w$ 在 $\partial T$ 上消失，它位于 $y = 0$ 上，$x = 1$ 和 $y = x$。两项都满足 $-\Delta w = \pi^2 (j^2 + k^2) w$。该函数在 $\bar T$ 上光滑，并且在凸集 $T$ 的边界上消失，因此 $w \in Q_T$。分部积分对 $v \in C_c^\infty(T)$ 给出 $q_T(v, w) = \langle v, -\Delta w \rangle$，再由稠密性对 $v \in Q_T$ 得出，因此 @thm:qfrm-representation 的第 4 部分给出特征值为 $\pi^2(j^2 + k^2)$ 的 $w \in D(-\Delta_T)$。最小的是 $5\pi^2$，对于 $j = 2$，$k = 1$。
3. 对于$u \in C_c^\infty(T)$，其延拓$\tilde u$属于$C_c^\infty(S)$，因为$u$的支集远离对角线，且$\lVert \tilde u \rVert^2 = 2 \lVert u \rVert^2$，$q_S(\tilde u) = 2 q_T(u)$。由稠密性，该延拓将$Q_T$映为$Q_S$中的反对称函数，且商不变。按@ex:qfrm-box展开$\tilde u = \sum 2 c_{jk} \sin \pi j x \sin \pi k y$。反对称性给出$c_{kj} = -c_{jk}$，所以$c_{jj} = 0$，由@eq:mmax-form-measure得
$$ q_S(\tilde u) = \sum_{j, k} \pi^2 (j^2 + k^2) |c_{jk}|^2 \ge 5\pi^2 \sum_{j, k} |c_{jk}|^2 = 5\pi^2 \lVert \tilde u \rVert^2 . $$
因此$q_T(u) \ge 5\pi^2 \lVert u \rVert^2$对$Q_T$成立，且$\mu_1(-\Delta_T) \ge 5\pi^2$。结合第2部分，$\mu_1(-\Delta_T) = 5\pi^2$。
:::

::: solution exr:mmax-temple
由@prop:spub-integral，$\int t \, d\mu_u = e$和$\int t^2 \, d\mu_u = \lVert A u \rVert^2 = \delta^2 + e^2$。

1. $\int (t - \alpha)(t - \beta) \, d\mu_u = \delta^2 + e^2 - (\alpha + \beta) e + \alpha\beta = \delta^2 - (e - \alpha)(\beta - e)$。被积函数在$(\alpha, \beta)$外为$\ge 0$。若$\mu_u((\alpha, \beta)) = 0$，则积分为$\ge 0$，且$\delta^2 \ge (e - \alpha)(\beta - e)$。
2. 在$\sigma(A) \subset (-\infty, \alpha] \cup \{ \mu \} \cup [\beta, \infty)$上，$(t - \mu)(t - \beta)$和$(t - \mu)(t - \alpha)$都$\ge 0$。积分得$\delta^2 + e^2 - (\mu + \beta) e + \mu\beta \ge 0$，即$\mu(\beta - e) \ge \beta e - e^2 - \delta^2$，所以$\mu \ge e - \frac{\delta^2}{\beta - e}$。同理，$\mu (e - \alpha) \le e^2 + \delta^2 - \alpha e$，所以$\mu \le e + \frac{\delta^2}{e - \alpha}$。
3. 若$\alpha < \inf \sigma(A)$，则条件表示$\mu = \mu_1 = \inf \sigma(A)$和$\beta \le \inf(\sigma(A) \setminus \{ \mu_1 \})$，且$e > \alpha$总成立。取$\beta = \nu$时，左边的不等式为@eq:mmax-temple。
:::

::: solution exr:mmax-square-well
1. $\varphi_j$连续、分段光滑，并且在$(-1, 1)$外为零，所以$\varphi_j \in H^1(\mathbb{R}) = Q(H_\lambda)$。在$(-1, 1)$上，这些是特征值为$(j\pi/2)^2$的 Dirichlet 特征函数，在$L^2$中正交，对$\int u' \bar v'$也正交。对$u = \sum c_j \varphi_j$按$j$展开，满足$j\pi/2 < \sqrt\lambda$，若$u \ne 0$则$q(u) = \sum |c_j|^2 ((j\pi/2)^2 - \lambda) \lVert \varphi_j \rVert^2 < 0$，由@lem:mmax-glazman和水平$0$便得到这个界。
2. $H_\lambda$与$u(x) \mapsto u(-x)$可交换，因此每个特征空间包含一个偶函数或奇函数$u \in H^2 \subset C^1$。在$[-1, 1]$之外，$u'' = \kappa^2 u$和$u \in L^2$迫使$u = B e^{-\kappa |x|}$等于左侧的符号，所以$u'(1) = -\kappa u(1)$。在内部，$u'' = -(\lambda - \kappa^2) u$。若$\lambda - \kappa^2 \le 0$，则$(u^2)'' = 2u'^2 + 2 u u'' \ge 0$在$\mathbb{R}$上成立，$u^2$是凸的且趋于$0$，所以$u = 0$。因此$k^2 = \lambda - \kappa^2 \in (0, \lambda)$，且$u = \cos kx$或$u = \sin kx$在$(-1, 1)$上成立。在$1$处的条件是$-k \sin k = -\kappa \cos k$，即$k \tan k = \kappa$，或$k \cos k = -\kappa \sin k$，即$-k \cot k = \kappa$。
3. 在$(0, \sqrt\lambda)$上，$\kappa(k) = \sqrt{\lambda - k^2}$递减。$k \tan k$仅在区间$(m\pi, m\pi + \frac\pi2)$上为正且递增，从$0$到$\infty$，因此$k \tan k - \kappa(k)$在每个这样的区间内恰好有一个零点，且$m\pi < \sqrt\lambda$（在$k = \sqrt\lambda$，$\kappa = 0$）。同样地，$-k \cot k = \kappa$在每个$((m + \frac12)\pi, (m+1)\pi)$上也恰好有一个解，且$(m + \frac12)\pi < \sqrt\lambda$。两个方程不可能在同一个$k$上同时成立，因为$\tan^2 k = -1$是不可能的，所以每个解都是单重特征值。该计数是$j \ge 0$中满足$j\pi/2 < \sqrt\lambda$的数量：对于$\cos$为偶数$j = 2m$，对于$\sin$为奇数$j = 2m + 1$。第一部分找到了其中除一个之外的所有解。
:::

::: solution exr:mmax-weak-existence
如同@sec:mmax-bound-states，$V \in L^2$，所以$H_\lambda$在$H^2$上是自伴的，具有$\sigma_{ess} = [0, \infty)$，且在$H^1$上的形式为$\lVert u' \rVert^2 + \lambda \int V |u|^2$。对于$u = e^{-\varepsilon |x|}$，$\lVert u \rVert^2 = 1/\varepsilon$和$\lVert u' \rVert^2 = \varepsilon$，所以
$$ \frac{q_\lambda(u)}{\lVert u \rVert^2} = \varepsilon^2 + \lambda \varepsilon \, I(\varepsilon) , \qquad I(\varepsilon) = \int V e^{-2\varepsilon |x|} \, dx . $$
由于$|V e^{-2\varepsilon|x|}| \le |V|$，占优收敛（@thm:mct-dominated）得出$I(\varepsilon) \to -c$等于$\varepsilon \to 0$。固定$\lambda$，取$\varepsilon < \lambda c/2$足够小，使得$I(\varepsilon) < -c/2$成立。此时商为$< \varepsilon(\varepsilon - \lambda c/2) < 0$，所以$\mu_1(H_\lambda) < 0$是特征值（由@thm:mmax-min-max）。在$\varepsilon = \lambda c/2$条件下，商为$\frac{\lambda^2 c^2}{4} + \frac{\lambda^2 c}{2} I(\lambda c/2) = -\frac{\lambda^2 c^2}{4} + o(\lambda^2)$。
:::

::: solution exr:mmax-two-dimensions
1. $V$是有界的且具有紧支集，所以$V \in L^2(\mathbb{R}^2)$，并且@thm:essp-schrodinger在$n = 2$时适用。如同@sec:mmax-bound-states，该形式在$H^1(\mathbb{R}^2)$上为$\lVert \nabla u \rVert^2 + \lambda \int V |u|^2$。
2. $\varphi$是紧支的利普希茨连续函数，所以$\varphi \in H^1$，且$\nabla \varphi = -x / (|x|^2 \log R)$在$1 < |x| < R$上成立。所以$\lVert \nabla \varphi \rVert^2 = \int_1^R \frac{2\pi r}{r^2 \log^2 R} \, dr = \frac{2\pi}{\log R}$。由于$0 \le \varphi \le 1$的支集在半径为$R$的圆盘内，故$\lVert \varphi \rVert^2 \le \pi R^2$。
3. 在$V$的支集上$\varphi = 1$，所以$q(\varphi) = \frac{2\pi}{\log R} - \lambda c$。取$\log R = \frac{4\pi}{\lambda c}$时，$q(\varphi) = -\frac{\lambda c}{2}$，且$\mu_1(H) \le q(\varphi)/\lVert \varphi \rVert^2 \le -\frac{\lambda c}{2\pi R^2} = -\frac{\lambda c}{2\pi} e^{-8\pi/(\lambda c)}$。由于$\sigma_{ess}(H) = [0, \infty)$，这是一个负特征值。Simon [@simon1976] 表明，当$\lambda \to 0$时$\log(-E) \sim -4\pi/(\lambda c)$，所以指数$8\pi$不是最优的。选取$\log R = 2\pi(1 + \theta)/(\lambda c)$可给出对任意$\theta > 0$都成立的$E \le -\frac{\lambda c \theta}{\pi (1 + \theta)} e^{-4\pi(1 + \theta)/(\lambda c)}$。
4. 在二维情形，$\lVert \nabla u \rVert^2$在$u(x) \mapsto u(x/R)$下不变。取$u = e^{-\varepsilon |x|}$时，$\lVert \nabla u \rVert^2 = \frac\pi2$对每个$\varepsilon$成立，所以$q(u) \to \frac\pi2 - \lambda c$，仅当$\lambda c > \frac\pi2$时为负。对数使动能变小。
:::

::: solution exr:mmax-weyl-box
1. $R$的狄利克雷特征值是$\pi^2 (j^2/a^2 + k^2/b^2)$，具有$j, k \ge 1$，而诺伊曼特征值则相同，具有$j, k \ge 0$（@ex:qfrm-box，@prop:qfrm-neumann-box）。设$Z = \{ (x, y) : x, y > 0, \ x^2/a^2 + y^2/b^2 < \lambda/\pi^2 \}$，其面积为$\frac{ab}{4\pi} \lambda$。点$(j, k)$在$Z$内，且满足$j, k \ge 1$，它是$Z$内某个单位正方形的右上角，因此狄利克雷计数至多等于面积。以$(j, k)$、$j, k \ge 0$、$j^2/a^2 + k^2/b^2 < \lambda/\pi^2$为左下角的单位正方形覆盖了$Z$，因此诺伊曼计数至少等于面积。两个计数之差在于具有$j = 0$或$k = 0$的点，至多有$(a + b)\sqrt\lambda/\pi + 1$个。所以两者均为$\frac{ab}{4\pi}\lambda + O(\sqrt\lambda)$。
2. 设$U$由$m$个边长为$s$的$R_1, \ldots, R_m$方格组成，因此$|U| = m s^2$，且$W = U$。@thm:mmax-bracketing的第一部分给出$N_D(\lambda) \le N(\lambda, -\Delta_U)$，第二部分给出$N(\lambda, -\Delta_U) \le N_N(\lambda)$。由本题第一部分可知，$N_D$和$N_N$均为$m (\frac{s^2}{4\pi}\lambda + O(\sqrt\lambda)) = \frac{|U|}{4\pi}\lambda + O(\sqrt\lambda)$。除以$\lambda$。
3. 设$U_j^-$为位于$U$内部的闭网格方块的并集的内部，设$U_j^+$为与$\bar U$相接的闭网格方块的并集的内部。则$U_j^- \subset U \subset U_j^+$成立，且在$U \subset V$上具有域单调性形式$N(\lambda, -\Delta_U) \le N(\lambda, -\Delta_V)$，从而得到$N(\lambda, -\Delta_{U_j^-}) \le N(\lambda, -\Delta_U) \le N(\lambda, -\Delta_{U_j^+})$。由第2部分可知，$N(\lambda, -\Delta_U)/\lambda$的上下限介于$|U_j^-|/(4\pi)$与$|U_j^+|/(4\pi)$之间。一个与$\bar U$相接但不在$U$内的闭网格方块是连通的，包含$\bar U$的点及$U$补集的点，因此与$\partial U$相接。所以$|U_j^+| - |U_j^-| \to 0$成立，且两者均趋于$|U|$。
:::

::: solution exr:mmax-fischer1905
1. 写$\rho(u) = q(u)/\lVert u \rVert^2$。固定$y_1, \ldots, y_{k-1}$和一个维数为$k$的子空间$L \subset Q(A)$。条件$u \perp y_j$割出$L$的一个维数为$\ge 1$的子空间，因此右边的下确界至多为$\rho(u) \le \sup_L \rho$，对某个$u \in L$成立。对$L$取下确界，再对$y_j$取上确界得到“$\ge$”。对于“$\le$”，令$\varepsilon > 0$和$P = E((-\infty, \mu_k - \varepsilon))$。由@eq:mmax-counting-mu$\dim \operatorname{ran} P = N(\mu_k - \varepsilon, A) \le k - 1$，因此可选择$y_1, \ldots, y_{k-1}$张成$\operatorname{ran} P$。若$u \in Q(A)$与它们正交，则$\mu_u$被$[\mu_k - \varepsilon, \infty)$所携带，并且由@eq:mmax-form-measure$\rho(u) \ge \mu_k - \varepsilon$。令$\varepsilon \to 0$。
2. 第一个不等式成立，因为试验子空间的数量少于 @eq:mmax-mu 中的数量。对于第二个不等式，设 $L \subset Q(A)$ 的维数为 $k + m$。$m$ 条件 $u \perp z_j$ 切出一个维数至少为 $k$ 的子空间 $L$，其中任意一个维数为 $k$ 的子空间 $L'$ 都满足 $\sup_{L'} \rho \le \sup_L \rho$。因此有 $\mu_k(A; z_1, \ldots, z_m) \le \sup_L \rho$。对 $L$ 取下确界。
:::

::: solution exr:mmax-temple1928
1. 若$u = \alpha \varphi_1 + \beta \varphi_\nu$具有特征向量对应于$\mu_1$和$\nu$，则$\mu_u = |\alpha|^2 \delta_{\mu_1} + |\beta|^2 \delta_\nu$，在@thm:mmax-temple证明中的积分是$0$，且每一步均为等式。
2. 如果这样的测度存在，@thm:mmax-temple 的证明给出了不等式。其支撑来自 $[\mu_1, \infty)$，因此 $\mu_1 \le e$、$\mu_1 = e$ 将使其成为 $\delta_e$ 且结合 $s = e^2$。反之，设 $e - (s - e^2)/(\nu - e) \le \mu_1 < e$，设 $t = e + (s - e^2)/(e - \mu_1)$ 和 $p = (t - e)/(t - \mu_1) \in (0, 1)$。则 $p \delta_{\mu_1} + (1 - p) \delta_t$ 的均值为 $e$，方差为 $p(1 - p)(t - \mu_1)^2 = (t - e)(e - \mu_1) = s - e^2$，且 $t \ge \nu$ 是所假设的不等式。
3. 设$m$为庙值$e - (s - e^2)/(\nu - e)$，取第2部分的$t$和$p$与$\mu_1 = m$，得$t = \nu$。在$\mathbb{C}^2$上取$A = \operatorname{diag}(m, \nu)$和$u = (\sqrt p, \sqrt{1 - p})$。则有$\langle u, A u \rangle = e$、$\lVert A u \rVert^2 = s$、$\nu \le \inf(\sigma(A) \setminus \{ m \})$和$\mu_1 = m$。一个仅依赖于$e$、$s$和$\nu$的有效下界必须是$\le m$，因此它并不优于庙值。
:::

::: solution exr:mmax-compute-quartic
取$\nu = \frac34 \cdot 3^{4/3} \approx 3.2450615332$，`Quartic`给出$n = 2$和$1.071091654200$的界$1.25$和$-0.504$，以及$n = 4$的界$0.904398942895$，所以$n = 4$是有正下界的偶数$n$中最小的（而$n = 3$是所有中最小的）。这些界之间的差距在$n = 24$时为$1.5 \cdot 10^{-5}$，在$n = 26$时为$3.8 \cdot 10^{-6}$，这时两个界是$1.060362156663$和$1.060358352786$，所以$n = 26$是精确到$10^{-5}$一直一致的最小偶数$n$。在$n = 30$时差距为$6.1 \cdot 10^{-6}$：下界不是稳定递增的，而精确到$10^{-6}$的一致性首次出现在$n = 34$。

真正的 $\mu_2$ 仅改变 @eq:mmax-temple 的分母。从 $e$ 到下限的距离乘以 $(\nu - e)/(\mu_2 - e)$，其中对 $n = 4$ 来说是 $0.797$，对较大的 $n$ 来说是 $0.7975$。因此，下限在 $n = 4$ 处从 $0.9044$ 上升到 $0.9383$，在 $n = 24$ 处从 $1.0603468962$ 上升到 $1.0603499884$：误差的五分之一消失，数量级保持不变。决定精度的是残差，而不是 $\nu$。
:::

::: solution exr:mmax-lean-top
在$\mathbb{R}$上，`RCLike.re`是单位元，因此在完成`simp`之后，Mathlib中的陈述就变成了我们想要的陈述。

```lean
import Mathlib

open scoped RealInnerProductSpace

variable {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
  [FiniteDimensional ℝ E] [Nontrivial E]

/-- The largest Rayleigh quotient of a symmetric operator is an eigenvalue. -/
theorem iSup_rayleigh_hasEigenvalue (T : E →ₗ[ℝ] E) (hT : T.IsSymmetric) :
    Module.End.HasEigenvalue T (⨆ x : { x : E // x ≠ 0 }, ⟪T x, x⟫ / ‖(x : E)‖ ^ 2) := by
  simpa using hT.hasEigenvalue_iSup_of_finiteDimensional
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
