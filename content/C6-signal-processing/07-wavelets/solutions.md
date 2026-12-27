---
title: 答案与解法
---

## 自我检测

::: answer chk:wvlt-opening
1. $8 \cdot 7 = 56$.
2. $J$，每一步至多一个。
3. 取$j < 0$且$k = 0$的那些。那么$\mathbf{1}_{[0, 1)}$位于$\psi_{j, 0}$区间的左半边，系数为$2^{j/2}$。平方和为$\frac12 + \frac14 + \dots = 1 = \lVert f \rVert^2$。
:::

::: answer chk:wvlt-mra
1. 对于$j \ge 2$。
2. $|\omega| < \frac\pi2$时$m_0(\omega) = 1$，$\frac\pi2 < |\omega| \le \pi$时$0$。所以$h[n] = \sqrt2 \cdot \frac{1}{2\pi} \int_{-\pi/2}^{\pi/2} e^{in\omega} \, d\omega = \frac{1}{\sqrt2} \operatorname{sinc} \frac n2$。
3. 是的：平方和为$1$，并且$h[0] h[2] + h[1] h[3] = \frac14 - \frac14 = 0$。但抽头之和为$1$，所以不存在满足$\hat\varphi(0) \ne 0$的尺度函数属于它。
:::

::: answer chk:wvlt-basis
1. $g[n]$对于$-2 \le n \le 1$。函数$\varphi(2x - n)$定义在$[\frac n2, \frac{n + 3}{2}]$上，所以$\psi$定义在$[-1, 2]$上。
2. $\int \psi = \hat\psi(0) = m_1(0) \, \hat\varphi(0)$，且由@eq:wvlt-sum得$m_1(0) = -\overline{m_0(\pi)} = 0$。
3. $4 < |\xi| \le 8$.
:::

::: answer chk:wvlt-fast
1. 小于 $4LN = 4 \cdot 8 \cdot 1024 = 32768$。
2. $a[k] = h[-2k]$，所以$a[0] = h[0] = 0.4830$和$a[-1] = h[2] = 0.2241$。$d[k] = g[-2k]$，所以$d[0] = g[0] = 0.8365$和$d[1] = g[-2] = -0.1294$。其余都是$0$。
3. $\tilde h$只有一个抽头$\tilde h[0] = 1$，$\tilde g$只有一个抽头$\tilde g[1] = 1$。逆变换用同样的滤波器：$h[0] = 1$和$g[1] = 1$。
:::

::: answer chk:wvlt-cascade
1. 方波满足细化方程，其变换在$0$处连续，取值为$1$。因此由@eq:wvlt-iterate，乘积为$\hat{\mathbf{1}}_{[0, 1)}(\xi) = \frac{1 - e^{-2\pi i\xi}}{2\pi i\xi}$。
2. $\varphi$定义在$[0, 5]$上。水龙头$g[n]$属于$-4 \le n \le 1$，所以$\psi$住在$[-2, 3]$上。
3. 列表$(1, 0, 0, 1)$，即数值$1$在$[0, \frac12)$上和$[\frac32, 2)$上的取值。
:::

::: answer chk:wvlt-moments
1. 二。因为$m_0$在@eq:wvlt-factor中的因子$r$在$\pi$处不为$0$，所以零点的阶数恰好是$2$。
2. 这里$\alpha = 2$，因为有两个时刻。因子是$2^{-5/2} = 0.177$。
3. 至多$7$，因为$\psi$存在于一个长度为$7$的区间上。
:::

::: answer chk:wvlt-daubechies
1. $B_3(y) = 1 + 3y + 6y^2$。在$y = \frac12$处它等于$4$，且$\frac18 \cdot 4 + \frac18 \cdot 4 = 1$。
2. 有$10$个抽头，然后$\psi$存在于一个长度为$9$的区间上。
3. 它的$m_0$在$\pi$处有$1$阶零点。第二部分说明存在一个有$2p$个抽头的良好滤波器，但并没有说每个滤波器都是良好的。
:::

::: answer chk:wvlt-lifting
1. 当$M = 1$时。不：两个位置之和为$M$，而根据证明，它们的距离是奇数，所以$M$是奇数。
2. $d = o - e$和$s = \frac12 (e + o)$。这是系数不同的哈尔变换。
3. 校正项是 $\lfloor \frac64 \rfloor = 1$ 和 $\lfloor \frac44 \rfloor = 1$，因此偶数样本是 $3$ 和 $4$。预测值是 $\lfloor \frac72 \rfloor = 3$ 和 $4$，所以 $x = (3, 5, 4, 4)$。
:::

::: answer chk:wvlt-image
1. 第二项和第三项，因为两者都含有因子$\psi_{j, k}(x)$。
2. $\frac{N}{64}$.
:::

## 解答

::: solution exr:wvlt-haar-four
第一步得到$a = \frac{1}{\sqrt2} (8, 6)$和$d = \frac{1}{\sqrt2} (-4, 4) = (-2\sqrt2, 2\sqrt2)$。第二步得到平均值$\frac{8 + 6}{2} = 7$和差值$\frac{8 - 6}{2} = 1$。能量为$49 + 1 + 8 + 8 = 66 = 4 + 36 + 25 + 1$。
:::

::: solution exr:wvlt-rebuild
第一步的平均值是$\frac{6 - 2}{\sqrt2} = 2\sqrt2$和$\frac{6 + 2}{\sqrt2} = 4\sqrt2$。加上差值$\sqrt2$和$0$，记录为$(2 + 1, 2 - 1, 4, 4) = (3, 1, 4, 4)$。它的能量是$42 = 36 + 4 + 2$。
:::

::: solution exr:wvlt-count
由于$\int \psi = 0$，只要跳跃$x_0$不在$\psi_{j, k}$的支撑集内，这个系数就是$0$。$\psi$的支撑集长度为$L - 1$，因此$2^j x_0 - k$必须落在长度为$L - 1$的开区间内。这样的整数$k$至多有$L - 1$个。所以系数至多有$10(L - 1)$个，即$10$、$30$和$70$。
:::

::: solution exr:wvlt-haar-step
对于一组配对，$\frac{(u + v)^2}{2} + \frac{(u - v)^2}{2} = u^2 + v^2$，且对于复数，$|\cdot|^2$同样成立。所有配对的总和给出能量。公式@eq:wvlt-haar-step的和与差得到@eq:wvlt-haar-back。因此，该线性映射保持范数且是一一对应的。它也是满射：给定$a, d \in \ell^2(\mathbb{Z})$，通过@eq:wvlt-haar-back定义$x$。则$x \in \ell^2(\mathbb{Z})$由同一恒等式得出，且@eq:wvlt-haar-step将其映射到$(a, d)$。
:::

::: solution exr:wvlt-haar-error
在长度为$\delta = 2^{-j}$的区间$I$上，记$f$的平均值为$m$，则
$$ \int_I |f - m|^2 = \frac{1}{2\delta} \int_I \int_I |f(x) - f(y)|^2 \, dx \, dy \le \frac{K^2}{2\delta} \int_I \int_I |x - y|^2 \, dx \, dy = \frac{K^2}{2\delta} \cdot \frac{\delta^4}{6} = \frac{K^2 \delta^3}{12} . $$
共有$\frac1\delta$个区间，所以总和至多为$\frac{K^2 \delta^2}{12}$。当$f(x) = Kx$时不等号取等。对于$\frac13$处的跳跃，误差的平方是各尺度$i \ge j$上的平方和，即$\frac19 \cdot 2 \cdot 2^{-j}$。所以误差为$\frac{\sqrt2}{3} \, 2^{-j/2}$。一次跳跃只能使误差按$2^{-j}$的平方根衰减。
:::

::: solution exr:wvlt-spline
该变换是方框变换的变换的三次方，所以$\hat\varphi(\xi) = \big( \frac{1 + e^{-i\pi\xi}}{2} \big)^3 \hat\varphi(\frac\xi2)$和$m_0(\omega) = \big( \frac{1 + e^{-i\omega}}{2} \big)^3$。$\pi$处的零点阶为$3$。滤波器为$h = \frac{\sqrt2}{8} (1, 3, 3, 1)$，且
$$ \varphi(x) = \tfrac14 \big( \varphi(2x) + 3 \varphi(2x - 1) + 3 \varphi(2x - 2) + \varphi(2x - 3) \big) . $$
这些平移不正交归一，因为$\cos^6 \frac\omega2 + \sin^6 \frac\omega2 = 1 - \frac34 \sin^2 \omega$对所有$\omega$都不等于$1$。
:::

::: solution exr:wvlt-orthogonal-hat
这里$F(\xi) = \frac13 (2 + \cos 2\pi\xi)$为正，周期为$1$。所以
$$ \hat\varphi_\perp(\xi) = \frac{m_0(\pi\xi) \, \hat\varphi(\xi/2)}{\sqrt{F(\xi)}} = m_0(\pi\xi) \, \sqrt{\frac{F(\xi/2)}{F(\xi)}} \, \hat\varphi_\perp\big( \tfrac\xi2 \big) . $$
令$\omega = \pi\xi$，则新函数为$m_\perp(\omega) = \big( \frac{1 + e^{-i\omega}}{2} \big)^2 \sqrt{\frac{2 + \cos \omega}{2 + \cos 2\omega}}$。它光滑，周期为$2\pi$，所以它的傅里叶系数给出$\ell^2(\mathbb{Z})$中的一个滤波器。当$c = \cos \omega$且$2 + \cos 2\omega = 1 + 2c^2$时，
$$ |m_\perp(\omega)|^2 + |m_\perp(\omega + \pi)|^2 = \frac{(1 + c)^2 (2 + c) + (1 - c)^2 (2 - c)}{4 (1 + 2c^2)} = \frac{4 + 8c^2}{4 + 8c^2} = 1 . $$
:::

::: solution exr:wvlt-check-four
各抽头之和为$\frac{8}{4\sqrt2} = \sqrt2$。四个括号的平方分别是$4 + 2\sqrt3$、$12 + 6\sqrt3$、$12 - 6\sqrt3$和$4 - 2\sqrt3$，其和为$32$，且$(4\sqrt2)^2 = 32$。当$k = 1$时，括号给出$(1 + \sqrt3)(3 - \sqrt3) + (3 + \sqrt3)(1 - \sqrt3) = 2\sqrt3 - 2\sqrt3 = 0$。当$k$较大时，滤波器和它的副本互不重叠。另外，$4\sqrt2 \, g$在$n = -2, -1, 0, 1$处的值依次为$1 - \sqrt3$、$-3 + \sqrt3$、$3 + \sqrt3$、$-1 - \sqrt3$。它们的和为$0$，且
$$ -2 (1 - \sqrt3) - (-3 + \sqrt3) + (-1 - \sqrt3) = 0 . $$
在斜坡$x[n] = \alpha n + \beta$上得到$d[k] = \sum_n g[n] \, (\alpha n + 2\alpha k + \beta) = 0$。
:::

::: solution exr:wvlt-lifting
已知$x$，它的两半为$e$和$o$，并设$d = o - P(e)$和$s = e + U(d)$。则$s - U(d) = e$和$d + P(e) = o$。所以@eq:wvlt-lifting-back还原为$x$，该映射是一一对应的。对任意一对$(s, d)$，令$e = s - U(d)$，则$o = d + P(e)$，再令$x$为以这两半为两半的序列。于是有$o - P(e) = d$和$e + U(d) = s$，所以该映射是满射。整个论证对$P$和$U$只用到它们是映射这一点。如果它们把整数映成整数，那么两个方向上的所有序列都保持为整数。
:::

::: solution exr:wvlt-lifting-filters
细节滤波器的抽头为$v[0] = -\frac12$、$v[1] = 1$、$v[2] = -\frac12$。在$s[k]$中，样本$x[2k]$带因子$1 - \frac18 - \frac18 = \frac34$，样本$x[2k \pm 1]$带因子$\frac14$，样本$x[2k \pm 2]$带因子$-\frac18$。所以当$-2 \le n \le 2$时$u = (-\frac18, \frac14, \frac34, \frac14, -\frac18)$。当$x[n] = \alpha n + \beta$时，$x[2k + 1]$的两个邻点的平均值为$x[2k + 1]$，所以$d = 0$。然后@eq:wvlt-lifting-five-three给出$s[k] = x[2k]$。
:::

::: solution exr:wvlt-symmetric
1. 设$h[N_1]$和$h[N_2]$为第一个和最后一个非零抽头。由对称性，有$N_1 + N_2 = M$和$h[N_1] = h[N_2]$。若$N_1 = N_2$，则唯一的抽头是$\sqrt2$，这与$\sum_n h[n]^2 = 1$矛盾。若$N_2 - N_1 = 2k > 0$，则对这个$k$，和式@eq:wvlt-cmf-taps只有一项$h[N_1] h[N_2] = h[N_1]^2 \ne 0$，矛盾。所以$N_2 - N_1$是奇数，$M$也是奇数。
2. 设$M = 2K + 1$。则$o[k] = h[2k + 1] = h[2(K - k)] = e[K - k]$。由于$e$是实数，有$\hat o(\omega) = e^{-iK\omega} \, \overline{\hat e(\omega)}$，所以$|\hat o| = |\hat e|$。现在$\hat h(\omega) = \hat e(2\omega) + e^{-i\omega} \hat o(2\omega)$，在$\omega + \pi$处第二项变号。所以
$$ 2 = |\hat h(\omega)|^2 + |\hat h(\omega + \pi)|^2 = 2 |\hat e(2\omega)|^2 + 2 |\hat o(2\omega)|^2 = 4 |\hat e(2\omega)|^2 . $$
3. 如果$e$的第一个和最后一个非零抽头位置不同，它们的乘积就是常数函数$|\hat e|^2$的一个非零傅里叶系数。所以$e$只有一个非零抽头，它是$\pm\frac{1}{\sqrt2}$。由第2部分，$o$也只有一个非零抽头，且取值相同。由于$h$之和为$\sqrt2$，两者都是$\frac{1}{\sqrt2}$。
:::

::: solution exr:wvlt-six-taps
取$y = \frac12 (1 - \cos \omega)$，得$B_3(y) = 1 + 3y + 6y^2 = \frac{19}{4} - \frac92 \cos \omega + \frac34 \cos 2\omega$。与$|r(\omega)|^2$比较，并利用$r(0) = 1$：
$$ \alpha^2 + \beta^2 + \gamma^2 = \tfrac{19}{4} , \quad \beta (\alpha + \gamma) = -\tfrac94 , \quad \alpha\gamma = \tfrac38 , \quad \alpha + \beta + \gamma = 1 . $$
由第二个和最后一个方程得$\sigma (1 - \sigma) = -\frac94$（其中$\sigma = \alpha + \gamma$），所以$\sigma = \frac{1 + \sqrt{10}}{2}$或$\frac{1 - \sqrt{10}}{2}$。只有第一个值能取实数的$\alpha$和$\gamma$，且乘积为$\frac38$。由于$\sigma^2 = \sigma + \frac94$，
$$ \alpha, \gamma = \frac{\sigma \pm \sqrt{\sigma^2 - 3/2}}{2} = \frac{1 + \sqrt{10} \pm \sqrt{5 + 2\sqrt{10}}}{4} , \qquad \beta = \frac{1 - \sqrt{10}}{2} . $$
第一个方程成立，因为$\sigma^2 - \frac34 + (1 - \sigma)^2 = 2\sigma^2 - 2\sigma + \frac14 = \frac{19}{4}$。滤波器为$h = \frac{\sqrt2}{8} \, (1, 3, 3, 1) * (\alpha, \beta, \gamma)$，例如$h[0] = \frac{\sqrt2}{8} \alpha = 0.332671$。其余抽头见@eq:wvlt-longer。
:::

::: solution exr:wvlt-partition
方程$m_0(0) = 1$和$m_0(\pi) = 0$表明$\sqrt2 \sum_k h[2k] = \sqrt2 \sum_k h[2k + 1] = 1$。所以
$$ S(x) = \sqrt2 \sum_k \sum_n h[n] \, \varphi(2x - 2k - n) = \sum_m \Big( \sqrt2 \sum_k h[m - 2k] \Big) \varphi(2x - m) = \sum_m \varphi(2x - m) = S(2x) . $$
对每个$x$，所有和都是有限的。函数$S$的周期为$1$，且在$[0, 1]$上可积。设$c_l$是它的傅里叶系数。函数$S(2x)$在偶下标$l$处的系数为$c_{l/2}$，在奇下标$l$处为$0$。所以当$l$为奇数时$c_l = 0$，对所有$l$都有$c_{2l} = c_l$。每个$l \ne 0$都是$2$的幂乘以一个奇数，所以$c_l = 0$。因此$S$是常数$c_0 = \int_0^1 S = \int_{\mathbb{R}} \varphi = 1$。
:::

::: solution exr:wvlt-two-dimensions
对$u, v \in L^2(\mathbb{R})$，令$(u \otimes v)(x, y) = u(x) v(y)$。由富比尼定理，$\langle u \otimes v, u' \otimes v' \rangle = \langle u, u' \rangle \langle v, v' \rangle$。所以正交系统的乘积仍是正交归一的。设$U_j$为所有$u \otimes v$（其中$u, v \in V_j$）的闭张成。若$B$是$V_j$的正交归一基，则其元素的乘积是$U_j$的正交归一基，因为$u \otimes v$是这些乘积的有限和的极限。

对$U_{j + 1}$，我们取$B = \{\varphi_{j, k}\} \cup \{\psi_{j, k}\}$。乘积$\varphi_{j, k} \otimes \varphi_{j, l}$是$U_j$的一个基，其余三种类型是尺度$j$上的函数@eq:wvlt-plane。所以它们构成$U_{j + 1}$中与$U_j$正交的部分的正交归一基。特别地，所有形如@eq:wvlt-plane的函数都相互正交归一。

设$Q_j$为到$U_j$上的正交投影。则$Q_j (u \otimes v) = P_j u \otimes P_j v$。当$j \to \infty$时它趋于$u \otimes v$；当$j \to -\infty$时它趋于$0$，因为$P_j u \to u$且$P_j u \to 0$。乘积的有限和在$L^2(\mathbb{R}^2)$和$\lVert Q_j \rVert \le 1$中稠密，所以对每个$f \in L^2(\mathbb{R}^2)$都有同样的极限。所以$f = \lim_J (Q_J f - Q_{-J} f)$，且每一项差都是@eq:wvlt-plane中满足$-J \le j < J$的函数的和。
:::

::: hint exr:wvlt-cohen
1. 将$K' = \frac{1}{2\pi} K$和$\Phi_n(\xi) = \prod_{j=1}^n m_0(2\pi\xi/2^j)$放在$2^n K'$上，其余部分放在$0$处。该乘积与$e^{-2\pi i k\xi}$的周期是$2^n$，而$2^n K'$由$[-2^{n - 1}, 2^{n - 1}]$的若干片段构成，这些片段由$2^n$的倍数平移得到。因此，积分就是@eq:wvlt-finite-products的积分。在紧集$K'$上，连续函数$\Phi$没有零点，所以$|\Phi| \ge c > 0$成立，从而@eq:wvlt-domination也成立。对于极限$\Phi_n \to \Phi$，利用$K$包含$0$的一个邻域。
2. $\hat\varphi(\xi + k)$是$\sum_l \varphi(x + l) \, e^{-2\pi i(x + l)\xi}$在$[0, 1]$上的傅里叶系数。由帕塞瓦尔恒等式，它们的平方和作为$\xi$的函数是连续的，所以对每个$\xi$都等于$1$。因此，对每个$\xi \in [-\frac12, \frac12]$，存在$k$使得$\hat\varphi(\xi + k) \ne 0$，而这个$k$对$\xi$周围的闭区间也成立。在$\xi = 0$处取$k = 0$。有限个这样的区间覆盖$[-\frac12, \frac12]$。把它们切开，使它们只在端点处重叠，并让$0$留在含$k = 0$的那一片内，然后把每片平移$k$。如果$\hat\varphi(\xi) \ne 0$，则乘积中没有因子等于$0$。
3. 设$\omega = \frac{2\pi}{3} (1 + 3k)$是与$\frac{2\pi}{3}$同余的任意一点。写成$1 + 3k = 2^a l$，其中$l$是奇数。则$2^{-(a + 1)} \omega = \frac{\pi l}{3}$是$m_0$的一个零点。所以$K$中不含与$\frac{2\pi}{3}$同余的点。
:::

::: hint exr:wvlt-symmetric-pairs
1. @eq:wvlt-two-filters的左边是$(1 - y)^p B_p(y) + y^p B_p(1 - y)$。关于$y$的$D$次多项式给出$2D + 1$个抽头，所以共有$2q + 1$个和$4p - 2q - 1$个抽头。由于$1 - y = \cos^2 \frac\omega2$在$\pi$处有$2$阶零点，$\psi$由其滤波器$g$从$\tilde h$得到，因此有$2(p - q)$个消失矩，而$\tilde\psi$有$2q$个。
2. 使用$\sin x = 2^n \sin \frac{x}{2^n} \prod_{j=1}^n \cos \frac{x}{2^j}$与$x = \pi\xi$。
3. $(1 + 2y)(1 + 8y - 8y^2)$在$[0, 1]$上的最大值是$6.4862$，在$y = 0.6526$处取到。如果$y$属于角$\omega$，那么$4y(1 - y)$属于$2\omega$。因此，当$2^{n - 1} \le |\xi| < 2^n$时，取$B_2$的前$n$个因子，两两配对。它们的乘积至多为$C \cdot 6.5^{n/2} \le C' |\xi|^{1.351}$，其余因子的乘积有界。因子$1 - y$给出$(\operatorname{sinc} \xi)^2 \le |\xi|^{-2}$。
4. 把两个乘积都在$|\xi| \le 2^{n - 1}$处截断。@eq:wvlt-finite-products的归纳对$\Phi_n \overline{\tilde\Phi_n}$成立，条件是@eq:wvlt-two-filters。对于$|\eta| \le \frac12$，两个极限都至少为$(\operatorname{sinc} \eta)^2 \ge \frac{4}{\pi^2}$，所以$|\Phi_n \tilde\Phi_n| \le \frac{\pi^4}{16} |\Phi \tilde\Phi|$，而它是可积的。
:::

::: solution exr:wvlt-compute
程序包`wavelet`用迭代法求$B_p$的零点。从每个零点$y$出发，取满足$|z| \le 1$的方程$z + \frac1z = 2 - 4y$的解。双精度下的误差为

| $p$ | $2$ | $4$ | $6$ | $8$ | $10$ |
| --- | --- | --- | --- | --- | --- |
| @eq:wvlt-cmf-taps | $2 \cdot 10^{-16}$ | $4 \cdot 10^{-16}$ | $1 \cdot 10^{-15}$ | $4 \cdot 10^{-15}$ | $9 \cdot 10^{-15}$ |
| 矩 | $6 \cdot 10^{-17}$ | $9 \cdot 10^{-16}$ | $7 \cdot 10^{-14}$ | $1 \cdot 10^{-11}$ | $3 \cdot 10^{-9}$ |

在最后一行，数$n^m$随$p$增长很快。对于$p = 10$，最大的项$|n^9 g[n]|$约为$6 \cdot 10^7$，而总和却为$0$。每一项都有约为$10^{-16}$的相对舍入误差，所以会留下约$10^{-9}$的误差。
:::

::: solution exr:wvlt-lean
$\sqrt2$的平方是$2$，其余部分是一个多项式恒等式。

```lean
import Mathlib.Analysis.Real.Sqrt
import Mathlib.Tactic.Ring

example (a b : ℝ) :
    ((a + b) / √2) ^ 2 + ((a - b) / √2) ^ 2 = a ^ 2 + b ^ 2 := by
  have h : √2 ^ 2 = (2 : ℝ) := Real.sq_sqrt (by norm_num)
  rw [div_pow, div_pow, h]
  ring
```
:::
