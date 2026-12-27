---
title: 答案与解法
---

## 自测

::: answer chk:chf-why
1. $\mathbb{E}[e^{itX}] = \frac12 (1 + e^{it})$。在$t = \pi$处它为$\frac12 (1 - 1) = 0$，在$t = 2\pi$处它为$\frac12 (1 + 1) = 1$。
2. $\mathbb{E}[Z] = \frac{1}{2\pi} \int_0^{2\pi} (\cos u + i \sin u) \, du = 0$，以及 $\mathbb{E}\lvert Z \rvert = 1$，因为 $\lvert e^{iU} \rvert = 1$。所以不等式 @lem:chf-modulus可以是严格的。
3. $\lvert e^{itX} \rvert = 1$，因此实部与虚部都是有界的随机变量，是可积的。实变量$e^{tX}$无界，其期望可以为无穷大，例如柯西分布的情况。
:::

::: answer chk:chf-definition
1. 根据@prop:chf-basic的第4部分，$X + 1$具有$e^{it} e^{2(e^{it} - 1)}$，$3X$具有$e^{2(e^{3it} - 1)}$。
2. 是的，两者都是。$\cos t = \frac12 e^{it} + \frac12 e^{-it}$是公平符号$\pm 1$的特征函数。而$\cos^2 t = \frac14 e^{-2it} + \frac12 + \frac14 e^{2it}$是分布在$-2$、$0$、$2$处分别有质量$\frac14$、$\frac12$、$\frac14$的特征函数，它是两个独立公平符号之和的分布。
3. 由@prop:chf-basic的第4部分可知，$\varphi_{2X - 1}(t) = e^{-it} e^{-2t^2}$。在$t = \pi$处为$-e^{-2\pi^2}$。
:::

::: answer chk:chf-inversion
1. 公平符号在$-1$和$1$处的质量各为$\frac12$：其特征函数是$\cos t$，由@thm:chf-uniqueness可知没有其他分布具有这个特征函数。
2. 不能。$\lvert \varphi(t) \rvert = e^{\lambda(\cos t - 1)}$以$2\pi$为周期，且在$2\pi$的每个倍数处取值为$1$，所以它在$\mathbb{R}$上的积分是无穷大。在$a = 0$处，@prop:chf-atoms给出$\lim \frac{1}{2T} \int_{-T}^{T} \varphi = e^{-\lambda}$，即$0$处的质量：每个满足$k \ne 0$的项$e^{itk}$，在$[-T, T]$上的平均值趋于$0$。
3. 不能。@prop:chf-density给出的是存在密度的充分条件，不是必要条件。
:::

::: answer chk:chf-moments
1. 泊松分布具有有限的矩生成函数，因此其所有矩都是有限的。由$\varphi(t) = e^{\lambda(e^{it} - 1)}$，$\varphi'(t) = i\lambda e^{it} \varphi(t)$，所以$\varphi'(0) = i\lambda$和$\mathbb{E} X = \lambda$。然后$\varphi''(t) = i\lambda \big( i e^{it} \varphi(t) + e^{it} \varphi'(t) \big)$，所以$\varphi''(0) = i\lambda(i + i\lambda) = -\lambda(1 + \lambda)$，和$\mathbb{E} X^2 = \lambda + \lambda^2$。
2. 在$x = 0.1$处：$x^2/2 = 0.005$，$2x = 0.2$，所以第一个界更小。在$x = 8$处：$x^2/2 = 32$，$2x = 16$，所以第二个更小。
3. 不能。方差有限时，@thm:chf-moments给出$\varphi(t) = 1 + imt - \frac12 \mathbb{E}[X^2] t^2 + o(t^2)$。与$1 - t^4$比较得$m = 0$和$\mathbb{E} X^2 = 0$。于是$X = 0$几乎必然成立，且$\varphi = 1$，这与$1 - t^4$不符。
:::

::: answer chk:chf-levy
1. 当$t \ne 0$时，$\varphi_n(t) = \sin(nt)/(nt)$趋于$0$，且$\varphi_n(0) = 1$。极限在$0$处不连续。若$X_n$依分布收敛到某个$X$，由@thm:chf-levy-continuity的第1部分，该极限必为$\varphi_X$，而它是连续的。因此$X_n$不依分布收敛。
2. 对每个$t$，$\varphi_n(t) = e^{it/n} \to 1$。极限是连续的：它是$0$处点质量的特征函数，且$X_n \Rightarrow 0$。
3. 集合$\{ \lvert x \rvert > a \}$随$a \to \infty$递减到空集，因此由测度的上连续性，它们的测度趋于$0$。
:::

::: answer chk:chf-mgf
1. $k! \le k^k$，所以 $e^{k^2/2}/k! \ge e^{k^2/2 - k \log k}$，和 $k^2/2 - k \log k \to \infty$。
2. 证明需要$p = s/\lvert t \rvert > 1$。对$\mathbb{E}[e^{tZ_n}]$本身加上$p = 1$的界限，并不能得出一致可积性。
3. $h = 1$。对满足$\lvert t \rvert < 1$的实数$t$，$\frac{1}{1 - it} = \sum_k (it)^k$，而当$\lvert t \rvert \ge 1$时各项不趋于$0$。所以收敛半径是$1 = h$。
:::

::: answer chk:chf-clt
1. 在定义$Y_k = (X_k - m)/\sigma$中，若$\sigma = 0$，则$X_k = m$几乎必然成立且$S_n - nm = 0$，因此商未定义。
2. $\varphi(t) = \cos t$，所以$\varphi_n(t) = \cos(t/\sqrt{n})^n$。对$n > t^2$，令$\cos(t/\sqrt{n}) = 1 + c_n/n$，其中$c_n = n(\cos(t/\sqrt{n}) - 1) = -t^2/2 + O(1/n)$。由@lem:clt-exp-limit，得$\varphi_n(t) \to e^{-t^2/2}$。
3. 预计值是$e^{-1/2} \big(1 - e^{-1/2000}\big) \approx e^{-1/2}/2000 = 0.00030$。表中给出$0.60653 - 0.60623 = 0.00030$。
:::

::: answer chk:chf-vectors
1. 不相等。$\varphi_{(X, X)}(s, t) = \mathbb{E} e^{i(s + t)X} = e^{-(s + t)^2/2}$，而$\varphi_X(s) \varphi_X(t) = e^{-(s^2 + t^2)/2}$。当$st \ne 0$时二者不同。这与@prop:chf-vector-uniqueness的第2部分一致，因为$X$和$X$不独立。
2. 由$t = (1, 1)$可知，投影为$(1 + (-1)^n) Z$，对偶数$n$而言是$2Z$，对奇数$n$而言是$0$。规律$N(0, 4)$与点质量在$0$处不同，因此投影在分布上不收敛，且由@thm:chf-cramer-wold可知，向量也不收敛。
3. 它是@prop:chf-polya与$\nu = \frac12 \delta_1 + \frac12 \delta_3$的混合，因此是特征函数。在$t = 2$处，它的值为$\frac12 \cdot 0 + \frac12 \cdot \frac13 = \frac16$。函数$\cos t$是公平符号的特征函数，因此由@prop:chf-bochner的证明可知它是正定的。
:::

## 练习题

::: solution exr:chf-die
1. $\varphi_X(t) = \frac16 \sum_{k=1}^{6} e^{ikt} = \frac{e^{it} (e^{6it} - 1)}{6 (e^{it} - 1)}$，这是一个几何级数。
2. $\varphi_X(\pi) = \frac16 \sum_{k=1}^{6} (-1)^k = 0$. $\varphi_X(2\pi) = 1$，因为$X$取整数值，且$e^{2\pi i k} = 1$对每个整数$k$成立。
3. $X$有界，所以 $\mathbb{E} \lvert X \rvert < \infty$。$\varphi_X'(0) = \frac16 \sum_{k=1}^{6} ik = \frac{21}{6} i$，所以 $\mathbb{E} X = 3.5$。
:::

::: solution exr:chf-poisson-sum
1. 由@prop:chf-sum，得$\varphi_{X+Y}(t) = e^{\lambda(e^{it} - 1)} e^{\kappa(e^{it} - 1)} = e^{(\lambda + \kappa)(e^{it} - 1)}$。这是均值为$\lambda + \kappa$的泊松分布的特征函数，因此由@thm:chf-uniqueness可知，$X + Y$服从此分布。
2. 由@prop:chf-basic的第2部分，得$\varphi_{-Y}(t) = e^{\kappa(e^{-it} - 1)}$，所以$\varphi_{X - Y}(t) = e^{\lambda(e^{it} - 1) + \kappa(e^{-it} - 1)}$。若$\kappa > 0$，则$X - Y$不是泊松分布，因为$\mathbb{P}(X - Y = -1) \ge \mathbb{P}(X = 0) \mathbb{P}(Y = 1) > 0$。
:::

::: solution exr:chf-conjugate
1. $X$和$-X'$相互独立，因此由@prop:chf-sum及@prop:chf-basic的第2部分可得$\varphi_{X - X'}(t) = \varphi(t) \overline{\varphi(t)} = \lvert \varphi(t) \rvert^2$。
2. $\lvert 1 - p + p e^{it} \rvert^2 = (1 - p)^2 + p^2 + 2p(1 - p) \cos t = 1 - 2p(1 - p)(1 - \cos t)$。直接计算：$X - X'$以概率$p(1 - p)$分别取$1$和$-1$，以概率$p^2 + (1 - p)^2$取$0$。其特征函数也等于$p^2 + (1 - p)^2 + 2p(1 - p) \cos t$。
:::

::: solution exr:chf-normal-series
1. 由指数级数，$e^{-t^2/2} = \sum_{k=0}^{\infty} \frac{(-1)^k t^{2k}}{2^k k!}$对所有实数$t$成立。
2. 正态分布存在有限的矩生成函数，因此它所有阶矩都有限，且由@thm:chf-moments可得$\varphi^{(n)}(0) = i^n \mathbb{E} Z^n$。由@cor:ps-smooth可知，$\varphi^{(n)}(0)$等于$n!$乘以$t^n$的系数。所以$\varphi^{(2k+1)}(0) = 0$且$\varphi^{(2k)}(0) = (2k)! (-1)^k / (2^k k!)$。由于$i^{2k} = (-1)^k$，有$\mathbb{E} Z^{2k} = (2k)!/(2^k k!)$和$\mathbb{E} Z^{2k+1} = 0$。当$k = 1, 2, 3$时：$2/2 = 1$，$24/8 = 3$和$720/48 = 15$。
:::

::: solution exr:chf-symmetric
1. 如果$X$和$-X$具有相同分布，则$\varphi_X(t) = \varphi_{-X}(t) = \overline{\varphi_X(t)}$，因此$\varphi_X(t)$是实数。反之，如果$\varphi_X$是实数，则$\varphi_{-X} = \overline{\varphi_X} = \varphi_X$，而@thm:chf-uniqueness给出相同的分布。于是$\varphi_X(t)$等于其实部$\mathbb{E}[\cos tX]$。
2. 由第1部分，该分布必须给$-1$和$1$相同的质量$q$，其中$0 \le q \le \frac12$，并给$0$质量$1 - 2q$。其特征函数是$1 - 2q + 2q \cos t$。
:::

::: solution exr:chf-gamma
1. 由@prop:chf-table可知，每一项都有$\lambda/(\lambda - it)$，而@prop:chf-sum给出$r$次方。
2. $X$是$r$个二阶矩有限的变量之和，因此二阶矩有限。复值函数关于实变量的通常求导法则可通过实部和虚部分别应用。所以$\varphi_X'(t) = ir\lambda^r (\lambda - it)^{-r-1}$和$\varphi_X''(t) = i^2 r(r + 1) \lambda^r (\lambda - it)^{-r-2}$。在$t = 0$处：$\varphi_X'(0) = ir/\lambda$和$\varphi_X''(0) = -r(r + 1)/\lambda^2$。由@thm:chf-moments，$\mathbb{E} X = r/\lambda$和$\mathbb{E} X^2 = r(r + 1)/\lambda^2$。
:::

::: solution exr:chf-cauchy-stable
1. 由@prop:chf-basic的第4部分可知，$a_k X_k$的特征函数为$e^{-a_k \lvert t \rvert}$。由@prop:chf-sum知，和的特征函数为$e^{-(a_1 + \cdots + a_n)\lvert t \rvert}$，即$(a_1 + \cdots + a_n) X_1$的特征函数。使用@thm:chf-uniqueness。
2. 取$a_k = 1/n$，且这些权之和为$1$。于是$n$个值的平均值与单个值同分布，对所有$n$都成立。@ex:slaw-cauchy-means个连续值的移动平均，在$10\,000$个值之后的分散程度与一个值之后相同，且不会稳定下来。
:::

::: solution exr:chf-lattice
如果$X \in a + \frac{2\pi}{t_0} \mathbb{Z}$几乎必然成立，则$t_0 X \in t_0 a + 2\pi \mathbb{Z}$，因此$e^{it_0 X} = e^{it_0 a}$几乎必然成立且$\lvert \varphi_X(t_0) \rvert = 1$。

反之，设$\varphi_X(t_0) = e^{i\theta}$。则$\mathbb{E}[e^{i(t_0 X - \theta)}] = e^{-i\theta} \varphi_X(t_0) = 1$，取实部得$\mathbb{E}[1 - \cos(t_0 X - \theta)] = 0$。变量$1 - \cos(t_0 X - \theta)$至少为$0$，所以它几乎必然等于$0$。于是$t_0 X - \theta \in 2\pi \mathbb{Z}$几乎必然成立，且$X \in a + \frac{2\pi}{t_0} \mathbb{Z}$成立，其中$a = \theta / t_0$。
:::

::: solution exr:chf-not-cf
有$g'(t) = -4t^3 e^{-t^4}$和$g''(t) = (16 t^6 - 12 t^2) e^{-t^4}$，所以$g''(0) = 0$。如果$g = \varphi_X$，则由@exr:chf-second-derivative得$\mathbb{E} X^2 = -g''(0) = 0$。所以$X = 0$几乎必然成立，且$\varphi_X = 1$。但$g(1) = e^{-1} \ne 1$。
:::

::: solution exr:chf-atoms-sum
1. 设$X'$是$X$的独立副本。由@exr:chf-conjugate，$X - X'$的特征函数为$\lvert \varphi \rvert^2$。由@prop:chf-atoms在$a = 0$处，极限为$\mathbb{P}(X - X' = 0) = \mathbb{P}(X = X')$。由Tonelli定理（@thm:fub-tonelli），关于$(X, X')$的乘积分布，
$$ \mathbb{P}(X = X') = \int \mu(\{x\}) \, d\mu(x) = \sum_a \mu(\{a\})^2 , $$
因为除可数个原子外$\mu(\{x\}) = 0$。
2. 平方和为$0$当且仅当没有原子。对于伯努利分布，$1 - 2p(1 - p)(1 - \cos t)$在$[-T, T]$上的平均值趋于$1 - 2p(1 - p) = p^2 + (1 - p)^2$，即两个质量的平方和。对于标准正态分布，$\lvert \varphi \rvert^2 = e^{-t^2}$的积分为有限值$\sqrt{\pi}$，所以极限为$0$。
:::

::: solution exr:chf-levy-uniform
1. $\lvert \varphi_n(t) - \varphi_n(s) \rvert \le \mathbb{E} \lvert e^{i(t - s)X_n} - 1 \rvert$，其中$X_n$服从分布$\mu_n$。在$\{ \lvert X_n \rvert \le a \}$上，$\lvert e^{iy} - 1 \rvert \le \lvert y \rvert$（由@prop:chf-taylor-bound，取$n = 0$）至多为$a \lvert t - s \rvert$。在其他地方，差值至多为$2$。
2. 设$\varepsilon > 0$。序列$\mu_n$是相对紧的，因此由@thm:wconv-prokhorov的第2部分，它是紧的。选$a$，使得对所有$n$有$\mu_n(\{ \lvert x \rvert > a \}) \le \varepsilon$，且$\mu(\{ \lvert x \rvert > a \}) \le \varepsilon$。选$[-K, K]$中的有限网格$s_1, \ldots, s_N$，间距为$\varepsilon / a$。对$t \in [-K, K]$及其最近的网格点$s$，对$\varphi_n$和$\varphi$应用第1部分，得
$$ \lvert \varphi_n(t) - \varphi(t) \rvert \le 3\varepsilon + \lvert \varphi_n(s) - \varphi(s) \rvert + 3\varepsilon \le 6\varepsilon + \max_j \lvert \varphi_n(s_j) - \varphi(s_j) \rvert . $$
有限网格上的最大值趋近于$0$，根据@thm:chf-levy-continuity的第一部分。所以$\sup_{[-K, K]} \lvert \varphi_n - \varphi \rvert \le 7\varepsilon$对大的$n$成立。
:::

::: solution exr:chf-mgf-moments
1. 固定$t_0$和$y$，使$\lvert y \rvert < h$。由@prop:chf-taylor-bound取$x = yX$，得$\big\lvert e^{iyX} - \sum_{k \le n} (iyX)^k / k! \big\rvert \le \lvert yX \rvert^{n+1}/(n + 1)!$。乘以$e^{it_0 X}$，其模为$1$，再取期望。由@thm:chf-moments的第1部分，$\mathbb{E}[(iX)^k e^{it_0 X}] = \varphi_X^{(k)}(t_0)$，所以
$$ \Big\lvert \varphi_X(t_0 + y) - \sum_{k=0}^{n} \frac{\varphi_X^{(k)}(t_0)}{k!} y^k \Big\rvert \le \frac{\lvert y \rvert^{n+1} m_{n+1}}{(n + 1)!} \le C \Big( \frac{\lvert y \rvert}{h} \Big)^{n+1} \to 0 . $$
2. $Y$的矩满足同样形式的条件。当$k$为偶数时，$\mathbb{E} \lvert Y \rvert^k = \mathbb{E} X^k \le m_k$。当$k$为奇数时，由$\lvert y \rvert^k \le 1 + y^{k+1}$得$\mathbb{E} \lvert Y \rvert^k \le 1 + m_{k+1} \le 1 + C (k + 1)! \, h^{-k-1}$。除以$k!$后至多为$C' (h/2)^{-k}$，其中$C'$为某个常数，因为$(k + 1) 2^{-k}$有界。所以第1部分对$X$成立，也对$Y$成立，只要用$h/2$代替$h$。两者都有$\varphi^{(k)}(0) = i^k \mathbb{E} X^k$，所以在$(-h/2, h/2)$上$\varphi_X = \varphi_Y$。证明@prop:chf-mgf-uniqueness的步骤把等式推广到$\mathbb{R}$，再由@thm:chf-uniqueness完成证明。
3. 对于标准正态分布，$m_{2j} = (2j)!/(2^j j!)$和$m_{2j+1} = \sqrt{2/\pi} \, 2^j j!$。在两种情况下$m_k \le k!$，因此$C = h = 1$成立。对于对数正态分布，$m_k = e^{k^2/2}$，且对每一个$h > 0$都有$e^{k^2/2} h^k / k! \to \infty$，如@chk:chf-mgf所示。因此不存在常数$C$和$h$。
:::

::: solution exr:chf-polya-general
1. 两边都是连续的偶函数，在$[0, \infty)$上分段线性，拐点在$s_j$处，并且在$[s_m, \infty)$上均为$0$。函数$\sum_j c_j (s_j - t)_+$在$(s_{j-1}, s_j)$上的斜率为$-\sum_{l \ge j} c_l$。$g$在那里的斜率也相同，因为$g$在$s_m$之后的斜率为$0$，且斜率在每个$s_l$处增加$c_l$。所以两个函数相等，且$c_j (s_j - t)_+ = c_j s_j (1 - t/s_j)_+$。在$t = 0$处，$\sum_j c_j s_j = g(0) = 1$。数$c_j$至少为$0$，因为$g$是凸的。
2. 在递增点上对凸的非增函数作线性插值，所得斜率非减，且至多为$0$。若$g(m) > 0$，则最后的斜率为负：若某区间上斜率为$0$，则由凸性，其后$g$保持为正常数，这与$g(t) \to 0$矛盾。所以延拓到$0$，最后斜率变为$0$是增加。因此$g_m$如第1部分。固定$t \ge 0$，当$m$足够大时，$t$位于$[0, m]$中相邻的两个网格点$k/m$和$(k + 1)/m$之间，$g_m(t)$位于$g(k/m)$和$g((k + 1)/m)$之间。由连续性，两者都趋于$g(t)$。
3. 由@prop:chf-polya的第1部分和第3部分，由$\nu = \sum_j c_j s_j \delta_{s_j}$，每个$g_m$都是特征函数。它们逐点收敛于$g$，它在$0$处连续。由@thm:chf-levy-continuity，$g$是特征函数。对于$t > 0$上的$g(t) = e^{-t^a}$，$g'(t) = -a t^{a-1} e^{-t^a} < 0$和$g''(t) = a t^{a-2} e^{-t^a} (a t^a + 1 - a) \ge 0$，对于$0 < a \le 1$。因此$g$是凸的且递减的，其极限为$0$。
:::

::: solution exr:chf-second-derivative
1. $\varphi(h) + \varphi(-h) = 2 \mathbb{E}[\cos hX]$，这就给出了该恒等式。令$\psi(h) = \varphi(h) + \varphi(-h) - 2$为一个实值函数，在$\psi(0) = 0$处附近满足$\psi'(h) = \varphi'(h) - \varphi'(-h)$和$0$。由于
$$ \frac{\psi'(h)}{2h} = \frac12 \Big( \frac{\varphi'(h) - \varphi'(0)}{h} + \frac{\varphi'(-h) - \varphi'(0)}{-h} \Big) \to \varphi''(0) , $$
由洛必达法则可得$\psi(h)/h^2 \to \varphi''(0)$。
2. 变量$2(1 - \cos hX)/h^2$至少为$0$，并且当$h \to 0$时趋近于$X^2$，因为$1 - \cos y = y^2/2 + o(y^2)$。沿序列$h_n \to 0$应用 Fatou 引理，可得$\mathbb{E} X^2 \le \liminf \mathbb{E}[2(1 - \cos h_n X)/h_n^2] = -\varphi''(0)$。所以$\mathbb{E} X^2 < \infty$，再由@thm:chf-moments可得$\varphi''(0) = -\mathbb{E} X^2$。
:::

::: solution exr:chf-levy-1925
阅读指南。莱维的书中给出了形如@thm:chf-inversion的反演公式，端点处各取一半质量。该书中的连续性定理要求特征函数在每个有界区间上一致收敛，并由此推出分布律收敛。请核对原文的具体表述。@thm:chf-levy-continuity的形式只要求逐点收敛，以及极限函数在$0$处连续。这个条件更强：连续函数在$[-K, K]$上的一致极限是连续的，所以他的条件蕴含着这里的条件。由@exr:chf-levy-uniform可知，此时在有界区间上也是一致收敛的。莱维在后来的工作中证明了这个更强的形式。
:::

::: solution exr:chf-cramer-wold-1936
阅读指南。本文证明：所有投影$\langle t, X \rangle$的分布律确定了$\mathbb{R}^d$上的一个分布律。本文还证明：所有投影依分布收敛，就能推出向量依分布收敛。证明过程用到恒等式$\varphi_X(t) = \varphi_{\langle t, X \rangle}(1)$，如同@thm:chf-cramer-wold中从第 2 步到第 3 步那样，还用到$\mathbb{R}^d$上的特征函数连续性定理。本章的证明改用坐标的紧性和@thm:wconv-prokhorov来代替该连续性定理，因此只需用到$\mathbb{R}^d$中的唯一性定理。
:::

::: solution exr:chf-three-uniforms
1. $U_1 + U_2 + U_3$的密度$f_3$是$f_3(x) = \int_{x-1}^{x} f_2(y) \, dy$，其中$f_2$是三角密度。在$[0, 1]$上，$f_3(x) = \int_0^x y \, dy = x^2/2$。在$[1, 2]$上，$f_3(x) = \int_{x-1}^{1} y \, dy + \int_1^x (2 - y) \, dy = -x^2 + 3x - \frac32$。在$[2, 3]$上，$f_3(x) = \int_{x-1}^{2} (2 - y) \, dy = (3 - x)^2/2$。
2. 兰兰的程序用了$20\,000$个梯形步长和$61$个在$[-0.5, 3.5]$上的点。最大的误差是$T = 5$时的$0.00842$、$T = 20$时的$0.00099$、$T = 100$时的$0.00002$。在$x = 0.5$、$1$和$1.5$处，$T = 100$给出$0.125$、$0.5$和$0.75$，这些都是精确值。
3. $\lvert (e^{it} - 1)/(it) \rvert \le 2/\lvert t \rvert$，所以$\lvert \varphi(t) \rvert \le 8/\lvert t \rvert^3$，且切割成本至多为$\frac{1}{2\pi} \cdot 2 \int_T^\infty 8 t^{-3} \, dt = \frac{4}{\pi T^2}$。对于$T$的三个取值，这个成本分别是$0.0509$、$0.0032$和$0.00013$，都高于测得的间隙。对于两个均匀分布，间隙分别为$0.10449$、$0.03320$和$0.00633$。三个均匀分布的密度连续，且其导数也连续，它的特征函数按$1/t^3$衰减，而不是按$1/t^2$衰减。密度越光滑，衰减越快，切割成本也越小。
:::

::: solution exr:chf-lean
两部分分别是`charFun_zero`，它给出`μ.real Set.univ`，并用 simp 引理`probReal_univ`化简为$1$；以及`norm_charFun_le_one`：

```lean
open MeasureTheory

example (μ : Measure ℝ) [IsProbabilityMeasure μ] (t : ℝ) :
    charFun μ 0 = 1 ∧ ‖charFun μ t‖ ≤ 1 :=
  ⟨by simp [charFun_zero], norm_charFun_le_one t⟩
```
:::
