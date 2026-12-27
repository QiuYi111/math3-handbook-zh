---
title: 答案与解法
---

## 理解检验

::: answer chk:hlp-opening
1. $r(2) = r(4) = r(8) = 1$ 和 $r(3) = r(5) = r(6) = 2$。所以 $\lVert f \rVert_4^4 = 3 + 3 \cdot 4 = 15$。
2. $1 + 3 = 2 + 2$，所以 $r(4) = 3$。和不再确定这一对。
3. 在$x = 0$处，全部$N$项都是$1$，并且处处成立$|f_N| \le N$。这没有界，因为$\lVert f_N \rVert_\infty / \lVert f_N \rVert_2 = \sqrt N$。
:::

::: answer chk:hlp-khinchin
1. $|3r_1 + 4r_2|$取值为$7$和$1$，各占测度$\frac12$。积分是$4$，而$\frac{5}{\sqrt2} = 3.536$更小，这正符合$A_1 = \frac{1}{\sqrt2}$的要求。
2. 由@eq:hlp-fourth-moment，条件为$\sigma^4 = \sum a_j^4$，也就是$\sum_{i \ne j} a_i^2 a_j^2 = 0$。因此至多有一个$a_j$不等于$0$。
3. 不是。取$a_1 = \dots = a_N = 1$时，上确界是$N$，并且$\sigma = \sqrt N$。
:::

::: answer chk:hlp-decomposition
1. 仅在 $\Delta_j$ 中包含 $|\xi| = 2^j$，乘以因子 $\hat\psi(1) = 1$。在 $\Delta_1$ 和 $\Delta_2$ 中包含 $|\xi| = 3$。因子为 $\hat\psi(\frac32) = \hat\Phi(\frac32) = \frac12$ 和 $\hat\psi(\frac34) = 1 - \hat\Phi(\frac32) = \frac12$。
2. 符号的乘积在每一个$0$处为$\xi$，因为开集$2^{i-1} < |\xi| < 2^{i+1}$和$2^{j-1} < |\xi| < 2^{j+1}$互不相交。
3. $\Delta_j f(x) = 2^{-ijb} \Delta_0 f(2^j x)$，因为$|2^{-j} y|^{ib} = 2^{-ijb} |y|^{ib}$。在$x = 0$处，其模等于$c(b) = \int |y|^{ib} \psi(y) \, dy$的模。在代换$y = e^s$下，这（相差一个尺度）是可积函数$2 \psi(e^s) e^s$（关于变量$s$）的傅里叶变换，而该函数不恒等于$0$。所以对某些$b$，有$c(b) \ne 0$。对这个$b$，我们有$|f| \le 1$，但由$j \to -\infty$中的项，对每个$x$都有$Sf(x) = \infty$。因此对$p = \infty$，第 1 部分不成立。
:::

::: answer chk:hlp-sharp
1. $S_I = \frac12 (1 + i M_a H M_{-a})$。其符号是$\frac12 \big( 1 + i \cdot (-i) \operatorname{sgn}(\xi - a) \big)$；当$\xi > a$时它为$1$，当$\xi < a$时它为$0$。
2. 如果这些区间之外还剩下一块正测度的集合，那么把频率放在该集合上的函数使左边为$0$。如果这些区间几乎覆盖了整个$\mathbb{R}$，那么两边相等，且$C_2 = 1$。
3. 从$D_j$到$\Delta_j f + \Delta_{j+1} f$这一步。一个八度内有许多区间$[j, j+1)$，所以$f$的同一部分会在列表中出现多次。
:::

::: answer chk:hlp-vector-maximal
1. $|f_i| \le \sup_j |f_j|$ 对应每个 $i$，因此是 $Mf_i \le M(\sup_j |f_j|)$。对 $i$ 取上确界。
2. @eq:hmx-weighted-strong需要指数大于$1$。对$r = 1$只有弱型界。
3. $\sum_j \int (M 1_{E_j})^p \, dx \le C \, \big| \bigcup_j E_j \big|$.
:::

::: answer chk:hlp-g-function
1. 用$v = 4\pi s t$即可得到$\frac{4\pi^2 s^2}{16 \pi^2 s^2} \int_0^\infty v e^{-v} \, dv = \frac14$。
2. $f_\lambda$的扩张是$u(\lambda x, \lambda t)$。作代换$t \mapsto \frac t\lambda$，得到$g(f_\lambda)(x) = g(f)(\lambda x)$。
3. 这里 $u(x, t) = \frac2\pi \arctan \frac xt$ 和 $\partial_t u = - \frac2\pi \frac{x}{x^2 + t^2}$。所以 $g(\operatorname{sgn})(x)^2 = \frac{4}{\pi^2} \int_0^\infty \frac{x^2 \, t}{(x^2 + t^2)^2} \, dt = \frac{2}{\pi^2}$ 对于 $x \ne 0$。所以 $g(\operatorname{sgn}) = \frac{\sqrt2}{\pi}$ 对于 $x \ne 0$ 和 $g(\operatorname{sgn})(0) = 0$。
:::

::: answer chk:hlp-norms
1. $2\pi R \le C_1 R$。因此幂$R^{|\beta|}$是正确的，并且$C_1 \ge 2\pi$。
2. 由@eq:hlp-sign可知，在长度约为$2^{-j}$的区间上，这些部分有一个常数上界。因此，$\lVert \Delta_j f \rVert_2$的大小为$2^{-j/2}$，而@eq:hlp-sobolev-pieces中的级数恰好在$s < \frac12$时收敛。
3. 对于$s = \gamma$，我们只知道每一项$2^{2j\gamma} \lVert \Delta_j f \rVert_2^2$有界；但无穷多个有界项的和可能是$\infty$。
:::

::: answer chk:hlp-lacunary
1. 在@eq:hlp-difference中：$V_j - S_{2^j}$只看到一个八度，每个八度只属于一个$j$。对于$S_{3^j}$，它与$V_l$配合适用于$2^l \le 3^j < 2^{l+1}$：差值只看到$2^l \le |k| < 2^{l+1}$，且没有哪个八度包含两个$3$的幂。
2. 由于$\frac{(j+1)^2}{j^2} \to 1$，所以没有$q > 1$是这些商的下界。
3. 共轭函数和平方函数在$L^1(\mathbb{T})$上无界。对$p = 1$来说，界定@eq:hlp-lacunary不成立，因为$S_N$在$L^1(\mathbb{T})$上的范数是狄利克雷核的范数，而它趋于$\infty$。
:::

::: answer chk:hlp-computing
1. 对于常数，只有均值不是$0$。对于$(-1)^i$，只有$c_{n/2}$不是$0$，并且$\frac n2 = 2^{m-1}$。所以只有最后一部分$j = m - 1$不是$0$。
2. $(2^{-6})^{3/2} = 2^{-9}$，约为$0.002$。
3. 不是。满足$|f(x) - f(y)| \le C |x - y|^{3/2}$的函数，其导数为$0$，因而是常数。指数$\frac32$在这里说明$f'$属于$C^{0,1/2}$。
:::

## 练习题

::: solution exr:hlp-three-frequencies
频率$1$和$8$是$2$的幂，而$3$落在两个八度中，对应的因子是$\frac12$（@chk:hlp-decomposition）。所以
$$ \Delta_0 f = \cos 2\pi x , \quad \Delta_1 f = \Delta_2 f = \tfrac12 \cos 6\pi x , \quad \Delta_3 f = \cos 16\pi x , $$
并且当$j \ge 4$时，$\Delta_j f = 0$。平方和为$\cos^2 2\pi x + \frac12 \cos^2 6\pi x + \cos^2 16\pi x$。
:::

::: solution exr:hlp-low-symbol
由@eq:hlp-telescope取$j = 3$和$i \to -\infty$可得，它是$\hat\Phi(\frac\xi4)$，即$\Delta_{<3}$的符号。当$0 < |\xi| \le 4$时，它等于$1$；当$|\xi| \ge 8$时，它等于$0$。
:::

::: solution exr:hlp-khinchin-two
当$i \ne j$且$r_j^2 = 1$时，有$\int_0^1 r_i r_j \, dt = 0$。在$\int_0^1 |\sum a_j r_j|^2 \, dt = \sum_{i,j} a_i \overline{a_j} \int_0^1 r_i r_j \, dt$中，只剩下满足$i = j$的项$|a_j|^2$。
:::

::: solution exr:hlp-dilation
取$z = 2y$，得到$\Delta_j f_2(x) = \int f(2x - 2y) \, 2^{jn} \psi(2^j y) \, dy = \int f(2x - z) \, 2^{(j-1)n} \psi(2^{j-1} z) \, dz$。因此$\Delta_j f_2(x) = (\Delta_{j-1} f)(2x)$。$j$的平移不改变平方和，所以$S f_2(x) = (Sf)(2x)$。
:::

::: solution exr:hlp-fourth-moment
我们有$\int F^4 = \sum a_i a_j a_k a_l \int r_i r_j r_k r_l$。如果每个下标出现偶数次，积分是$1$；否则是$0$。如果四个下标都相等，这些项给出$\sum_j a_j^4$。如果有两对不同的下标，那么$i$等于另外三个下标中的一个。三种情况合起来给出$3 \sum_{i \ne k} a_i^2 a_k^2 = 3 \big( \sigma^4 - \sum_j a_j^4 \big)$。总和为@eq:hlp-fourth-moment。

对$F^2 = |F|^{2/3} |F|^{4/3}$以指数$\frac32$和$3$使用霍尔德不等式，得到
$$ \sigma^2 \le \Big( \int |F| \Big)^{2/3} \Big( \int F^4 \Big)^{1/3} \le \lVert F \rVert_1^{2/3} (3 \sigma^4)^{1/3} . $$
所以$\lVert F \rVert_1^{2/3} \ge 3^{-1/3} \sigma^{2/3}$，并且$\lVert F \rVert_1 \ge \frac{\sigma}{\sqrt3}$。
:::

::: solution exr:hlp-marcinkiewicz-zygmund
先取有限列表$f_1, \dots, f_N$。对每个$t$，函数$\sum_j r_j(t) \, Tf_j$是$T \big( \sum_j r_j(t) f_j \big)$，因为$T$是线性的。在点$y$处使用@eq:hlp-khinchin，取$a_j = Tf_j(y)$，先用托内利定理，再利用对每个$t$成立的$T$的界，再次用托内利定理，最后在点$x$处使用@eq:hlp-khinchin：
$$ A_p^p \int \Big( \sum_j |Tf_j|^2 \Big)^{p/2} d\nu \le \int_0^1 \Big\lVert T \Big( \sum_j r_j(t) f_j \Big) \Big\rVert_p^p \, dt \le M^p \int \! \int_0^1 \Big| \sum_j r_j(t) f_j \Big|^p dt \, d\mu \le M^p B_p^p \int \Big( \sum_j |f_j|^2 \Big)^{p/2} d\mu . $$
对有限列表，阶为$p$的根是@eq:hlp-marcinkiewicz-zygmund。对序列，令$N \to \infty$，并使用单调收敛。
:::

::: solution exr:hlp-dual-square
设$h$是简单函数，它在一个有限测度集外等于$0$，并设$\tilde\Delta_j = \Delta_{j-1} + \Delta_j + \Delta_{j+1}$。$\tilde\Delta_j$的符号在$\hat\psi(2^{-j}\xi) \ne 0$处等于$1$。由于$f, h \in L^2$，由普朗歇尔定理可得
$$ \int f \, \overline h \, dx = \sum_j \int \Delta_j f \, \overline{\tilde\Delta_j h} \, dx , \qquad \Big| \int f \, \overline h \, dx \Big| \le \int Sf \, \Big( \sum_j |\tilde\Delta_j h|^2 \Big)^{1/2} dx . $$
由$\ell^2$中的闵可夫斯基不等式可知，最后一个根至多为$3 Sh$。由霍尔德不等式和假设，右边至多为$3 \lVert Sf \rVert_{p'} \lVert Sh \rVert_p \le 3K \lVert Sf \rVert_{p'} \lVert h \rVert_p$。现在使用@lem:hip-converse。
:::

::: solution exr:hlp-gradient
我们有$|\nabla f| \le \sum_l |\partial_l f|$；由@eq:hlp-bernstein取$|\beta| = 1$可知，每个$\lVert \partial_l f \rVert_p$至多为$C R \lVert f \rVert_p$。

对另一个方向，设$\hat\theta(\xi) = \hat\psi(\frac\xi2) + \hat\psi(\xi) + \hat\psi(2\xi)$和$\hat\theta_l(\xi) = \frac{\xi_l}{2\pi i |\xi|^2} \hat\theta(\xi)$。这些函数是光滑的，因为$\hat\theta = 0$在$0$附近成立，而且它们有紧支集。所以$\theta_l$是施瓦茨函数。由于$\sum_l 2\pi i \xi_l \, \hat\theta_l(\xi) = \hat\theta(\xi)$在$\hat\psi$的支集上为$1$，对$j = 0$得到$\Delta_0 f = \sum_l \theta_l * \partial_l \Delta_0 f$。对一般的$j$，伸缩给出
$$ \Delta_j f = 2^{-j} \sum_{l=1}^n (\theta_l)_{2^{-j}} * \partial_l \Delta_j f , \qquad \lVert \Delta_j f \rVert_p \le 2^{-j} \sum_{l=1}^n \lVert \theta_l \rVert_1 \lVert \partial_l \Delta_j f \rVert_p . $$
:::

::: solution exr:hlp-sobolev-sup
设$\gamma = s - \frac n2 > 0$。@cor:hlp-embeddings第1部分的证明给出：对$j \ge 0$，$\lVert \Delta_{<0} f \rVert_\infty \le C \lVert f \rVert_2$和$\lVert \Delta_j f \rVert_\infty \le C 2^{-j\gamma} \lVert f \rVert_{H^s}$成立，并且这些界对$s$没有上界限制。它们的和至多为$C' \lVert f \rVert_{H^s}$；由@prop:hlp-decomposition可知，$f$几乎处处等于这些部分之和。
:::

::: solution exr:hlp-fs-small-p
*各部分。* 设$F \in L^1(\mathbb{R}^n)$，设$Q_1, Q_2, \dots$是$F$在高度$\alpha$处的停止立方体，其并集为$\Omega$。由@eq:hmx-stopping可知，$F$在$Q_k$上的均值属于$(\alpha, 2^n \alpha]$。所以$|\Omega| \le \frac1\alpha \lVert F \rVert_1$；由@eq:hmx-stopping-outside可知，$F \le \alpha$几乎处处在$\Omega$之外。设$g_j = f_j 1_{\Omega^c}$和$b_j = f_j 1_\Omega$。由于$Mf_j \le Mg_j + Mb_j$，由$\ell^r$中的闵可夫斯基不等式可知，只需对列表$(g_j)$和$(b_j)$证明@eq:hlp-fs-weak。

*外部。* 由定理中$p = r$的情形
$$ \int \sum_j (Mg_j)^r \, dx \le C \int_{\Omega^c} F^r \, dx \le C \alpha^{r-1} \lVert F \rVert_1 , $$
再对幂$r$用马尔可夫不等式，得到关于$(g_j)$的@eq:hlp-fs-weak。

*内部。* 设$\bar f_j$是$|f_j|$在$Q_k$中各点处关于$Q_k$的均值，在$\Omega$外设为$0$。设$3Q_k$是与它同中心、边长为三倍的立方体。我们断言
$$ Mb_j(x) \le (1 + \sqrt n)^n \, M\bar f_j(x) \qquad \text{for } x \notin \bigcup_k 3Q_k . $$
设球$B_\rho(x)$与$Q_k$相交，设$s$是$Q_k$的边长。由于$x \notin 3Q_k$，有$\rho > s$。因此$Q_k$的直径$\sqrt n \, s$小于$\sqrt n \, \rho$，并且$Q_k$落在以$x$为中心、半径为$(1 + \sqrt n) \rho$的球$B'$内。函数$|f_j|$和$\bar f_j$在$Q_k$上的积分相同。因此
$$ \int_{B_\rho(x)} |b_j| \, dy \le \sum_{Q_k \subseteq B'} \int_{Q_k} |f_j| \, dy \le \int_{B'} \bar f_j \, dy \le |B'| \, M\bar f_j(x) , $$
两边除以$|B_\rho(x)|$。

在$Q_k$上，积分形式的闵可夫斯基不等式给出：$\bar F = \big( \sum_j \bar f_j^{\,r} \big)^{1/r}$被$F$在$Q_k$上的均值所界定，而该均值至多为$2^n \alpha$。所以$\int \bar F^r \, dx \le (2^n \alpha)^r |\Omega| \le 2^{nr} \alpha^{r-1} \lVert F \rVert_1$。至于$g_j$，情形$p = r$给出$(M\bar f_j)$的弱型界；由断言可知，它对$\bigcup 3Q_k$外的$(Mb_j)$也成立。这个并集的测度至多为$3^n |\Omega| \le \frac{3^n}{\alpha} \lVert F \rVert_1$。这就证明了@eq:hlp-fs-weak。

*插值。* 设$1 < p < r$，取$f_1, \dots, f_N$使$F \in L^p$成立；设$e_j = \frac{f_j}{F}$，其中$F > 0$，在其他情况下$e_j = 0$。对$\varphi \in L^1 + L^r$，设
$$ T\varphi = \Big( \sum_{j=1}^N M(\varphi e_j)^r \Big)^{1/r} . $$
由闵可夫斯基不等式，$T$是次线性的。由于$\big( \sum_j |\varphi e_j|^r \big)^{1/r} \le |\varphi|$，@eq:hlp-fs-weak表明$T$是弱型$(1, 1)$，而情形$p = r$表明$T$在$L^r$上有界。常数只依赖于$n$和$r$。由@thm:hip-marcinkiewicz得$\lVert T\varphi \rVert_p \le C \lVert \varphi \rVert_p$，再由$\varphi = F$得@eq:hlp-fefferman-stein。
:::

::: solution exr:hlp-fs-one
设$x \in [\frac{i-1}{N}, \frac iN)$。以$x$为中心、半径为$\rho = \frac{|i - j| + 1}{N}$的区间包含$[\frac{j-1}{N}, \frac jN)$，至多差端点。所以$Mf_j(x) \ge \frac{1/N}{2\rho} = \frac{1}{2(|i - j| + 1)}$。设$H_k = 1 + \frac12 + \dots + \frac1k$。则
$$ \sum_{j=1}^N Mf_j(x) \ge \frac12 \Big( H_{N+1-i} + \sum_{m=2}^{i} \frac1m \Big) \ge \frac12 H_N > \frac12 \log N . $$
在第二步中，我们把$i - 1$个数$\frac12, \dots, \frac1i$换成$i - 1$个数$\frac{1}{N+2-i}, \dots, \frac1N$，后者都不更大。

所以$\lVert \sum_j Mf_j \rVert_p \ge \frac12 \log N$，但对所有$p$都有$\lVert \sum_j |f_j| \rVert_p = 1$。没有常数能同时适用于所有$N$。
:::

::: solution exr:hlp-sharp-endpoint
函数$D_0 f$属于$L^2$，其变换为$\hat f(\xi) 1_{\{1 \le |\xi| < 2\}}$。在$\xi = 1$处，它从左侧的极限是$0$，从右侧的极限是$\hat f(1) \ne 0$。因此，没有连续函数几乎处处等于它。如果$D_0 f$属于$L^1$，它的变换就会连续。

对于弱型界，$D_0$是$S_{[1, 2)}$与$S_{(-2, -1]}$之和。由@eq:hlp-interval可知，$|D_0 f|$至多是四个项$\frac12 |H M_{-c} f|$之和，其中$c = \pm1, \pm2$。如果$|D_0 f| > \alpha$，则对某个$c$有$|H M_{-c} f| > \frac\alpha2$。所以由@thm:hht-kolmogorov，对$f \in L^1 \cap L^2$有$|\{ |D_0 f| > \alpha \}| \le 4 \cdot \frac{18}{\alpha} \lVert f \rVert_1$。
:::

::: solution exr:hlp-weierstrass
级数一致收敛，所以$W$有界且连续，并且可以对每一项应用$\Delta_l$。频率$2^j$只出现在$\Delta_j$中，并带有因子$1$。因此，当$l \ge 1$时$\Delta_l W = 2^{-l\gamma} \cos(2\pi 2^l x)$，当$l \le 0$时$\Delta_l W = 0$。所以对所有$l$有$2^{l\gamma} \lVert \Delta_l W \rVert_\infty \le 1$，再由@thm:hlp-holder得$W \in C^{0,\gamma}$。

设$W \in C^{0,\beta}$，其中$\gamma < \beta < 1$。由同一定理，对所有$l \ge 1$有$2^{-l\gamma} = \lVert \Delta_l W \rVert_\infty \le C 2^{-l\beta}$，而当$l$很大时不成立。对于$\beta \ge 1$，$C^{0,\beta}$中的任何有界函数都对每个$\beta' < 1$属于$C^{0,\beta'}$，所以这种情形也被排除。

@thm:fwrk-nowhere适用于$a = 2^{-\gamma}$和$b = 2$，因为$ab = 2^{1 - \gamma} > 1$。这一定理是针对$W_0(x) = \sum_{k \ge 0} a^k \cos(b^k \pi x)$陈述的，并且$W(x) = W_0(2x) - \cos 2\pi x$。所以$W$在任何一点都没有有限导数。我们的结果不涉及单个点。
:::

::: solution exr:hlp-riesz-products
设$k_{j+1} \ge q k_j$。取$m$，使$Q = q^m$满足$\frac{1}{Q - 1} < 1 - \frac1q$。按模$m$把指标分成$m$类。在每一类中，每个频率至少是前一个频率的$Q$倍。我们证明对每一类$A$有$\sum_{j \in A} |a_j| \le 2 \lVert f \rVert_\infty$。于是总和至多为$2m \lVert f \rVert_\infty$。

设$J$是$A$的一个有限子集。对$j \in J$，令$\varepsilon_j = \frac{a_j}{|a_j|}$；若$a_j = 0$，则令$\varepsilon_j = 1$。设
$$ P = \prod_{j \in J} \big( 1 + \operatorname{Re}(\varepsilon_j e_{k_j}) \big) = \prod_{j \in J} \Big( 1 + \tfrac12 \varepsilon_j e_{k_j} + \tfrac12 \overline{\varepsilon_j} e_{-k_j} \Big) \ge 0 . $$
乘积是若干指数函数之和，其频率为$\sum_j \delta_j k_j$，其中$\delta_j \in \{-1, 0, 1\}$。设$k_i$是满足$\delta_i \ne 0$的最大频率。其余各项的频率之和至多为$k_i \big( \frac1Q + \frac{1}{Q^2} + \cdots \big) = \frac{k_i}{Q - 1} < k_i$。因此，乘积的频率的符号与$\delta_i$相同，模长介于$k_i \big( 1 - \frac{1}{Q-1} \big)$和$k_i \big( 1 + \frac{1}{Q-1} \big)$之间。由$m$的选取，这些界严格介于$\frac{k_i}{q}$和$q k_i$之间。我们由此得出两个结论。

- 只有$\delta = 0$给出频率$0$。所以$\int_{\mathbb{T}} P \, dx = 1$。
- 在所有数$k_1, k_2, \dots$中，只有$k_i$位于该范围内。若乘积含有频率$k_i$，则其余各项之和为$0$，由同样的论证可知它们全为$0$。所以$P$在$k_j$处的系数，对$j \in J$为$\frac12 \varepsilon_j$，而对所有满足$j \notin J$的$k_j$为$0$。

帕塞瓦尔等式给出
$$ \frac12 \sum_{j \in J} |a_j| = \frac12 \sum_{j \in J} a_j \overline{\varepsilon_j} = \int_{\mathbb{T}} f P \, dx \le \lVert f \rVert_\infty \int_{\mathbb{T}} P \, dx = \lVert f \rVert_\infty , $$
由于$P$是实的，让$J$增大到$A$。
:::

::: solution exr:hlp-best-constant
我们可以添加$a_j = 0$的项，所以设$N \ge 2$。记$E$为对$2^N$个符号向量$\varepsilon$取平均。向量$(r_1, \dots, r_N)$在测度为$2^{-N}$的集合上取到其中每一个，所以$E \varphi = \int_0^1 |\sum a_j r_j| \, dt$，且$E \varphi^2 = \sigma^2$。

*一个不等式。*$\sum_i \varepsilon^i$的坐标$j$是$(N - 2) \varepsilon_j$。由三角不等式
$$ \sum_{i=1}^N \varphi(\varepsilon^i) \ge \Big| \sum_{j=1}^N a_j (N - 2) \varepsilon_j \Big| = (N - 2) \, \varphi(\varepsilon) . $$
设$L\varphi(\varepsilon) = \frac12 \sum_i \big( \varphi(\varepsilon) - \varphi(\varepsilon^i) \big)$。我们已经证明了$L\varphi \le \varphi$。由于$\varphi \ge 0$，也有$E(\varphi \, L\varphi) \le E \varphi^2$。

*展开式。*对$A \subseteq \{1, \dots, N\}$令$w_A(\varepsilon) = \prod_{i \in A} \varepsilon_i$。这$2^N$个函数在$E$下是正交归一的，所以$\varphi = \sum_A c_A w_A$，其中$c_A = E(\varphi w_A)$。改变符号$i$时，若$i \in A$，则$w_A$变为$-w_A$；否则不变。所以$L w_A = |A| \, w_A$。又$\varphi(-\varepsilon) = \varphi(\varepsilon)$，所以当$|A|$为奇数时$c_A = 0$。因此，除$0$外最小的$|A|$是$2$，并且
$$ E \varphi^2 \ge E(\varphi \, L\varphi) = \sum_A |A| \, c_A^2 \ge 2 \sum_{A \ne \varnothing} c_A^2 = 2 \big( E\varphi^2 - (E\varphi)^2 \big) . $$
因此$(E\varphi)^2 \ge \frac12 E\varphi^2$，即$\lVert F \rVert_1 \ge \frac{1}{\sqrt2} \sigma$。对于$a = (1, 1)$，函数$|r_1 + r_2|$的平均值为$1$，且$\sigma = \sqrt2$。所以不存在更大的常数。
:::

::: solution exr:hlp-arbitrary-intervals
*第一部分。*设$\theta$是$\mathbb{R}$上的施瓦茨函数，且$\hat\theta = 1$在$[0, 1]$上成立。设$T_j f(x) = \int f(x - y) \, \theta(y) \, e^{2\pi i j y} \, dy$。符号$\hat\theta(\xi - j)$在$I_j$上等于$1$，所以$S_{I_j} f = S_{I_j} T_j f$。固定$x$，写$y = z + m$，其中$z \in [0, 1)$且$m \in \mathbb{Z}$。当$e^{2\pi i j m} = 1$时，
$$ T_j f(x) = \int_0^1 h(z) \, e^{2\pi i j z} \, dz , \qquad h(z) = \sum_{m \in \mathbb{Z}} f(x - z - m) \, \theta(z + m) . $$
所以数$T_j f(x)$（$j \in \mathbb{Z}$）是$\mathbb{T}$上某个函数的傅里叶系数。贝塞尔不等式，以及对$m$求和的柯西-施瓦茨不等式和$\sum_m |\theta(z + m)| \le C$，给出
$$ \sum_{j \in \mathbb{Z}} |T_j f(x)|^2 \le \int_0^1 |h(z)|^2 \, dz \le C \int_{\mathbb{R}} |f(x - y)|^2 \, |\theta(y)| \, dy \le C' M(|f|^2)(x) , $$
其中最后一步用了@thm:hmx-majorant。对$p > 2$，$L^{p/2}$中的极大定理把$\big( \sum_j |T_j f|^2 \big)^{1/2}$在$L^p$中的范数控制在$C_p \lVert f \rVert_p$以内。然后@lem:hlp-intervals对满足$|j| \le J$的函数$T_j f$成立，再令$J \to \infty$，得到@eq:hlp-rubio。对$p = 2$用普朗歇尔定理。

*第二部分。*设$\hat f = 1_{[0, N)}$。则$|f(x)| = \big| \frac{\sin \pi N x}{\pi x} \big|$，并且$\lVert f \rVert_p = N^{1 - 1/p} \lVert \kappa \rVert_p$，其中$\kappa(x) = \frac{\sin \pi x}{\pi x}$；当$p > 1$时它在$L^p$中。对$0 \le j < N$有$|S_{I_j} f| = |\kappa|$，而其余的$S_{I_j} f$为$0$。所以@eq:hlp-rubio的左边为$N^{1/2} \lVert \kappa \rVert_p$。对所有$N$都不等式成立需要$\frac12 \le 1 - \frac1p$，即$p \ge 2$。
:::

::: solution exr:hlp-compute
用$n = 2^{16}$个点和@ex:hlp-exponents的范围$3 \le j \le 10$，程序得到

| 函数 | 指数 | 标准误差 |
|---|---|---|
| $\lvert \sin \pi x \rvert^{3/4}$ | $0.7499$ | $0.0003$ |
| $\lvert \sin \pi x \rvert^{3/2}$ | $1.5014$ | $0.0006$ |
| $\sum_{j=1}^{15} 2^{-j/4} \cos(2\pi 2^j x)$ | $0.2500$ | $0.0000$ |

对第二个函数，指数能说明更多信息。该函数对所有$\gamma < 1$都属于$C^{0,\gamma}$，而$\gamma < 1$的霍尔德类无法把它与光滑函数区分开。斜率$-\frac32$可以做到这一点：由@exr:hlp-gradient，$f'$的各部分的量级为$2^j \cdot 2^{-3j/2}$，所以$f'$属于$C^{0,1/2}$。
:::

::: solution exr:hlp-lean
在代码中，`pw k l`是$a^k$的各幂次在列表上的和。

```lean
import Mathlib.Tactic.Ring
import Mathlib.Algebra.Order.Ring.Rat

def S : List ℚ → ℚ → ℚ
  | [], u => u ^ 4
  | a :: l, u => S l (u + a) + S l (u - a)

def pw (k : ℕ) : List ℚ → ℚ
  | [] => 0
  | a :: l => a ^ k + pw k l

theorem fourth (l : List ℚ) (u : ℚ) :
    S l u = 2 ^ l.length * (u ^ 4 + 6 * u ^ 2 * pw 2 l + 3 * pw 2 l ^ 2 - 2 * pw 4 l) := by
  induction l generalizing u with
  | nil => simp [S, pw]
  | cons a l ih =>
    simp only [S, pw, ih, List.length_cons]
    ring
```

这一步对较短的列表用$S(u + a) + S(u - a)$替换$S(u)$。所以我们需要$u + a$和$u - a$处的公式，而不仅是$0$处的公式。

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
