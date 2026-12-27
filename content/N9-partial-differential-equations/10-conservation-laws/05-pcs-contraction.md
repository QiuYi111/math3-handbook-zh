---
title: 收缩定理
---

是否存在唯一的熵解，且它是否依赖于数据的连续性？对于光滑解，可以相减两个方程。此处差值$u - v$不满足任何有用的方程。Kruzkov 的想法是利用$k$中的自由度：在$u$的不等式中，取$k$的一个值$v$，在$v$的不等式中，取$u$的一个值@kruzkov1970。

::: theorem thm:pcs-kruzkov (克鲁茨科夫收缩定理) {lean="none: Mathlib has no Kruzkov doubling of variables and no L1 contraction for conservation laws"}
设$f \in C^1(\mathbb{R})$，设$u$和$v$是@eq:pcs-law的熵解，初值分别为$g$和$h$。设$|u|, |v| \le B$几乎处处成立，设$M$为式@eq:pcs-speed-bound中的数。则对几乎每个$t > 0$和所有$a < b$，
$$ \int_a^b |u(x, t) - v(x, t)| \, dx \le \int_{a - Mt}^{b + Mt} |g(x) - h(x)| \, dx . $$ {#eq:pcs-contraction}
若$g - h$在$\mathbb{R}$上可积，则对几乎每一个$t > 0$
$$ \int_{-\infty}^\infty |u(x, t) - v(x, t)| \, dx \le \int_{-\infty}^\infty |g(x) - h(x)| \, dx . $$ {#eq:pcs-l1}
:::

因此，在时刻$t$，$[a, b]$上的解只依赖于一个锥的底面上的数据，这个锥的侧边速度为$M$。平均而言，两个解永远不会分开。

::: proof
第一步将变量加倍并证明。
$$ \iint \big( |u - v| \, \varphi_t + Q(u, v) \, \varphi_x \big) \, dx \, dt \ge 0 \qquad \text{for each test function } \varphi \ge 0 . $$ {#eq:pcs-doubled}
第2步中，检验函数几乎就是锥的指示函数。它表明，$|u - v|$在锥的各截面上的积分平均起来不会增长。第3步对几乎所有的时间对证明这一点。第4步让较早的时刻趋于$0$。

第一步：用其他变量表示$v = v(y, s)$。设$\zeta_\delta \ge 0$是定义在$\mathbb{R}$上的光滑偶函数，且满足$\int \zeta_\delta = 1$，在$[-\delta, \delta]$之外为$0$。我们使用
$$ \Psi(x, t, y, s) = \varphi(x, t) \, \zeta_\delta(x - y) \, \zeta_\delta(t - s) , $$
其中$\delta$足够小，使得$\Psi$的支集落在$t > 0$内，$s > 0$。固定$(y, s)$时，它是$(x, t)$的检验函数，我们在$u$的不等式中取$k = v(y, s)$。固定$(x, t)$时，它是$(y, s)$的检验函数，我们在$v$的不等式中取$k = u(x, t)$。把第一个不等式对$(y, s)$积分，把第二个不等式对$(x, t)$积分，再相加。被积函数有界、可测且紧支集，所以积分次序无关（@thm:fub-fubini）。由于$Q$是对称的，
$$ \iint \!\! \iint \Big( |u(x, t) - v(y, s)| \, (\Psi_t + \Psi_s) + Q\big( u(x, t), v(y, s) \big) (\Psi_x + \Psi_y) \Big) \, dx \, dt \, dy \, ds \ge 0 . $$
$\zeta_\delta$的导数很大，但在求和中相互抵消。在$\Psi_t + \Psi_s$中，只有$\varphi_t$取代了$\varphi$；在$\Psi_x + \Psi_y$中，只有$\varphi_x$。令$y = x - z$和$s = t - \tau$。对小$z, \tau$，设
$$ J(z, \tau) = \iint \Big( |u(x, t) - v(x - z, t - \tau)| \, \varphi_t + Q\big( u(x, t), v(x - z, t - \tau) \big) \, \varphi_x \Big) \, dx \, dt . $$
这个不等式说明$\iint J(z, \tau)\zeta_\delta(z)\zeta_\delta(\tau) \, dz \, d\tau \ge 0$：$J$在$|z|, |\tau| \le \delta$上的平均值$\ge 0$。若$J$在$(0, 0)$处连续，则$\delta \to 0$给出$J(0, 0) \ge 0$，这就是@eq:pcs-doubled。

函数$|u - k|$和$Q(u, k)$作为$k$的函数都满足利普希茨条件，常数分别为$1$和$M$。所以
$$ |J(z, \tau) - J(0, 0)| \le \big( \max |\varphi_t| + M \max |\varphi_x| \big) \iint_K |v(x - z, t - \tau) - v(x, t)| \, dx \, dt , $$
其中$K$是$\varphi$的支集。在$K$的一个有界邻域之外，可以把$v$替换成$0$。于是$v$在整个平面上可积，由平移在$L^1$中的连续性可知，当$(z, \tau) \to (0, 0)$时积分趋于$0$（@prop:lsp-translation）。

第2步。设$T > 0$和$a < b$，令$c = \frac{a + b}{2}$和$r = \frac{b - a}{2}$。设$\lambda_\delta \in C^1(\mathbb{R})$为非增函数，当自变量$\le 0$时取$1$，当自变量$\ge \delta$时取$0$。设$\chi \ge 0$是$C^1$函数，在$(0, T)$中具有紧支集，且
$$ \varphi(x, t) = \chi(t) \, \lambda_\delta(\rho) , \qquad \rho = |x - c| - r - M(T - t) . $$
在$x = c$附近，有$\rho < 0$和$\lambda_\delta = 1$，所以$\varphi$属于$C^1$类。它的偏导数为$\varphi_t = \chi'\lambda_\delta(\rho) + M\chi\lambda_\delta'(\rho)$和差一个符号的$\varphi_x = \chi\lambda_\delta'(\rho)$。由于$\lambda_\delta' \le 0$和$|Q(u, v)| \le M|u - v|$，
$$ |u - v| \, \varphi_t + Q(u, v) \, \varphi_x \le |u - v| \, \chi'(t) \, \lambda_\delta(\rho) + \chi \, |\lambda_\delta'(\rho)| \, \big( |Q(u, v)| - M|u - v| \big) \le |u - v| \, \chi'(t) \, \lambda_\delta(\rho) . $$
把它代入@eq:pcs-doubled，令$\delta \to 0$。由控制收敛定理，
$$ \int_0^T \chi'(t) \, m(t) \, dt \ge 0 , \qquad m(t) = \int_{a - M(T - t)}^{b + M(T - t)} |u(x, t) - v(x, t)| \, dx . $$ {#eq:pcs-slices}

第3步。$m$在$(0, T)$上有界可测，所以几乎每个点都是勒贝格点（@thm:ldiff-lebesgue-differentiation）。设$t_1 < t_2$是$m$的勒贝格点，$(0, T)$。我们取$\chi$，使$\chi'(t) = \zeta_\delta(t - t_1) - \zeta_\delta(t - t_2)$，且$\chi = 0$在$0$附近。这个$\chi$在$t_1$处由$0$升到$1$，再在$t_2$处回到$0$。由@eq:pcs-slices，$m$在权$\zeta_\delta(t - t_1)$下的平均值不小于在权$\zeta_\delta(t - t_2)$下的平均值。若取$\zeta_\delta(t) = \frac1\delta \zeta_1(\frac t\delta)$，则在长度为$2\delta$的区间上权重不超过$\frac C\delta$，且平均值分别趋于$m(t_1)$和$m(t_2)$。所以$m(t_1) \ge m(t_2)$。

第4步。令$t_1 \to 0$取遍$u$的勒贝格点，这些点位于@def:pcs-entropy-solution第2部分中$v$的零测集之外。由于
$$ m(t_1) \le \int_{a - MT}^{b + MT} \big( |u(x, t_1) - g| + |g - h| + |h - v(x, t_1)| \big) \, dx , $$
我们就得到$m(t) \le \int_{a - MT}^{b + MT} |g - h| \, dx$，对几乎所有$t < T$成立。$m(t)$中的区间包含$[a, b]$。因此对几乎所有$t$，$|u - v|$在$[a, b]$上的积分不超过这个数，对所有有理数$T > t$和所有有理数$a < b$都成立。令$T$减小到$t$，并用有理数逼近实数$a, b$。积分连续依赖于端点，于是@eq:pcs-contraction成立。对于@eq:pcs-l1，令$a \to -\infty$和$b \to \infty$。
:::

::: corollary cor:pcs-unique (唯一性与比较) {lean="none: needs Kruzkov's contraction theorem, which Mathlib does not have"}
设 $f \in C^1(\mathbb{R})$。

1. 对每个有界可测的$g$，问题@eq:pcs-law至多有一个熵解，差一个测度为$0$的集合。
2. 若$u$和$v$是具有数据$g$和$h$的熵解，且$g \le h$几乎处处成立，则$u \le v$几乎处处成立。特别地，$c \le g \le C$蕴含$c \le u \le C$。
:::

::: proof
第一部分是@eq:pcs-contraction加上$g = h$。第二部分回忆$u$和$v$是整数解，因此$\iint \big( (u - v)\varphi_t + (f(u) - f(v))\varphi_x \big) = 0$。我们将它加到@eq:pcs-doubled上，并除以$2$。然后将$|u - v|$替换为$(u - v)^+ = \max(u - v, 0)$，并将$Q(u, v)$替换为$f(u) - f(v)$，其中$u > v$和$0$在其他地方成立。其绝对值最多为$M(u - v)^+$，因此步骤2至4得出
$$ \int_a^b (u - v)^+(x, t) \, dx \le \int_{a - Mt}^{b + Mt} (g - h)^+ \, dx = 0 . $$ {#eq:pcs-comparison}
常数是熵解，这给出了最后的结论。
:::

这说明了良定问题（@def:pcl-well-posed）的什么？我们在几乎每个时刻用$\int |g - h| \, dx$度量数据，用$\int |u - v| \, dx$度量熵解。于是解至多有一个，且连续依赖于数据。剩下的是存在性。对于一致凸的$f$，下一节用公式给出存在性。对一般的$f \in C^1(\mathbb{R})$，存在性也成立。它用$\varepsilon \to 0$时的极限@eq:pcs-viscous-law来证明[@kruzkov1970；@dafermos2016，第6章]，但这里不用它。

::: check chk:pcs-contraction
1. 设$g = h$在$[-1, 1]$和$|u|, |v| \le 1$上，满足$f(u) = \frac12 u^2$。在$(x, t)$平面中，$u$与$v$相等的区域在哪里？
2. 在时间$t$处计算 Burgers 方程的$\int |u - v| \, dx$，若$u$和$v$初始为$1$，对应于$x < 0$和$x < d$，且在右侧为$0$。
3. 在哪个步骤中，证明使用了$u$对所有$k$都满足不等式，而不仅仅是对某个特定值？
:::
