---
title: 答案与解法
---

## 自我检测

::: answer chk:lcvx-examples
1. $g(x) = 2 f(x - 1)$，其中$f(x) = \frac12 |x|$。代入$x = y + 1$和@eq:lcvx-corner，以替换$\varphi(\cdot + 1)$，得$\int g \, \varphi'' \, dx = 2 \int f(y) \, \varphi''(y + 1) \, dy = 2 \varphi(1)$。
2. 不。它是半范数，但对每个常值函数它都等于$0$，对每个在$[-1, 1]$上恒为零的$C^1$函数也是如此。
3. $g' = 2 x$且$g'' = 2$。所以$q_0(g) = 1$，$q_1(g) = \max(1, 2) = 2$且$q_2(g) = \max(1, 2, 2) = 2$。
:::

::: answer chk:lcvx-seminorms
1. 是的：$|(x_1 + y_1) - (x_2 + y_2)| \le |x_1 - x_2| + |y_1 - y_2|$，且$p(c x) = |c| \, p(x)$。它不是范数，因为$p(1, 1) = 0$。集合$p < 1$是直线$x_2 = x_1 - 1$和$x_2 = x_1 + 1$之间的开带状区域，位于对角线两侧。它是凸的，但不是有界的。
2. $T$是线性的，且$p_k(T g) = \sup_{|x| \le k} |g(2 x)| = \sup_{|y| \le 2 k} |g(y)| = p_{2 k}(g)$。所以@eq:lcvx-bound成立，取$C = 1$和半范数$p_{2 k}$，由@prop:lcvx-continuity可知$T$连续。
3. 是。$\big| \int_0^5 g \, dx \big| \le 5 \sup_{0 \le x \le 5} |g(x)| \le 5 \, p_5(g)$，所以取$p_5$时$C = 5$成立。
:::

::: answer chk:lcvx-frechet
1. 对于$x = (1, 1, \ldots)$，$d(0, x) = \sum_{k \ge 1} 2^{-k} = 1$。对于$x = (0, 5, 0, \ldots)$，只有$k = 2$一项起作用，且$d(0, x) = 2^{-2} \min(1, 5) = \frac14$。
2. 不对。半范数$p_1$是连续的，所以收敛子列的第一坐标也会收敛，但这些坐标是$j \to \infty$。但对所有$j$都有$d(0, x_j) = \frac12$，所以该序列在度量下是有界的。这种$d$至多为$1$，因此在$d$中的有界性说明不了什么。
3. 是的。$p_k(g_j) = \sup_{|x| \le k} |x|/j = k/j \to 0$对每个$k$，所以$g_j \to 0$，尽管在$\mathbb{R}$上的收敛不是一致的。
:::

::: answer chk:lcvx-test-functions
1. $P_1(s) = s^2 (1 - 0) = s^2$，所以 $h'(t) = t^{-2} e^{-1/t}$。然后 $P_2(s) = s^2 (s^2 - 2 s) = s^4 - 2 s^3$。
2. 都不收敛。所有$\varphi_j$的支集都在$[-1, 1]$内，并且一致趋于$0$，所以唯一的可能极限是$0$，此时每一阶导数也必须一致趋于$0$。在第一个序列中，$\varphi_j' = \psi' \sin(j x)/j + \psi \cos(j x)$，且对所有$j$有$\varphi_j'(0) = \psi(0) = 1/e$。在第二个序列中，莱布尼茨法则给出$\varphi_j^{(5)}(0) = \sum_i \binom{5}{i} \psi^{(5 - i)}(0) \, j^{i - 5} \sin^{(i)}(0)$。项$i = 5$为$\psi(0) = 1/e$，而项$i = 1$和$i = 3$趋于$0$。因此，$5$阶导数不趋于$0$。
3. $\varphi(x) = \psi(2 x - 1) + \psi(2 x - 5)$。第一项为正，当且仅当$|2 x - 1| < 1$，即$0 < x < 1$；第二项为正，当且仅当$2 < x < 3$。
:::

::: answer chk:lcvx-distributions
1. 第一个不是线性的：$2 \varphi$给出$4 \varphi'(0)^2$。第二个是$\varphi(1) - \varphi(0) = \langle \delta_1 - \delta_0, \varphi \rangle$。它关于$|\cdot| \le 2 \, p_0(\varphi)$是线性的，因此是一个分布。
2. $[0, 1] \cup \{3\}$. 该分布在一个开集 $\mathbb{R} \setminus ([0, 1] \cup \{3\})$ 上恒为零。在 $[0, 1]$ 的某一点附近或在 $3$ 附近，一个满足 $\varphi > 0$ 且在该点处为 $\varphi \ge 0$ 的测试函数具有正值。
3. $0$。当$\varphi$为偶函数时，函数$\varphi(x)/x$是奇函数，所以@eq:lcvx-pv中的每一个对$|x| \ge \varepsilon$的积分都是$0$。
:::

::: answer chk:lcvx-derivatives
1. $\langle \delta'', \varphi \rangle = \varphi''(0)$. 然后 $\langle x \delta'', \varphi \rangle = (x \varphi)''(0) = \big( 2 \varphi'(x) + x \varphi''(x) \big) \big|_{x = 0} = 2 \varphi'(0) = - 2 \langle \delta', \varphi \rangle$. 所以 $x \delta'' = - 2 \delta'$.
2. $|x| = 2 \cdot \frac12 |x|$，所以由@prop:lcvx-heaviside得$|x|'' = 2 \delta$。
3. 两者都收敛于$0$。$\langle \cos(n x), \varphi \rangle = - \frac1n \int \sin(n x) \, \varphi'(x) \, dx$，其模不超过$\lVert \varphi' \rVert_1 / n$。接下来，$n \cos(n x) = (\sin(n x))'$，把@prop:lcvx-limits作用于$\varphi'$得到$\langle n \cos(n x), \varphi \rangle = - \int \sin(n x) \, \varphi'(x) \, dx \to 0$。
:::

::: answer chk:lcvx-fundamental
1. $\frac12 \operatorname{sign} x = H - \frac12$几乎处处成立，所以由@prop:lcvx-heaviside得其导数为$H' = \delta$。接下来，$(c H + d)' = c \, \delta$。因此$c H + d$是基本解，当且仅当对每个$d$都有$c = 1$。
2. 取$r^2 = x^2 + y^2$，则$\partial_x \log r = x/r^2$，且$\partial_x^2 \log r = (r^2 - 2 x^2)/r^4 = (y^2 - x^2)/r^4$。同样地，$\partial_y^2 \log r = (x^2 - y^2)/r^4$。两式之和为$0$。
3. $(H * f)(x) = \langle H, f(x - \cdot) \rangle = \int_0^\infty f(x - y) \, dy = \int_{-\infty}^x f(t) \, dt$。由微积分基本定理，其导数为$f(x)$，正如@prop:lcvx-solve结合$H' = \delta$所预言的那样。
:::

::: answer chk:lcvx-link-n5
1. $|e^z| = e^{\operatorname{Re} z}$，所以在$z = n$处，$p_n(e^z) = e^n$。接下来，$p_n(z^k) = n^k$。
2. 不在$H(\mathbb{C})$中：$p_2(z^k) = 2^k$无界。在$H(D)$中有界：每个$K_n$都是$D$的紧子集，所以存在$r_n < 1$使$K_n \subseteq \{ |z| \le r_n \}$，且$p_n(z^k) \le r_n^k \le 1$。
3. 是的，在$H(D)$中$z^k \to 0$，因为对每个$n$都有$p_n(z^k) \le r_n^k \to 0$。
:::

## 练习题

::: solution exr:lcvx-seminorm-examples
1. 半范数：它是两个线性泛函模的和。不是范数：$f(x) = x^2$给出$0$。
2. 一个半范数，而非范数：它对常值函数是 $0$。
3. 不是半范数：$|2 f(0)|^2 = 4 |f(0)|^2$，因此当$f(0) \ne 0$时，$p(2 f) \ne 2 p(f)$。
4. 是半范数，因为它是线性泛函的模。不是范数：$f(x) = x - \frac12$给出$0$。

所以有三个半范数，其中没有一个是范数。
:::

::: solution exr:lcvx-jump
函数$\{ g' \}$在每个有界区间上有界，因此局部可积。设$\varphi$是一个测试函数。在每个区间$[a_i, a_{i+1}]$上，对$g$的$C^1$延拓作分部积分，得到
$$ - \int_{a_i}^{a_{i+1}} g \, \varphi' \, dx = g(a_i +) \, \varphi(a_i) - g(a_{i+1} -) \, \varphi(a_{i+1}) + \int_{a_i}^{a_{i+1}} \{ g' \} \, \varphi \, dx , $$
其中$\pm \infty$处的边界项为$0$，因为$\varphi$具有紧支集。对$i = 0, \dots, k$求和得
$$ \langle g', \varphi \rangle = - \int g \, \varphi' \, dx = \int \{ g' \} \, \varphi \, dx + \sum_{i = 1}^k \big( g(a_i +) - g(a_i -) \big) \, \varphi(a_i) . $$
对于$g(x) = (x + 1) \mathbf{1}_{[0, 1]}(x)$，点是$0$和$1$，跳跃分别为$1 - 0 = 1$和$0 - 2 = -2$，且$\{ g' \} = \mathbf{1}_{(0, 1)}$。所以$g' = \mathbf{1}_{(0, 1)} + \delta_0 - 2 \delta_1$。
:::

::: solution exr:lcvx-max
$\max(x, 0)$连续，在$x \ne 0$处的逐点导数为$H$。由@exr:lcvx-jump知没有跳跃，所以其导数为$H$。再由@prop:lcvx-heaviside得二阶导数为$H' = \delta$，三阶导数为$\delta'$。
:::

::: solution exr:lcvx-delta-support
1. $\operatorname{supp} \delta_a = \{a\}$。若$\operatorname{supp} \varphi$不包含$a$，则$\langle \delta_a, \varphi \rangle = 0$。在$a$的每个邻域内，以$a$为中心、半径很小的隆起函数给出$\varphi(a) > 0$。接着，$\operatorname{supp} \delta' = \{0\}$。出于同样的理由，它在$0$之外为零。取在$0$附近等于$\chi = 1$、支集很小的截断函数，用$\varphi(x) = x \chi(x)$可得$\langle \delta', \varphi \rangle = - \varphi'(0) = -1$。最后，$\operatorname{supp} H = [0, \infty)$。$H$在$(-\infty, 0)$上为零。在每个与$(0, \infty)$相交的开集上，取满足$\varphi \ge 0$且$0$、支集包含于该开集并与$(0, \infty)$相交的检验函数，可得$\int H \varphi > 0$。
2. $\langle x \delta', \varphi \rangle = \langle \delta', x \varphi \rangle = - (x \varphi)'(0) = - \varphi(0)$，所以$x \delta' = - \delta$。函数$a(x) = x$在$\operatorname{supp} \delta' = \{0\}$上恒为零，但$a \delta' \ne 0$。
:::

::: solution exr:lcvx-pv-derivative
由@eq:lcvx-derivative和@eq:lcvx-pv得$\langle (\operatorname{pv} \frac1x)', \varphi \rangle = - \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \varphi'(x)/x \, dx$。对$[\varepsilon, \infty)$和$(-\infty, -\varepsilon]$分部积分得
$$ \int_{|x| \ge \varepsilon} \frac{\varphi'(x)}{x} \, dx = \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x^2} \, dx - \frac{\varphi(\varepsilon) + \varphi(-\varepsilon)}{\varepsilon} . $$
由泰勒公式，$|\varphi(\varepsilon) + \varphi(-\varepsilon) - 2 \varphi(0)| \le \varepsilon^2 \sup |\varphi''|$。所以在极限中，$\varphi(\varepsilon) + \varphi(-\varepsilon)$可换成$2 \varphi(0)$，这就得到了第一个公式。

对于第二部分，$\int_{|x| \ge \varepsilon} \varphi/x^2 \, dx = \int_\varepsilon^\infty (\varphi(x) + \varphi(-x))/x^2 \, dx$，且$2 \varphi(0)/\varepsilon = \int_\varepsilon^\infty 2 \varphi(0)/x^2 \, dx$。所以极限中的表达式为$\int_\varepsilon^\infty (\varphi(x) + \varphi(-x) - 2 \varphi(0))/x^2 \, dx$。被积函数在$0$附近不超过$\sup |\varphi''|$，在$x$很大时不超过$4 \sup |\varphi| / x^2$。所以它在$(0, \infty)$上可积，极限等于$(0, \infty)$上的积分。
:::

::: solution exr:lcvx-x-pv
$\langle x \operatorname{pv} \frac1x, \varphi \rangle = \langle \operatorname{pv} \frac1x, x \varphi \rangle = \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \varphi(x) \, dx = \int \varphi \, dx$。所以$x \operatorname{pv} \frac1x$是常值函数$1$。接下来，$\langle x \delta, \varphi \rangle = (x \varphi)(0) = 0$，所以$x \delta = 0$，且$x (\operatorname{pv} \frac1x + c \, \delta) = 1$。
:::

::: solution exr:lcvx-delta-prime-order
顺序至多为$1$，因为$|\langle \delta', \varphi \rangle| = |\varphi'(0)| \le p_1(\varphi)$。假设它等于$0$。那么对于$K = [-1, 1]$，存在一个$C$，满足$|\varphi'(0)| \le C \, p_0(\varphi)$对$\varphi \in \mathcal{D}_K$成立。取一个截断函数$\chi$，其支撑在$K$内，且在$\chi = 1$附近满足$0$，并令$\varphi_\lambda(x) = \chi(x) \sin(\lambda x)/\lambda$对$\lambda \ge 1$成立。则$p_0(\varphi_\lambda) \le \sup |\chi| / \lambda$，而$\varphi_\lambda'(0) = \chi(0) = 1$。因此$1 \le C \sup |\chi| / \lambda$对所有$\lambda$成立，这与事实不符。
:::

::: solution exr:lcvx-approx-identity
1. 作代换$x = \varepsilon y$得$\langle g_\varepsilon, \varphi \rangle = \int g(y) \, \varphi(\varepsilon y) \, dy$。当$\varepsilon \to 0$时，对每个$y$都有$\varphi(\varepsilon y) \to \varphi(0)$，且$|g(y) \varphi(\varepsilon y)| \le \sup |\varphi| \, |g(y)|$。由控制收敛定理，配对趋于$\varphi(0) \int g = \varphi(0)$。@fig:lcvx-delta中的高斯函数是$g_s$，其中$g(x) = e^{-x^2/2} / \sqrt{2 \pi}$，$\int g = 1$，$\varepsilon = s$。所以当$s \to 0$时，它们趋于$\delta$。
2. 设$M = \sup |\varphi''|$。泰勒公式给出$\varphi(x) = \varphi(0) + x \varphi'(0) + r(x)$，其中$|r(x)| \le M x^2 / 2$。所以
$$ \int_{-1/n}^0 \varphi \, dx - \int_0^{1/n} \varphi \, dx = - \frac{\varphi'(0)}{n^2} + R_n , \qquad |R_n| \le \frac{M}{3 n^3} . $$
乘以因子$n^2$后，配对趋于$- \varphi'(0) = \langle \delta', \varphi \rangle$。
:::

::: solution exr:lcvx-smooth-no-norm
假设范数$\lVert \cdot \rVert$给出了拓扑。恒等映射在两个方向上连续，且$q_0 \le q_1 \le \cdots$。由@prop:lcvx-continuity，存在$k$和$C$使$\lVert g \rVert \le C q_k(g)$，进而存在$C'$使$q_{k+1}(g) \le C' \lVert g \rVert$。所以$q_{k+1} \le C C' q_k$。对$g_j(x) = \sin(j x)$，$j \ge 2$，有$q_k(g_j) \le j^k$且$q_{k+1}(g_j) \ge \sup_{0 \le x \le 1} |g_j^{(k+1)}(x)| = j^{k+1}$，因为$|\sin|$和$|\cos|$在$[0, j]$上取值为$1$。所以$j^{k+1} \le C C' j^k$对所有$j$成立，这是不成立的。
:::

::: solution exr:lcvx-constant
固定$\theta \in C_c^\infty(\mathbb{R})$，满足$\int \theta = 1$。对测试函数$\varphi$，令$\eta = \varphi - (\int \varphi) \theta$，所以$\int \eta = 0$。令$\chi(x) = \int_{-\infty}^x \eta(t) \, dt$。则$\chi$光滑，且$\chi' = \eta$。若$\varphi$和$\theta$在$[-R, R]$之外为零，则$\chi(x) = 0$对$x < -R$成立，且$\chi(x) = \int \eta = 0$对$x > R$成立。所以$\chi$是测试函数，并且
$$ \langle u, \eta \rangle = \langle u, \chi' \rangle = - \langle u', \chi \rangle = 0 . $$
因此$\langle u, \varphi \rangle = \langle u, \theta \rangle \int \varphi \, dx$，且$u$是常值函数$c = \langle u, \theta \rangle$。
:::

::: solution exr:lcvx-smooth-complete
$q_k$是范数，因此该族是分离的，而@thm:lcvx-frechet-metric给出了一个度量。设$(g_j)$为柯西序列。由@thm:lcvx-frechet-metric的第3部分可知，$q_k(g_i - g_j) \to 0$对每个$k$成立。因此，对每个$m$，导数$g_j^{(m)}$在$[0, 1]$上构成一个一致柯西序列，并一致收敛到一个连续函数$G_m$。在
$$ g_j^{(m)}(x) = g_j^{(m)}(0) + \int_0^x g_j^{(m+1)}(t) \, dt $$
极限$j \to \infty$得到$G_m(x) = G_m(0) + \int_0^x G_{m+1}(t) \, dt$。因此$G_m$是$C^1$，带有$G_m' = G_{m+1}$。由归纳法得$G_0 \in C^\infty[0, 1]$和$G_0^{(m)} = G_m$。然后对每个$k$有$q_k(g_j - G_0) \to 0$，所以在度量中$g_j \to G_0$。
:::

::: solution exr:lcvx-density-c1
设 $g \in C^1_0(\mathbb{R})$。第一步，截断。取一个测试函数 $\chi$，满足 $0 \le \chi \le 1$，$\chi = 1$在 $[-1, 1]$上，且在 $[-2, 2]$中有支撑，令 $g_R(x) = \chi(x/R) g(x)$。差值 $g - g_R$在 $[-R, R]$上为零，且
$$ (g - g_R)' = (1 - \chi(x/R)) \, g' - \frac1R \chi'(x/R) \, g . $$
所以 $\sup |g - g_R| + \sup |(g - g_R)'| \le (2 + \sup |\chi'|) \big( \sup_{|x| \ge R} |g| + \sup_{|x| \ge R} |g'| \big)$，对于 $R \ge 1$，当 $R \to \infty$趋近于 $0$时。

第二步，一个光滑化函数。设$f = g_R$，一个$C^1$函数，具有紧支集。由@thm:lcvx-mollifier-density的第一部分可知，$f * \rho_\varepsilon$是光滑且具有紧支集的。分部积分得到$(f * \rho_\varepsilon)' = f * \rho_\varepsilon' = f' * \rho_\varepsilon$。由第一部分中关于连续函数$f$和$f'$且具有紧支集的结论，可知$f * \rho_\varepsilon \to f$和$f' * \rho_\varepsilon \to f'$在一致意义下成立。因此$f * \rho_\varepsilon \to g_R$在范数意义下成立，这两步共同构成了密度性。
:::

::: solution exr:lcvx-heat
设 $K_t(x) = (4 \pi t)^{-1/2} e^{-x^2/(4 t)}$ 对于 $t > 0$。则 $E \ge 0$ 和 $\int K_t \, dx = 1$，因此函数 $E$ 在 $[0, T] \times \mathbb{R}$ 上的积分是 $T$，且 $E$ 局部可积。直接计算得
$$ \partial_t K_t = \partial_x^2 K_t = \Big( \frac{x^2}{4 t^2} - \frac{1}{2 t} \Big) K_t . $$
设$\varphi$是定义在$\mathbb{R}^2$上的检验函数。由控制收敛定理，
$$ \langle (\partial_t - \partial_x^2) E, \varphi \rangle = - \int_0^\infty \!\! \int K_t \, (\partial_t \varphi + \partial_x^2 \varphi) \, dx \, dt = - \lim_{\varepsilon \to 0} \int_\varepsilon^\infty \!\! \int K_t \, (\partial_t \varphi + \partial_x^2 \varphi) \, dx \, dt . $$
对于$t \ge \varepsilon$，在$x$中的两次分部积分将$\partial_x^2$移至$K_t$，而在$t$中的一次分部积分在$t = \varepsilon$处产生一个边界项。由$K_t$的热方程可知，双重积分相互抵消，且
$$ \langle (\partial_t - \partial_x^2) E, \varphi \rangle = \lim_{\varepsilon \to 0} \int K_\varepsilon(x) \, \varphi(\varepsilon, x) \, dx . $$
这里 $|\varphi(\varepsilon, x) - \varphi(0, x)| \le \varepsilon \sup |\partial_t \varphi|$，且 $K_\varepsilon = g_s$与 $s = \sqrt{\varepsilon}$及 $g = K_1$，所以 @exr:lcvx-approx-identity给出 $\int K_\varepsilon(x) \, \varphi(0, x) \, dx \to \varphi(0, 0)$。因此 $(\partial_t - \partial_x^2) E = \delta$。
:::

::: solution exr:lcvx-x-power
若$j < k$，则$(x^k \varphi)^{(j)}$中每一项由莱布尼茨法则都有因子$x^{k - i}$含$i \le j < k$，因此$\langle x^k \delta^{(j)}, \varphi \rangle = (-1)^j (x^k \varphi)^{(j)}(0) = 0$。所以$u = \sum_{j < k} c_j \delta^{(j)}$有$x^k u = 0$。

反之，设 $x^k u = 0$。若 $\operatorname{supp} \varphi$不包含 $0$，则 $\varphi / x^k$是检验函数，且 $\langle u, \varphi \rangle = \langle x^k u, \varphi / x^k \rangle = 0$。因此 $\operatorname{supp} u \subseteq \{0\}$，并由 @prop:lcvx-point-support得 $u = \sum_{j \le m} c_j \delta^{(j)}$。对于 $j \ge k$，仅在 $x^k$上具有 $k$阶导数的项在 $0$处存活，且
$$ \langle x^k \delta^{(j)}, \varphi \rangle = (-1)^j \frac{j!}{(j - k)!} \varphi^{(j - k)}(0) , \qquad x^k \delta^{(j)} = (-1)^k \frac{j!}{(j - k)!} \delta^{(j - k)} . $$
因此$0 = x^k u = \sum_{j = k}^m (-1)^k \frac{j!}{(j - k)!} c_j \delta^{(j - k)}$。$\delta^{(i)}$线性无关：取在$0$附近等于$\chi = 1$的截断函数，当$l = i$时$\langle \delta^{(l)}, x^i \chi \rangle$为$(-1)^i i!$，否则为$0$。因此对$j \ge k$有$c_j = 0$。
:::

::: solution exr:lcvx-schwartz1950
设$I = (a, b)$和$K = [a, b]$，其长度为$|I| = b - a$。设$C$和$m$为@eq:lcvx-distribution-bound关于$K$的常数。对于在$I$上支撑的$\varphi$，有$\varphi^{(j)}(x) = \int_a^x \varphi^{(j+1)}$，因此$\sup |\varphi^{(j)}| \le \lVert \varphi^{(j+1)} \rVert_1 \le |I| \sup |\varphi^{(j+1)}|$。由归纳法知$\sup |\varphi^{(j)}| \le |I|^{m - j} \lVert \varphi^{(m+1)} \rVert_1$对$j \le m$成立，所以
$$ |\langle u, \varphi \rangle| \le C' \lVert \varphi^{(m+1)} \rVert_1 , \qquad C' = C \max(1, |I|)^m . $$
若$\varphi^{(m+1)} = 0$，则$\varphi$是具有紧支集的多项式，因此$\varphi = 0$。所以$\ell(\varphi^{(m+1)}) = \langle u, \varphi \rangle$是在$L^1(I)$的一个子空间上的良定义线性泛函，且满足$|\ell| \le C' \lVert \cdot \rVert_1$。由@thm:hahn-complex可知，它可延拓到$L^1(I)$，且保持相同的上界。在实空间$L^1(I)$中，该延拓的实部与虚部分别是有界的实线性泛函。由@thm:refl-l1-dual可知，它们分别由实$g_1, g_2 \in L^\infty(I)$给出，而$g = g_1 + i g_2$给出了该延拓在复函数上的形式，因为该泛函是复线性的。所以
$$ \langle u, \varphi \rangle = \int_I g \, \varphi^{(m+1)} \, dx . $$
在$g = 0$之外、$I$与$G_1(x) = \int_a^x g$之间，有一个连续函数。分部积分得到$\int g \, \varphi^{(m+1)} = - \int G_1 \varphi^{(m+2)}$。利用$N = m + 2$和$G = (-1)^{m+1} G_1$，可得$(-1)^N \int G \varphi^{(N)} \, dx$。因此，在$I$上成立$u = G^{(N)}$。
:::

::: solution exr:lcvx-malgrange1956
1. $\langle (D - \lambda)(H e^{\lambda x}), \varphi \rangle = - \int_0^\infty e^{\lambda x} \varphi' \, dx - \lambda \int_0^\infty e^{\lambda x} \varphi \, dx$。分部积分把第一项变为$\varphi(0) + \lambda \int_0^\infty e^{\lambda x} \varphi \, dx$，所以结果为$\varphi(0)$。
2. 由@exr:lcvx-jump，得$D(H y^{(j)}) = H y^{(j+1)} + y^{(j)}(0) \, \delta$。由于$y^{(j)}(0) = 0$对$j \le k - 2$成立，归纳法可得$D^j (H y) = H y^{(j)}$对$j \le k - 1$成立，并且$D^k (H y) = H y^{(k)} + \delta$。借助$a_k = 1$，得$P(D)(H y) = \sum_j a_j D^j (H y) = H \, P(D) y + \delta = \delta$。
3. 函数 $y = \sum_j e^{\lambda_j x} / P'(\lambda_j)$ 解决 $P(D) y = 0$ 和 $y^{(i)}(0) = \sum_j \lambda_j^i / P'(\lambda_j)$。对于次数不超过 $k - 1$ 的多项式 $Q$，拉格朗日公式为 $Q(z) = \sum_j Q(\lambda_j) \prod_{l \ne j} (z - \lambda_l)/(\lambda_j - \lambda_l)$ 和 $\prod_{l \ne j} (\lambda_j - \lambda_l) = P'(\lambda_j)$。因此，$Q$ 中 $z^{k-1}$ 的系数为 $\sum_j Q(\lambda_j) / P'(\lambda_j)$。对于 $Q = z^i$，其系数为 $0$（对应 $i \le k - 2$）和 $1$（对应 $i = k - 1$）。因此，$y$ 具有第二部分的初值，并且由解的唯一性可知，它是第二部分的 $y$。
4. $P(z) = z^2 + 1$的根是$\pm i$和$P'(z) = 2 z$。所以$y = e^{i x}/(2 i) - e^{-i x}/(2 i) = \sin x$，且$H(x) \sin x$是$D^2 + 1$的一个基本解。
:::

::: solution exr:lcvx-rates
1. 根据辛普森法则在双精度下的数值为：

| $n$ | $a_n$ | $a_n - 1/e$ | $n^2 (a_n - 1/e)$ |
| --- | --- | --- | --- |
| $10$ | $0.366649488831658$ | $-1.229952 \times 10^{-3}$ | $-0.122995$ |
| $100$ | $0.367867178155515$ | $-1.226302 \times 10^{-5}$ | $-0.122630$ |
| $1000$ | $0.367879318544925$ | $-1.226265 \times 10^{-7}$ | $-0.122627$ |

由于$\psi$是偶数，$\psi(x) = \psi(0) + \frac12 \psi''(0) x^2 + O(x^4)$，以及$a_n = \psi(0) + \psi''(0)/(6 n^2) + O(n^{-4})$。利用$\psi''(0) = -2/e$，常数为$-1/(3 e) = -0.122626$。$\log |a_n - 1/e|$相对于$\log n$在$n = 10$到$n = 1000$之间的斜率为$-2.0007$。

2. $\psi$是偶数，$\sin(n x)$是奇数，因此$\int \psi(x) \sin(n x) \, dx = 0$对每一个$n$成立。乘积$x \psi(x) \sin(n x)$是偶数，因此会产生非零检验值。利用梯形法则得到的数值为：

| $n$ | $b_n$ | $k_n$ |
| --- | --- | --- |
| $20$ | $2.4305 \times 10^{-3}$ | $3.41$ |
| $40$ | $2.2788 \times 10^{-4}$ | $4.84$ |
| $80$ | $7.9508 \times 10^{-6}$ | $5.64$ |
| $160$ | $1.5960 \times 10^{-7}$ | $9.04$ |
| $320$ | $-3.0335 \times 10^{-10}$ | $11.00$ |
| $640$ | $-1.4851 \times 10^{-13}$ | |

这里$k_n$将$b_n$与$b_{2n}$进行比较。由于$x \psi$是检验函数，对$j$进行分部积分可得$|b_n| \le n^{-j} \lVert (x \psi)^{(j)} \rVert_1$对每一个$j$成立。假设$k_n \le k$对所有$n = 20 \cdot 2^i$成立，则$|b_{2n}| \ge 2^{-k} |b_n|$，因此在这些$n$上$|b_n| \ge |b_{20}| \, (n/20)^{-k} = c \, n^{-k}$成立，且具有$c > 0$。当$n$很大时，这与具有$j = k + 1$的界相矛盾。所以$k_n$有界性不成立，且$b_n$比每个$n$的幂衰减得更快。这是光滑检验函数情况下@prop:lcvx-limits第一部分的衰减速度。
:::

::: solution exr:lcvx-lean
```lean
example {E : Type*} [AddCommGroup E] [Module ℝ E] (p : Seminorm ℝ E) (x y : E) :
    p (x + y) ≤ p x + p y :=
  map_add_le_add p x y

example {E : Type*} [AddCommGroup E] [Module ℝ E] (p : Seminorm ℝ E) : p 0 = 0 :=
  map_zero p
```
兰兰和本均使用 Mathlib 编译。引理 `map_add_le_add` 和 `map_zero` 对于每类将 $0$ 映射到 $0$ 的亚可加映射都成立，而 `Seminorm` 属于此类。
:::
