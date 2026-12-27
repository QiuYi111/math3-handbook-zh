---
title: 答案与解法
---

## 自我检测

::: answer chk:spub-opening
1. $\lVert A u_a \rVert^2 = \int 16\pi^4 \xi^4 a^{-2} e^{-2\pi \xi^2/a^2} \, d\xi$和$\lVert u_a \rVert^2 = \int a^{-2} e^{-2\pi \xi^2/a^2} \, d\xi$。该比值是方差为$\sigma^2 = a^2/4\pi$的零均值正态分布四阶矩的$16\pi^4$倍，即$3\sigma^4 = 3a^4/16\pi^2$。所以该比值为$3\pi^2 a^4$，且它在$a$中无界。
2. 值域由满足$\hat u = 0$的$u \in L^2(\mathbb{R})$组成，几乎处处在$\{ 4\pi^2 \xi^2 \le 4\pi^2 \} = [-1, 1]$之外成立。变换$e^{-\pi \xi^2}$作用于$e^{-\pi x^2}$时，在$[-1, 1]$之外为正，因此$e^{-\pi x^2}$不在值域中。
:::

::: answer chk:spub-integrals
1. 这里$\mu_x = \sum_n |x_n|^2 \delta_n$，所以$D_f = \{ x : \sum_n n^4 |x_n|^2 < \infty \}$，并且$I(f) x = \sum_n n^2 x_n \delta_n$。
2. 若$|f| \le M$，则$\int |f|^2 \, d\mu_x \le M^2 \lVert x \rVert^2$，所以$D_f = \mathcal{H}$。对$n \ge M$，$f_n = f$，所以$I(f) = I(f_n)$是@prop:spbd-pvm-integral的有界积分。
:::

::: answer chk:spub-theorem
1. $\varphi(\sqrt 3) = (\sqrt 3 - i)^2 / 4 = (1 - \sqrt 3 i)/2 = e^{-i\pi/3}$。对$w = e^{i\theta}$，$\frac{1 + w}{1 - w} = \frac{e^{-i\theta/2} + e^{i\theta/2}}{e^{-i\theta/2} - e^{i\theta/2}} = \frac{2 \cos(\theta/2)}{-2i \sin(\theta/2)}$，所以$\psi(e^{i\theta}) = -\cot(\theta/2)$，它为实数。
2. $A$有界，且$\sigma(A) = \{ -1, 1 \}$、$\varphi(1) = (1 - i)/(1 + i) = -i$、$\varphi(-1) = i$。所以$F(\{ -i \})$是到$\ker(A - 1)$上的投影$\frac12 (I + A)$，$F(\{ i \}) = \frac12 (I - A)$，且$E(\{ 1 \}) = \frac12 (I + A)$、$E(\{ -1 \}) = \frac12 (I - A)$。
:::

::: answer chk:spub-multiplication
1. 由@ex:spub-multiplication-pvm和@eq:spub-unitary-invariance可知，$E_P(\Omega)$是乘子$\chi_\Omega(2\pi\xi)$，因此$E_P([0, 2\pi])$是乘子$\chi_{[0, 1]}(\xi)$。算子$e^{isP}$是乘子$e^{2\pi i s \xi}$；而$u(\cdot + s)$的变换是$e^{2\pi i s \xi} \hat u(\xi)$，所以$(e^{isP} u)(x) = u(x + s)$。
2. $E$的支集是$\{ 0 \}$，所以在每个$x$处，$\mu_x$的支集都包含在$\{ 0 \}$中。于是$\int \lambda^2 \, d\mu_x = 0$，所以$D(A) = \mathcal{H}$，且$A x = 0$。
:::

::: answer chk:spub-commuting
1. 由@lem:spub-image得$f(A) = \int t \, d(f_* E_A)(t)$，再由@thm:spub-spectral中的唯一性，$f(A)$的谱投影是$E_A(f^{-1}(\Omega))$。它们与所有$E_A(\Omega')$可交换，因为$E_A(\Omega_1) E_A(\Omega_2) = E_A(\Omega_1 \cap \Omega_2)$。
2. $e^{isA} = \int e^{is\lambda} \, dE_A$是投影$E_A(\Omega)$的线性组合的范数极限，因为$e^{is\lambda}$是简单函数的一致极限。$e^{itB}$也一样。这些投影彼此可交换，所以它们的极限也可交换。
:::

::: answer chk:spub-examples
1. 对$u \in L^1 \cap L^2(0, \infty)$，由富比尼定理得$e^{-tA_D^{+}} u(x) = \int_0^\infty p_t(x, y) u(y) \, dy$，其中
$$ p_t(x, y) = \frac2\pi \int_0^\infty e^{-tk^2} \sin kx \sin ky \, dk = \frac{1}{\sqrt{4\pi t}} \Big( e^{-(x - y)^2/4t} - e^{-(x + y)^2/4t} \Big) , $$
由连续性，该公式可推广到整个$L^2(0, \infty)$。它是直线热核减去其镜像，这就是镜像法。
2. $e^{-t\bar H} u = \sum_n e^{-2\pi(2n + 1)t} \langle e_n, u \rangle e_n$，范数为$e^{-2\pi t}$，并在$u = e_0$处取到。于是$e^{2\pi t} e^{-t\bar H} u = \langle e_0, u \rangle e_0 + \sum_{n \ge 1} e^{-4\pi n t} \langle e_n, u \rangle e_n$，它在范数意义下趋于$\langle e_0, u \rangle e_0$。
:::

::: answer chk:spub-compact-resolvent
1. 若$A$有界，且$R(z)$是紧算子，则$I = (z - A) R(z)$是紧算子。在无限维空间中，恒等算子不是紧算子，因为正交归一序列没有收敛子列。
2. 取$e_k = e^{2\pi i k x}$，则$e^{t\Delta_{\mathrm{per}}} u = \sum_{k \in \mathbb{Z}} e^{-4\pi^2 k^2 t} \langle e_k, u \rangle e_k$。当$t \to \infty$时，它在范数意义下趋于$\langle e_0, u \rangle e_0$，即常值函数$\int_0^1 u$。
:::

::: answer chk:spub-computing
1. $u_j = \frac12 (e^{2\pi i \cdot 3 x_j/L} + e^{-2\pi i \cdot 3 x_j/L})$的变换在$k = 3$和$k = N - 3$处非零，它们对应频率$\pm 3/L$，因为$3 < \frac N2$。该算法返回$e^{-36\pi^2 t/L^2} \cos(6\pi x_j/L)$，结果除了舍入误差外是精确的。
2. 在网格上，$e^{2\pi i j k/N}$和$e^{2\pi i j (k - N)/N}$取值相同，所以索引$k \ge \frac N2$对应频率$(k - N)/L$，这是最接近$0$的频率。对$u_j = \cos(2\pi x_j/L)$，变换只在$k = 1$和$k = N - 1$处非零。由于对每个$k$都有$k/L$，所以索引$N - 1$分得的系数为$f(4\pi^2 (N-1)^2/L^2)$；对热算子来说这实际上就是$0$，结果约为$\frac12 e^{-4\pi^2 t/L^2} e^{2\pi i x_j/L}$：它是复数，实部只有正确答案的一半。
:::

::: solution exr:spub-abs-momentum-domain
由@eq:spub-unitary-invariance和@ex:spub-multiplication-pvm，$|P| = \mathcal{F}^{-1} M_{2\pi|\xi|} \mathcal{F}$在$\{ u : \int |2\pi\xi|^2 |\hat u|^2 < \infty \} = D(P) = H^1(\mathbb{R})$上成立，且有$\lVert |P| u \rVert^2 = \int 4\pi^2 \xi^2 |\hat u|^2 = \lVert P u \rVert^2$。于是$|P|^2$和$P^2$在$H^2(\mathbb{R})$上都是乘子$4\pi^2 \xi^2$，由@prop:spub-laplacian可知它就是$-\frac{d^2}{dx^2}$。若$\hat u$在$(0, \infty)$和$u \ne 0$上为零，则$|P| u = -P u \ne P u$。

$|P|$不是局部算子。设$u \ne 0$光滑，支集在$(0, 1)$中，并设在$[0, 1]$外有$|P| u = 0$。于是$u$和$|P| u$有紧支集，所以$\hat u$和$g = 2\pi|\xi| \hat u$可延拓为整函数。在$(0, \infty)$上，$g = 2\pi \xi \hat u$；两个整函数若在一条半直线上相等，就处处相等，因此对所有$\xi$有$g(\xi) = 2\pi \xi \hat u(\xi)$。同理，对所有$\xi$有$g(\xi) = -2\pi \xi \hat u(\xi)$。于是$\xi \hat u = 0$、$\hat u = 0$且$u = 0$，矛盾。事实上，$|P| u$是$u'$的希尔伯特变换，对$x \notin [0, 1]$，分部积分得$|P| u(x) = -\frac1\pi \int u(y) (x - y)^{-2} \, dy$，当$u \ge 0$时它为负。
:::

::: solution exr:spub-zero-projection
由@prop:spub-laplacian得$f(-\Delta) = \mathcal{F}^{-1} M_{\chi_{\{0\}}(4\pi^2|\xi|^2)} \mathcal{F}$，而$\chi_{\{0\}}(4\pi^2|\xi|^2)$是零测集$\{ \xi = 0 \}$的示性函数，所以$f(-\Delta) = 0$。对$-\Delta_{\mathrm{per}}$，由@thm:spub-compact-resolvent得$f(-\Delta_{\mathrm{per}}) u = \sum_k \chi_{\{0\}}(4\pi^2 k^2) \langle e_k, u \rangle e_k = \langle e_0, u \rangle e_0 = \int_0^1 u$。由@prop:spub-spectrum-support的第2部分，$f(A) = E(\{0\})$是到$\ker A$上的投影。$-\Delta$的核是$\{0\}$，因为$-\Delta$没有特征值；$\Delta_{\mathrm{per}}$的核是常值函数。
:::

::: solution exr:spub-hermite-measure
由@prop:spub-spectrum-support的第2部分，$E(\{\lambda_n\}) e_n = e_n$，所以$\mu_{e_n} = \delta_{\lambda_n}$，且$\lambda_n = 2\pi(2n + 1)$。对$u = e_0 + 2 e_1$，有$\mu_u = \delta_{2\pi} + 4 \delta_{6\pi}$。所以$\lVert e^{-t\bar H} u \rVert^2 = \int e^{-2t\lambda} \, d\mu_u = e^{-4\pi t} + 4 e^{-12\pi t}$，且$\langle u, \bar H u \rangle = 2\pi + 24\pi = 26\pi$。由@lem:spub-image，对$\bar H^2 - 1$，$e_n$的测度是$\delta_{\lambda_n}$在$\lambda \mapsto \lambda^2 - 1$下的像，即原子$\delta_{4\pi^2 (2n + 1)^2 - 1}$。
:::

::: solution exr:spub-resolvent
设$g(\lambda) = (\lambda - z)^{-1}$在$\sigma(A)$上取值，在其余处有$g = 0$。$\sigma(A)$的补集在@prop:spub-spectrum-support下是$E$-零集，并且有$|g| \le d^{-1}$，其中$d = \operatorname{dist}(z, \sigma(A)) > 0$，所以$I(g)$有界。由@prop:spub-integral的第3部分，$(A - z) I(g) = I((\lambda - z) g) = I$且$I(g) (A - z) \subset I$，所以$I(g) = (A - z)^{-1}$，且$\lVert (A - z)^{-1} \rVert \le d^{-1}$。因为$\sigma(A)$是闭集，存在某个$\lambda_0 \in \sigma(A)$使$|\lambda_0 - z| = d$。对$\varepsilon > 0$，取$E((\lambda_0 - \varepsilon, \lambda_0 + \varepsilon))$值域中的单位向量$x$，它不为$0$，且有$\lVert I(g) x \rVert^2 = \int |g|^2 \, d\mu_x \ge (d + \varepsilon)^{-2}$。所以范数是$d^{-1}$。对非实数$z$，有$d \ge |\operatorname{Im} z|$，因为$\sigma(A) \subset \mathbb{R}$。
:::

::: solution exr:spub-integral-rules
对$x \in D_g$和博雷尔集$\Omega$，由@prop:spub-integral的第3部分与有界函数$\chi_\Omega$，得$E(\Omega) I(g) x = I(\chi_\Omega g) x$，所以由@eq:spub-unbounded-norm得$\mu_{I(g) x}(\Omega) = \lVert I(\chi_\Omega g) x \rVert^2 = \int_\Omega |g|^2 \, d\mu_x$。因此$I(g) x \in D_f$当且仅当$\int |f g|^2 \, d\mu_x < \infty$，且$D(I(f) I(g)) = D_g \cap D_{fg}$。对这样的$x$，由第3部分得$I(f_n) I(g) x = I(f_n g) x$，因为$f_n$有界；再由第3部分证明中同样的控制收敛，得$I(f_n g) x \to I(f g) x$。所以$I(f) I(g) \subset I(f g)$。

对加法，设$x \in D_f \cap D_g$和$\Omega_n = \{ |f| \le n, |g| \le n \}$。则$I(f \chi_{\Omega_n}) x + I(g \chi_{\Omega_n}) x = I((f + g) \chi_{\Omega_n}) x$，且由控制收敛，三项分别趋于$I(f) x$、$I(g) x$和$I(f + g) x$，因为由$|f + g|^2 \le 2|f|^2 + 2|g|^2$知$x$属于$D_{f + g}$。对内积，由@prop:spbd-pvm-integral得$\langle y, I(f_n) x \rangle = \int f_n \, d\mu_{y, x}$。$\mu_{y, x}$的全变差满足$|\mu_{y, x}|(\Omega) \le \mu_y(\Omega)^{1/2} \mu_x(\Omega)^{1/2}$，所以由柯西-施瓦茨不等式得$\int |f| \, d|\mu_{y, x}| \le \lVert y \rVert (\int |f|^2 \, d\mu_x)^{1/2}$；在两边应用控制收敛，得$\langle y, I(f) x \rangle = \int f \, d\mu_{y, x}$。

看例子，取$E(\Omega) = M_{\chi_\Omega}$作用在$L^2(\mathbb{R})$上，则$I(f) = M_f$。取$f(\lambda) = \lambda$和$g(\lambda) = 1/\lambda$，对$\lambda \ne 0$有$f(0) = g(0) = 1$、$f g = 1$和$I(f g) = I$，但$D(I(f) I(g)) = D_g = \{ u : \int |u|^2 / x^2 < \infty \} \ne L^2(\mathbb{R})$。取$g = -f$，则$I(f + g) = 0$在$L^2(\mathbb{R})$上成立，而$I(f) + I(g)$在$D_f \ne L^2(\mathbb{R})$上是$0$。
:::

::: solution exr:spub-spectrum-support
若$\lambda$不在支集中，则存在$\varepsilon > 0$使$E((\lambda - \varepsilon, \lambda + \varepsilon)) = 0$。令$g(t) = (\lambda - t)^{-1}$在$|t - \lambda| \ge \varepsilon$时成立，否则令$g = 0$，于是$|g| \le \varepsilon^{-1}$。由@prop:spub-integral的第3部分，$(\lambda - A) I(g) = I(\chi_{\{ |t - \lambda| \ge \varepsilon \}}) = I$且$I(g) (\lambda - A) \subset I$，所以$\lambda \in \rho(A)$。

若$\lambda$在支集中，令$x_n$为$E(\Omega_n)$的值域中的单位向量，其中$\Omega_n = (\lambda - \frac1n, \lambda + \frac1n)$。则$\mu_{x_n}$的支集在$\Omega_n$中，所以$x_n \in D(A)$且$\lVert (A - \lambda) x_n \rVert^2 = \int (t - \lambda)^2 \, d\mu_{x_n} \le n^{-2}$。若$\lambda \in \rho(A)$，则$1 = \lVert x_n \rVert \le \lVert R(\lambda) \rVert \, \lVert (\lambda - A) x_n \rVert \to 0$，但这是假的。所以$\sigma(A) = \operatorname{supp} E$。
:::

::: solution exr:spub-bounded-support
设$\operatorname{supp} E \subset [-r, r]$。其补集是可数个开$E$-零区间之并，所以每个$\mu_x$的支集都在$[-r, r]$中，从而$\int \lambda^2 \, d\mu_x \le r^2 \lVert x \rVert^2$、$D(A) = \mathcal{H}$和$\lVert A \rVert \le r$。反之，设$A$有界。自伴算子是闭的，所以$D(A)$是闭的且稠密，$D(A) = \mathcal{H}$；而且$\sigma(A)$被$\lVert A \rVert$控制。由@prop:spub-spectrum-support，$E$的支集是$\sigma(A)$。求范数时，设$r_0 = \max \{ |\lambda| : \lambda \in \operatorname{supp} E \}$，并在$\lambda_0$处取到。取$E((\lambda_0 - \varepsilon, \lambda_0 + \varepsilon))$值域中的单位向量$x$，则$\lVert A x \rVert \ge r_0 - \varepsilon$，所以$\lVert A \rVert = r_0$。

若$A$无界，则$\sigma(A)$无界，因此存在$\lambda_n \in \sigma(A)$满足$|\lambda_n| \to \infty$，且$\varphi(\lambda_n) \to 1$。点$\varphi(\lambda_n)$位于$\sigma(V)$中，由@thm:spub-spectral和@prop:spub-spectrum-support可知，且$\sigma(V)$是闭集，故$1 \in \sigma(V)$。它不是特征值，因为$1 - V$由@prop:sadj-cayley可知是单射。
:::

::: solution exr:spub-eigenvalue-sequence
设 $(A x)_n = \lambda_n x_n$ 在 $D(A) = \{ x : \sum_n \lambda_n^2 |x_n|^2 < \infty \}$ 上。它自伴（@ex:spub-diagonal），$A \delta_n = \lambda_n \delta_n$，且每个特征值只对应有限多个 $n$，因为 $|\lambda_n| \to \infty$。由 @thm:spub-compact-resolvent，$A$ 有紧预解式。它是无界的，因为 $\lVert A \delta_n \rVert = |\lambda_n| \to \infty$。取 $n_1 < n_2 < \cdots$ 满足 $|\lambda_{n_j}| \ge j$，令 $x_{n_j} = j^{-1/2} |\lambda_{n_j}|^{-1}$，其余取 $x_n = 0$。则 $\sum |x_n|^2 \le \sum j^{-3} < \infty$，而 $\sum \lambda_n^2 |x_n|^2 = \sum j^{-1} = \infty$，所以 $x \notin D(A)$。当 $\lambda_n = n$ 时，$A^{1/2}$ 乘以 $\sqrt n$，且 $x_n = n^{-6/5}$ 满足 $\sum n \cdot n^{-12/5} < \infty$ 和 $\sum n^2 \cdot n^{-12/5} = \infty$。
:::

::: solution exr:spub-gaussian-rn
由@thm:ftr-gaussian得$\hat u(\xi) = e^{-\pi|\xi|^2}$，由@prop:spub-laplacian得$\mu_u(\Omega) = \int \chi_\Omega(4\pi^2 |\xi|^2) e^{-2\pi|\xi|^2} \, d\xi$。在极坐标下（@thm:cvar-polar），这写为$|S^{n-1}| \int_0^\infty \chi_\Omega(4\pi^2 r^2) e^{-2\pi r^2} r^{n-1} \, dr$，作代换$r = \sqrt\lambda / 2\pi$、$dr = d\lambda / (4\pi \sqrt\lambda)$，得密度。质量为$\int e^{-2\pi|\xi|^2} \, d\xi = (\int e^{-2\pi t^2} \, dt)^n = 2^{-n/2}$。当$n = 1$时，$|S^0| = 2$，密度为$e^{-\lambda/2\pi}/(2\pi\sqrt\lambda)$。最后，$\int \lambda \, d\mu_u = \int 4\pi^2 |\xi|^2 e^{-2\pi|\xi|^2} \, d\xi = n \cdot 4\pi^2 \cdot \frac{1}{4\pi\sqrt 2} \cdot 2^{-(n-1)/2} = n \pi \, 2^{-n/2}$，而$\lVert \nabla u \rVert^2 = \sum_j \int 4\pi^2 x_j^2 e^{-2\pi|x|^2} \, dx$是同一个数。
:::

::: solution exr:spub-positive
若$\sigma(A) \subset [0, \infty)$，则每个$\mu_x$由$[0, \infty)$承载，且对每个$x \in D(A)$有$\langle x, A x \rangle = \int \lambda \, d\mu_x \ge 0$。若$\sigma(A)$与$(-\infty, 0)$相交，则$E((-\infty, 0)) \ne 0$。又$(-\infty, 0)$是区间$[-n, -\frac1n]$的并，故存在$E([-b, -a]) \ne 0$满足$0 < a < b$。其值域中的单位向量$x$属于$D(A)$，且$\langle x, A x \rangle \le -a < 0$。

设$A \ge 0$且$B = \int \sqrt\lambda \, dE$，其中对$\lambda < 0$有$\sqrt\lambda = 0$。它自伴且为正。由@prop:spub-integral的第4部分，由$\sqrt\lambda \le 1 + \lambda$在$[0, \infty)$上成立得$B^2 \subset A$，它满足$D(B^2) = D_{\sqrt\lambda} \cap D_\lambda = D_\lambda$；所以$B^2 = A$。若$C \ge 0$自伴且满足$C^2 = A$，令$q(t) = t^2$。对于$B$，由@lem:spub-image得$C^2 = \int t^2 \, dE_C = \int s \, d(q_* E_C)$，故由@thm:spub-spectral的唯一性得$q_* E_C = E$。由于$E_C$的谱在$[0, \infty)$上，而$q$在其上有博雷尔反函数$\sqrt{\cdot}$，所以$E_C = (\sqrt{\cdot})_* E$且$C = \int \sqrt s \, dE = B$。

由@exr:spub-abs-momentum-domain得：对$-\frac{d^2}{dx^2}$有$B = \mathcal{F}^{-1} M_{2\pi|\xi|} \mathcal{F} = |P|$，对$A = T^* T$且$x \in D(A)$时有$\lVert B x \rVert^2 = \langle x, A x \rangle = \langle T x, T x \rangle$。集合$D(A)$是$B$的核心，因为对$x \in D(B)$有$E([0, n]) x \to x$和$B E([0, n]) x = E([0, n]) B x \to B x$；由假设它也是$T$的核心。$B$和$T$的图范数在$D(A)$上相同，故闭包相同：$D(B) = D(T)$和$\lVert B x \rVert = \lVert T x \rVert$。
:::

::: solution exr:spub-joint-two
$A_1$与$A_2$的有界博雷尔函数可交换，因为每个都是谱投影的线性组合的范数极限，故$B_1 B_2 = B_2 B_1$。$B_k$自伴，范数至多为$1$，且$N^* N = B_1^2 + B_2^2 = N N^*$。由@thm:spbd-normal，$N = \int z \, dG(z)$，其中$G$是$\mathbb{C} = \mathbb{R}^2$上的投影值测度。于是$B_1 = \int \operatorname{Re} z \, dG$且$B_2 = \int \operatorname{Im} z \, dG$，所以由@lem:spub-image和@thm:spbd-spectral中的唯一性，边缘测度$(\operatorname{Re})_* G$和$(\operatorname{Im})_* G$分别是$E_{B_1}$和$E_{B_2}$。由@thm:spub-multiplication-form的证明，$E_{B_k} = h_* E_{A_k}$，它集中在$(-1, 1)$上。因此$G$在$(-1, 1)^2$的补集上至多为$E_{B_1}(\mathbb{R} \setminus (-1, 1)) + E_{B_2}(\mathbb{R} \setminus (-1, 1)) = 0$。令$H(z) = (\tilde h(\operatorname{Re} z), \tilde h(\operatorname{Im} z))$，$E = H_* G$。则$E$的第$k$个边缘是$\tilde h_* E_{B_k} = (\tilde h \circ h)_* E_{A_k} = E_{A_k}$，所以$E$是联合投影值测度。其唯一性同@thm:spub-joint的证明：因为$E(\Omega_1 \times \Omega_2) = E_{A_1}(\Omega_1) E_{A_2}(\Omega_2)$决定$E$在矩形上的值。
:::

::: solution exr:spub-heat-limit
$e^{-tA} = \int e^{-t\lambda} \, dE$，且由控制收敛定理$\lVert e^{-tA} x - E(\{0\}) x \rVert^2 = \int_{(0, \infty)} e^{-2t\lambda} \, d\mu_x \to 0$。由@prop:spub-spectrum-support的第2部分，$E(\{0\})$是到$\ker A$上的投影。由@exr:spub-resolvent的论证，在范数意义下$\lVert e^{-tA} - E(\{0\}) \rVert = \sup \{ e^{-t\lambda} : \lambda \in \sigma(A) \setminus \{0\} \} = e^{-t\delta}$，其中$\delta = \inf (\sigma(A) \setminus \{0\})$。它趋于$0$当且仅当$\delta > 0$，即$0$不是$\sigma(A)$的极限点。对$-\Delta$，核为$\{0\}$，所以$e^{t\Delta} u \to 0$，且$\lVert e^{t\Delta} \rVert = \sup_{\lambda \ge 0} e^{-t\lambda} = 1$。对高斯核，$\lVert e^{t\Delta} u \rVert^2 = \int e^{-2\pi(1 + 4\pi t)|\xi|^2} \, d\xi = (2 (1 + 4\pi t))^{-n/2}$，所以$\lVert e^{t\Delta} u \rVert$按$t^{-n/4}$的速度衰减。
:::

::: solution exr:spub-neumann
$\lVert J_+ u \rVert^2 = 2 \cdot \frac12 \int_0^\infty |u|^2$，且每个偶函数都是某个倍数的$J_+$，故$J_+$是从其定义域到偶函数上的酉算子。乘子$4\pi^2 \xi^2$是偶函数，所以$-\frac{d^2}{dx^2}$把$H^2(\mathbb{R})$中的偶函数映为偶函数，且它在这部分自伴，同$A_D^{+}$的情况。对偶函数$v \in H^2(\mathbb{R})$，$v'$连续且为奇函数，所以$v'(0) = 0$。反之，$u \in H^2(0, \infty)$满足$u'(0) = 0$的偶延拓在$0$处导数连续，且属于$H^2(\mathbb{R})$。所以$A_N$是$-u''$，其中$u'(0) = 0$。

对于偶函数$v = J_+ u$，$\hat v(\xi) = 2^{1/2} \int_0^\infty u(x) \cos(2\pi x \xi) \, dx$，帕兰切尔定理给出$\lVert u \rVert^2 = \lVert \hat v \rVert^2 = 4 \int_0^\infty |\int_0^\infty u \cos(2\pi x \xi) \, dx|^2 \, d\xi = \lVert C u \rVert^2$，其中$k = 2\pi\xi$。偶函数的变换是偶函数，且$L^2$中的每一个偶函数都是这样的变换，因此$C$是满射的。然后@eq:spub-unitary-invariance给出$A_N = C^{-1} M_{k^2} C$。热核是
$$ \frac2\pi \int_0^\infty e^{-tk^2} \cos kx \cos ky \, dk = \frac{1}{\sqrt{4\pi t}} \Big( e^{-(x - y)^2/4t} + e^{-(x + y)^2/4t} \Big) , $$
直线与它的镜像相加得到的核。它在$y \in (0, \infty)$上的积分为$1$：Neumann 边界条件下热量保留，Dirichlet 边界条件下热量经$0$流失。
:::

::: solution exr:spub-compact-resolvent-proof
设$g(\lambda) = (i - \lambda) \chi_{(-r, r)}(\lambda)$，其中 g 有界。由@prop:spub-integral的第3部分，$R(i) g(A) = I(\chi_{(-r, r)}) = E((-r, r))$。若$R(i)$是紧算子，则这个投影也是紧算子；紧投影的秩有限，因为它在像空间上是恒等算子。反之，若$E((-r, r))$秩有限，则$R(i) E((-r, r))$也秩有限，并且
$$ \lVert R(i) - R(i) E((-r, r)) \rVert = \sup_{|\lambda| \ge r} |i - \lambda|^{-1} \le (1 + r^2)^{-1/2} \to 0 $$
由@exr:spub-resolvent的论证可知，所以$R(i)$是有限秩算子的范数极限，因而是紧的。

现在证明定理。若$A$有紧预解式，则$E(\Omega_r)$的像与$\Omega_r = (-r, -r + 1] \cup [r - 1, r)$（$r = 1, 2, \dots$）的像有限维、两两正交、在$A$下不变且包含于$D(A)$，并且它们的和在$E((-r, r)) x \to x$时稠密。每个像空间上，$A$是自伴矩阵，有标准正交的特征向量基。合在一起构成完备标准正交序列；落在$(-r, r)$中的特征值（计重数）只有有限多个，所以$|\lambda_n| \to \infty$。反之，在条件2下，$E((-r, r))$是到由满足$|\lambda_n| < r$的$e_n$张成的子空间上的投影，该子空间有限维。
:::

::: solution exr:spub-nelson
对$u \in D$和小的$s$，$(e^{isA} u - u)/s - \partial_x u$一致趋于$0$，支撑集在固定紧集内，因此在$L^2(X)$中。故由生成元的定义及每条直线上的变换，$u \in D(A)$，其中$A u = -i \partial_x u$；对$B$同样成立。$D$中函数的导数在$D$中，且$\partial_x \partial_y u = \partial_y \partial_x u$，所以$D$不变，且在$D$上$A B u = B A u$。

设$p = (-1, -\frac12)$在第一叶上，且$q = (1, \frac12)$。因$(e^{isA} v)(p) = v(p + s e_x)$，$(e^{2iA} e^{iB} u)(p)$是$u$沿路径的值：从$p$出发，先向右走$2$，再向上走$1$。该路径在$x = 1 > 0$处穿过实轴，避开了割线，终点是第一叶上的$q$。而$(e^{iB} e^{2iA} u)(p)$对应的路径先向上走$1$，在$x = -1$处穿过割线，终点是第二叶上的$q$。在$p$附近的所有点也都如此。若$u$支集在$q$附近，且位于第一叶上，并且$u(q) \ne 0$，则第一个向量在$p$附近为$u(\cdot + (2, 1))$，第二个在该处为$0$，所以二者不同。若$A$和$B$强可交换，则由@chk:spub-commuting，$e^{2iA}$和$e^{iB}$可交换。但事实并非如此。
:::

::: solution exr:spub-stieltjes
1. 预解式恒等式在范数意义下给出 $\frac{d}{dz} (A - z)^{-1} = (A - z)^{-2}$，因此 $F_x$ 是全纯的。由于 $y = (A - z)^{-1} x$、$F_x(z) = \langle (A - z) y, y \rangle = \langle A y, y \rangle - \bar z \lVert y \rVert^2$ 和 $\langle A y, y \rangle$ 为实数，所以 $\operatorname{Im} F_x(z) = \operatorname{Im} z \lVert y \rVert^2$。因为 $\lVert (A - z) y \rVert^2 = \lVert (A - \operatorname{Re} z) y \rVert^2 + (\operatorname{Im} z)^2 \lVert y \rVert^2$，所以 $\lVert y \rVert \le \lVert x \rVert / \operatorname{Im} z$，从而得到该界。当 $x \in D(A)$、$-iy (A - iy)^{-1} x = x - (A - iy)^{-1} A x \to x$ 时，算子 $-iy (A - iy)^{-1}$ 的范数至多为 $1$，因此该极限对所有 $x$ 和 $-iy F_x(iy) \to \lVert x \rVert^2$ 成立。
2. 赫尔格洛茨表示为 $F_x(z) = a + b z + \int \big( (t - z)^{-1} - t (1 + t^2)^{-1} \big) \, d\nu(t)$，其中 $a$ 为实数，$b \ge 0$，且 $\int (1 + t^2)^{-1} \, d\nu < \infty$。估计 $|F_x(iy)| \le \lVert x \rVert^2 / y$ 推出 $b = 0$，结合第1部分可知 $\nu$ 有限，且 $F_x = \int (t - z)^{-1} \, d\mu_x$，其中 $\mu_x = \nu$ 的总质量为 $\lVert x \rVert^2$。现在 $\frac1\pi \operatorname{Im} F_x(\lambda + i\varepsilon) = \int \frac1\pi \frac{\varepsilon}{(t - \lambda)^2 + \varepsilon^2} \, d\mu_x(t)$。在 $[a, b]$ 上积分，并用富比尼定理得到 $\int P_\varepsilon \, d\mu_x$，其中 $P_\varepsilon(t) = \frac1\pi \big( \arctan \frac{b - t}{\varepsilon} - \arctan \frac{a - t}{\varepsilon} \big)$。这些函数属于 $[0, 1]$，在 $(a, b)$ 上趋于 $1$，在 $a$ 和 $b$ 处趋于 $\frac12$，在其余各处趋于 $0$，因此由控制收敛定理得到该公式。
3. 极化将$\langle y, (A - z)^{-1} x \rangle$转化为$\int (t - z)^{-1} \, d\mu_{y, x}$，其中复测度$\mu_{y, x}$由第2部分知由该函数决定，因此对$(y, x)$是半双线性的，且满足$|\mu_{y, x}(\Omega)| \le \lVert y \rVert \lVert x \rVert$。这定义了有界自伴算子$E(\Omega)$，满足$0 \le E(\Omega) \le I$和$E(\mathbb{R}) = I$。由预解式恒等式$(A - z)^{-1} (A - w)^{-1} = \big( (A - z)^{-1} - (A - w)^{-1} \big)/(z - w)$和部分分式得到$d\mu_{y, (A - w)^{-1} x} = (t - w)^{-1} \, d\mu_{y, x}$。因此$\langle y, E(\Omega) (A - w)^{-1} x \rangle = \int_\Omega (t - w)^{-1} \, d\mu_{y, x}$；又由@thm:sw-stone-weierstrass，函数$(t - w)^{-1}$在$C_0(\mathbb{R})$中张成稠密子集，所以$d\mu_{y, E(\Omega') x} = \chi_{\Omega'} \, d\mu_{y, x}$，即$E(\Omega) E(\Omega') = E(\Omega \cap \Omega')$。因此$E$是投影值测度，$(A - z)^{-1} = \int (t - z)^{-1} \, dE$，且$A$与$\int \lambda \, dE$的预解式相同，所以它们相等。

斯通公式可由同一个泊松核推出。由于$(\lambda - i\varepsilon - t)^{-1} - (\lambda + i\varepsilon - t)^{-1} = 2i\varepsilon / ((\lambda - t)^2 + \varepsilon^2)$，算子$\frac{1}{2\pi i} \int_a^b (R(\lambda - i\varepsilon) - R(\lambda + i\varepsilon)) \, d\lambda$等于$\int P_\varepsilon \, dE$，且$\lVert \int P_\varepsilon \, dE \, x - \int P \, dE \, x \rVert^2 = \int |P_\varepsilon - P|^2 \, d\mu_x \to 0$，其中$P = \chi_{(a, b)} + \frac12 \chi_{\{a, b\}}$。并且$\int P \, dE = \frac12 (E([a, b]) + E((a, b)))$。
:::

::: solution exr:spub-compute-density
测试`TestSpectralMeasureOfGaussian`在`examples/N12/functionalcalculus`中完成这个计算。由于$\pm k$给出相同的原子，且$\lambda_{k + 1/2} - \lambda_{k - 1/2} = 8\pi^2 k/L^2$，估计为$2 w_k L^2 / (8\pi^2 k) = |\hat u_k|^2 L / (4\pi^2 k)$，而$\lambda_k$处的公式为$e^{-2\pi \xi_k^2} / (2\pi \cdot 2\pi k/L)$，即将$e^{-2\pi \xi_k^2}$换为$|\hat u_k|^2$后的同一表达式。因此估计与$|\hat u_k|$一样好：当$k \le 40$时，相对误差约为$3 \times 10^{-15}$。当$k$较大时，权重很小，约为$e^{-2\pi \xi_k^2}$，其中$\xi_k = k/40$，而变换的舍入误差（绝对值约为$10^{-16}$）使相对误差增大：Go 测试日志在$k = 100$处记录到$3.1 \times 10^{-7}$。在$\lambda_{K + 1/2}$处的分布函数是用$r = (K + \frac12)/L$计算$\int_{-r}^{r} e^{-2\pi \xi^2} \, d\xi$的中点法则，其误差为$L^{-2}$阶，这里约为$10^{-4}$。在$\lambda$附近，原子之间的间距为$4\pi\sqrt\lambda / L$，当$\lambda > 1/\pi^2 \approx 0.1$时超过$0.1$，因此宽度为$0.1$的大多数区间不含原子或只含一个原子，直方图在$0$与密度的几倍之间跳动。
:::

::: solution exr:spub-lean-cayley
对于实数$t$，分子和分母的`normSq`都等于$t^2 + 1 > 0$，所以商的`normSq`为$1$，其范数是它的平方根。

```lean
import Mathlib

example (t : ℝ) : ‖((t : ℂ) - Complex.I) / ((t : ℂ) + Complex.I)‖ = 1 := by
  have h1 : Complex.normSq ((t : ℂ) - Complex.I) = t ^ 2 + 1 := by
    rw [Complex.normSq_apply]; simp; ring
  have h2 : Complex.normSq ((t : ℂ) + Complex.I) = t ^ 2 + 1 := by
    rw [Complex.normSq_apply]; simp; ring
  have hpos : (0 : ℝ) < t ^ 2 + 1 := by positivity
  have hsq : Complex.normSq (((t : ℂ) - Complex.I) / ((t : ℂ) + Complex.I)) = 1 := by
    rw [Complex.normSq_div, h1, h2]; field_simp
  rw [← Real.sqrt_one, ← hsq, Complex.norm_def]
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
