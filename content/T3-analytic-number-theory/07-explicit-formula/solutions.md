---
title: 答案与解法
---

## 自我检测

::: answer chk:anxf-opening
1. 周期是$\frac{2\pi}{100} = 0.0628$。振幅是$\frac{2}{|\rho|} = 0.0200$乘以$\sqrt x$。
2. 一个周期是乘以因子$e^{0.4445} = 1.56$，以及$20.05 \cdot 1.56 = 31.3$。
3. 如同$x^{0.9}$：它的大小是$\frac{2 x^{0.9}}{|\rho|}$。
:::

::: answer chk:anxf-perron
1. 这个界是$\frac{2}{80 \pi \log 2} = 0.0115$。表中的实际差值是$0.0052$。
2. 这里$a_n = 1$，所以这个和统计了数$1, \dots, 6$以及$7$的一半。结果是$6\frac12$。
3. 令$u = xv$。于是$\int_0^\infty w(\frac ux) \, u^{s - 1} \, du = x^s \, W(s)$。
:::

::: answer chk:anxf-counting
1. $S(30)$接近$3 - 3.5647 = -0.5647$。
2. 它因光滑部分在$\gamma_1$与$\gamma_2$之间的增长而下降。在$\gamma_2$处，它向上跳跃，跳跃量等于零点的阶。
3. 主要项是$\frac{10}{\pi} \log \frac{1009 \cdot 10}{2\pi e} = 20.3$。因此大约有$20$个零点，误差为$O(\log 10090)$。
:::

::: answer chk:anxf-local
1. 根据定理，$N(T + 1) - N(T)$是光滑部分的增长量加上$S(T + 1) - S(T) + O(\frac1T)$。光滑部分的导数是$\frac{1}{2\pi} \log \frac{T}{2\pi}$，所以每一部分都是$O(\log T)$。
2. 和$\sum_\rho \frac{1}{s - \rho}$不绝对收敛，因为$\sum \frac{1}{|\rho|}$发散。第二个分式使各项小至$\frac{1}{|\rho|^2}$。
3. 余切在$-4$处有极点。这是平凡零点，而$\frac{\zeta'}{\zeta}$本身也有极点。
:::

::: answer chk:anxf-explicit
1. 数$6$不是素数幂，所以左边是$\psi(6) = \log 60$。在$7$处，它位于跳跃的中点，为$\log 60 + \frac12 \log 7$。
2. 读者需取$T = 5000$的情形：这里$\frac xT = 0.02$小于距离$0.5$。对于$T = 50$，它是$2$。
3. 由@prop:anxf-mellin-inversion中的界$|W(s)| \le \frac{C_w}{|s(s + 1)|}$。它使零点上的求和以及直线上的积分绝对收敛。
:::

::: answer chk:anxf-error
1. $O\big( x \exp(-c' (\log x)^{2/3}) \big)$.
2. 取$\eta = 0.1$和$T = x^{0.1}$，或任意更大的$T \le x$。误差是$O(x^{0.9} \log^2 x)$。
3. 于是$\eta$约为$\frac{c}{\log x}$，而$x^{-\eta} = e^{-c}$是一个常数。界是$O(x \log^2 x)$，这比平凡界更差。
:::

::: answer chk:anxf-characters
1. 我们丢掉了素数幂$2, 4, 8, 3, 9$。所以差值是$-(3 \log 2 + 2 \log 3) = -\log 72 = -4.28$。
2. 和$\sum_{|\gamma_\rho| \le 1} \frac1\rho$以及误差项的一部分。两者都来自$-\frac{L'}{L}(0, \chi)$。没有$\log x$的项，因为$a = 1$。
3. 其中一个零点可能是接近$1$的异常零点$\beta_1$。它的项的大小为$x^{\beta_1}$，可能远大于$\sqrt x$。
:::

::: answer chk:anxf-riemann
1. @eq:anxf-difference-integral中的积分在$\sigma > 0.6$时收敛。因此没有零点满足$\sigma > 0.6$，由对称性，没有非平凡零点满足$\sigma < 0.4$。
2. 在第一步中，若零点在$(\frac12, 1)$上，它会是实奇点，兰道引理会使证明在此处止步。在第二步中，若在$\frac12$处有零点，它会改变留数$c$。
3. 没有值得注意的内容。主要项是$\frac{x}{\varphi(x)}$，误差项更大。该类至多包含一个数$n \le x$，所以左边至多为$\log x$。
:::

::: answer chk:anxf-computing
1. $\zeta$的辐角在$|\zeta|$小时可能变化很快。与$|\zeta|$成比例的步长可使$\frac wv$保持在以$1$为中心、半径为$\frac12$的圆盘中。
2. 计数给出$N(100) = 29$，所以少了两个零点。它们可能是位于网格两点之间线段上的一对相邻零点，也可能是位于直线外的一对零点。更细的网格可以判定。
3. @eq:anxf-truncated中的误差项没有显式常数。所以输出没有被证明与$\psi_0(x)$的距离。
:::

## 练习题

::: solution exr:anxf-kernel-one
在线段$s = b + it$上，$ds = i \, dt$。所以值是
$$ \frac{1}{2\pi} \int_{-T}^T \frac{b - it}{b^2 + t^2} \, dt = \frac1\pi \arctan \frac Tb , $$
因为奇部相互抵消。当$T \to \infty$时，反正切趋于$\frac\pi2$，值趋于$\frac12$。对于$b = 1$和$T = 5$，我们得到$\frac{1.3734}{\pi} = 0.4372$，如表所示。
:::

::: solution exr:anxf-residues
在$0$处，函数$\frac{x^s}{s}$的留数为$1$，且$-\frac{\zeta'}{\zeta}$是全纯的。该留数为$-\frac{\zeta'}{\zeta}(0) = -\log 2\pi$。在$-2k$处，ζ函数有单零点，所以$-\frac{\zeta'}{\zeta}$的留数为$-1$。乘积的留数为$-\frac{x^{-2k}}{-2k} = \frac{x^{-2k}}{2k}$。

当$x = 2$时，前三项是$\frac18 + \frac1{64} + \frac1{384} = 0.143229$。全部之和为$-\frac12 \log \frac34 = 0.143841$。
:::

::: solution exr:anxf-amplitudes
振幅是 $\frac{2}{|\rho|} = \frac{2}{\sqrt{1/4 + \gamma_\rho^2}}$，周期是 $\frac{2\pi}{\gamma_\rho}$。

| 零点 | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 振幅 | $0.0657$ | $0.0607$ | $0.0532$ | $0.0489$ | $0.0462$ | $0.0417$ | $0.0402$ |
| 周期 | $0.2065$ | $0.1908$ | $0.1672$ | $0.1536$ | $0.1450$ | $0.1309$ | $0.1262$ |
:::

::: solution exr:anxf-unbounded
假设对所有$T \ge 0$，有$N(T + 1) - N(T) \le C$。对$T = 0, 1, \dots, n - 1$将这些不等式相加。那么对每个$n$，有$N(n) \le Cn$。但由@thm:anxf-riemann-von-mangoldt和@prop:anxf-s-bound，$\frac{N(n)}{n}$等于$\frac{1}{2\pi} \log \frac{n}{2\pi e} + O\big( \frac{\log n}{n} \big)$，且该式趋于无穷大。
:::

::: solution exr:anxf-perron-mobius
这里$F(s) = \frac{1}{\zeta(s)}$，$|a_n| \le 1$，$b < 3$，且$x^b = ex$。我们估计@eq:anxf-perron-clean的三个部分。

- 第一个和至多为$\zeta(b) \le 1 + \frac{1}{b - 1} = 1 + \log x$。这一部分是$O\big( \frac{x \log x}{T} \big)$。
- 在第二个和中，$x$每侧最近的整数最多为$1$。每侧其余的整数距离$x$至少为$1, 2, 3, \dots$，它们贡献的总和最多为$\frac xT \sum_{j \le x} \frac1j = O\big( \frac{x \log x}{T} \big)$。
- 最后一部分至多为$\frac1T$。

也 $|M(x) - A_0(x)| \le \frac12$。所以
$$ M(x) = \frac{1}{2\pi i} \int_{b - iT}^{b + iT} \frac{x^s}{s \, \zeta(s)} \, ds + O\Big( \frac{x \log x}{T} + 1 \Big) . $$
:::

::: solution exr:anxf-log-mean
系数$a_n = \frac{\Lambda(n)}{n}$具有级数$-\frac{\zeta'}{\zeta}(s + 1)$，该级数在$\sigma > 0$处绝对收敛。由@eq:anxf-perron-limit结合$b = 1$可知左边为$\frac{1}{2\pi i} \int -\frac{\zeta'}{\zeta}(s + 1) \frac{x^s}{s} \, ds$。这些就是留数。

- 在$0$附近我们有$-\frac{\zeta'}{\zeta}(s + 1) = \frac1s - \gamma + O(|s|)$和$\frac{x^s}{s} = \frac1s + \log x + O_x(|s|)$。乘积的留数是$\log x - \gamma$。
- 在$s = \rho - 1$处，每份$\rho$都是$-\frac{x^{\rho - 1}}{\rho - 1}$。
- 在$s = -2k - 1$处是$-\frac{x^{-2k - 1}}{-2k - 1} = \frac{x^{-2k - 1}}{2k + 1}$。

积分向左移动，如同@thm:anxf-explicit的证明所示。在良好高度$\pm T_1$处，水平边给出$O_x\big( \frac{\log^2 T_1}{T_1} \big)$。在$\sigma = -U$处，偶数$U$的左侧趋向于$0$，当$U \to \infty$成立时。$O(\log T)$个零点带有$T < |\gamma_\rho| \le T_1$，产生至多$\frac1T$大小的项。对于$T \to \infty$，所有这些误差消失。作为验证，当$x = 20.5$时，左侧为$2.4749$，且$10$对零点对给出$2.4942$。
:::

::: solution exr:anxf-psi-integral
左边是$\sum_{n \le x} \Lambda(n)(x - n)$，因为每个$n$从$t = n$数到$t = x$。

*核。* 因为$\frac{1}{s(s + 1)} = \frac1s - \frac{1}{s + 1}$，@lem:anxf-perron-kernel对$y > 0$成立
$$ \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} \frac{y^s}{s(s + 1)} \, ds = \delta(y) - \frac{\delta(y)}{y} = \max\Big( 0, 1 - \frac1y \Big) . $$
这个积分绝对收敛。代入$y = \frac xn$，乘以$x \Lambda(n)$，并加到$n$上：
$$ \int_1^x \psi(t) \, dt = \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} -\frac{\zeta'}{\zeta}(s) \, \frac{x^{s + 1}}{s(s + 1)} \, ds . $$

*留数。* 在$1$处为$\frac{x^2}{2}$，在$\rho$处为$-\frac{x^{\rho + 1}}{\rho(\rho + 1)}$，在$0$处为$-x \log 2\pi$。在$-1$处，因子$\frac{1}{s(s + 1)}$的留数为$-1$，因此得到$\frac{\zeta'}{\zeta}(-1)$。在$-2k$处得到$-\frac{x^{1 - 2k}}{(-2k)(1 - 2k)} = -\frac{x^{1 - 2k}}{2k(2k - 1)}$。

*其他边。* 在合适高度处的水平边给出$O_x\big( \frac{\log^2 T_1}{T_1^2} \big)$。在$\sigma = -U$上，当奇数$U \ge 3$时，被积函数为$O\big( x^{1 - U} \frac{\log 2|s|}{|s|^2} \big)$，其积分在$U \to \infty$时趋于$0$。对零点的求和绝对收敛，因为$\sum |\rho|^{-2} < \infty$。

作为验证，取 $x = 20.5$。左边是 $175.4695$。右边有 $10$ 对零，为 $175.5991$，其中 $\frac{\zeta'}{\zeta}(-1) = 1.985054$。
:::

::: solution exr:anxf-square-sum
1. 由@eq:anzf-b-sum和@eq:anzf-b-value得$2 \sum_\rho \operatorname{Re} \frac1\rho = -2B = 2 + \gamma - \log 4\pi$。若$\beta_\rho = \frac12$，则$2 \operatorname{Re} \frac1\rho = \frac{2\beta_\rho}{|\rho|^2} = \frac{1}{|\rho|^2}$。
2. 设 $R = \sum_{|\gamma_\rho| > T} 2 \operatorname{Re} \frac1\rho$。由第1部分及假设 $R = a - \sum_{|\gamma_\rho| \le T} \frac{1}{|\rho|^2}$。零点 $1 - \bar\rho$ 与 $\rho$ 具有相同的高度和相同的阶数。因此，我们可以将 $2 \operatorname{Re} \frac1\rho$ 替换为两个实部的和：
$$ R = \sum_{|\gamma_\rho| > T} \Big( \frac{\beta_\rho}{\beta_\rho^2 + \gamma_\rho^2} + \frac{1 - \beta_\rho}{(1 - \beta_\rho)^2 + \gamma_\rho^2} \Big) \ge \sum_{|\gamma_\rho| > T} \frac{1}{1 + \gamma_\rho^2} . $$
对于$|\gamma_\rho| > T$，最后一项至少为$\frac{1}{\gamma_\rho^2} \big( 1 + \frac{1}{T^2} \big)^{-1}$。
3. $(1 + 10^{-6})(0.0461914 - 0.0442601) = 0.0019313$。这个界要求直到$1000$的所有零点都在线上。第7.9节对此做了验证。
:::

::: solution exr:anxf-mobius-error
设$c$为@prop:anzr-bounds、$2 \le T$、$\sigma_1 = 1 - \frac{c}{2 \log(T + 2)}$和$b = 1 + \frac{1}{\log x}$的常数。取具有$\sigma_1 \le \sigma \le b$和$|t| \le T$的矩形。由命题可知，对于$|t| \ge 2$，函数$\zeta(s)$无零点；对于$|t| \le 2$，也无零点（由@prop:anzf-no-low-zero可知）。在$s = 1$处，函数$\frac{1}{\zeta(s)}$有一个零点，而非极点。因此，$\frac{x^s}{s \, \zeta(s)}$在矩形内是全纯的，右侧边上的积分等于其余三条边上的积分。

- 在水平边$\frac{1}{\zeta(s)} = O(\log T)$和$|x^s| \le ex$上。它们给出$O\big( \frac{x \log T}{T} \big)$。
- 左边$\frac{1}{\zeta(s)}$在$|t| \le 2$内有界，因为这些$s$位于一个不含零点的紧集内。对于$|t| \ge 2$则是$O(\log|t|)$。这一侧给出$O\big( x^{\sigma_1} \big( 1 + \int_2^T \frac{\log t}{t} \, dt \big) \big) = O(x^{\sigma_1} \log^2 T)$。

由@exr:anxf-perron-mobius
$$ M(x) = O\Big( x^{\sigma_1} \log^2 T + \frac{x \log x + x \log T}{T} + 1 \Big) . $$
现在令$T = e^{\sqrt{\log x}}$。当$x \ge 2$时，这个数大于$2$，且$\log(T + 2) \le 2 \log T = 2 \sqrt{\log x}$。因此$x^{\sigma_1} \le x \exp\big( -\frac c4 \sqrt{\log x} \big)$且$\frac xT = x \exp( -\sqrt{\log x} )$。因子$\log x$进入指数中，我们得到每个小于$\frac c4$的常数下结论成立。
:::

::: solution exr:anxf-jump
由@eq:anxf-explicit得$f(x) = x - \log 2\pi - \frac12 \log(1 - x^{-2}) - \psi_0(x)$，其中$x > 1$。前三个项是连续的。设$g$为它们在$p^k$处的值。函数$\psi_0$的左极限是$\psi(p^k) - \log p$，右极限是$\psi(p^k)$，在$p^k$处取两者的平均值。因此$f$在$p^k$处从$g - \psi(p^k) + \log p$降到$g - \psi(p^k)$，且在该处的值是这两个数的平均值。

每个部分和都是连续函数的有限和。如果在$p^k$附近的区间上一致收敛，那么$f$在该处就会连续。但并非如此。
:::

::: solution exr:anxf-landau-sum
设$T_1 \in [T, T + 1]$为一个良好的高度。所有零点都有$|\gamma_\rho| > 14$，因此由留数定理可知，函数$\frac{1}{2\pi i} \frac{\zeta'}{\zeta}(s) x^s$沿矩形的积分等于$\sum_{0 < \gamma_\rho \le T_1} x^\rho$。

*右边。* 在$\sigma = 2$上，级数$\frac{\zeta'}{\zeta}$一致收敛，因而得到
$$ - \frac{1}{2\pi} \sum_{n = 1}^\infty \Lambda(n) \Big( \frac xn \Big)^2 \int_1^{T_1} \Big( \frac xn \Big)^{it} dt . $$
含有$n = x$的项，若有，则为$-\frac{T_1 - 1}{2\pi} \Lambda(x)$。对于$n \neq x$，积分至多为$\frac{2}{|\log(x/n)|}$。这些数值在固定$x$时有界，因此其余各项之和为$O_x(1)$。

*顶部与底部。* 在合适的高度$\frac{\zeta'}{\zeta} = O(\log^2 T)$，因此顶部产生$O_x(\log^2 T)$。底部不依赖于$T$。

*左边。* 在$s = -1 + it$上，我们使用@eq:anxf-left。我们必须将每一项乘以$x^{it}$，并在$[1, T_1]$上积分。

- 余切是一个常数加上 $O(e^{-\pi t})$。结合 $\log 2\pi$ 可得 $O_x(1)$，因为 $\int x^{it} dt$ 有界。
- $-\frac{\zeta'}{\zeta}(2 - it) = \sum \Lambda(n) n^{-2} n^{it}$，且$\int (xn)^{it} dt$至多为$\frac{2}{\log x}$。总和是$O_x(1)$。
- $\frac{\Gamma'}{\Gamma}(2 - it) = \log(2 - it) + O(\frac1t)$由@eq:anzf-digamma得出。其余部分为$O(\log T)$。我们对$\log(2 - it) \, x^{it}$分部积分。边界项为$O_x(\log T)$，新积分最多为$\frac{1}{\log x} \int_1^{T_1} \frac{dt}{t}$。

左边是$O_x(\log T)$。从$T_1$回到$T$需要$O(\log T)$项，每项大小至多为$x$，且为$\frac{T_1 - T - 1}{2\pi} \Lambda(x) = O_x(1)$。这证明了该公式。对于$T = 1000$和$x = 5$，该和的实部是$-252.1$，且为$-\frac{1000}{2\pi} \log 5 = -256.1$。对于$x = 6$，它是$4.8$。
:::

::: solution exr:anxf-half-plane
1. 若$\psi(x) - x = O(x^\theta)$，则@eq:anxf-difference-integral中的积分在$\sigma \ge \theta + \varepsilon$上关于每个$\varepsilon > 0$绝对且一致收敛。因此其值在$\sigma > \theta$上是全纯的。左边在$\zeta(s)$的每一个零点处有一个极点。故不存在满足$\sigma > \theta$的零点，且$\Theta \le \theta$。
2. 取第一部分@prop:anxf-region-to-error中的$T = x$和$\eta = 1 - \Theta$。误差是$O\big( (x^\Theta + 1) \log^2 x \big)$。
3. 仅由第一部分可知$\theta \ge \Theta$是可能的，由第二部分可知每一个$\theta > \Theta$都是可能的。我们知道$\frac12 \le \Theta \le 1$。但截至2026年12月，尚无经过同行评审的$\Theta < 1$的证明。因此，尚未有数$\theta < 1$被证明是可能的。（@sec:anzr-general提及一篇声称$\Theta \le \frac78$的预印本。本答案未使用该内容。）
:::

::: solution exr:anxf-region-from-error
设 $\psi(u) = u + E(u)$ 以 $|E(u)| \le K u e^{-c\sqrt{\log u}}$ 对 $u \ge 2$ 成立。以下常数仅依赖于 $c$ 和 $K$。设 $\tau = |t| + 2$。

1. 含$n \le X$的项至多贡献$\sum_{n \le X} \frac{\Lambda(n)}{n} = O(\log X)$，由@eq:ands-mertens-first得。其余项经部分求和得
$$ \sum_{n > X} \frac{\Lambda(n)}{n^s} = \frac{X^{1 - s}}{s - 1} - \frac{E(X)}{X^s} + s \int_X^\infty \frac{E(u)}{u^{s + 1}} \, du . $$
第一项最多为$\frac{1}{|t|}$，第二项最多为$K$。在最后一个中代入$v = \log u$。它最多为
$$ |s| \, K \int_{\log X}^\infty e^{-c \sqrt v} \, dv = \frac{2 |s| K}{c} \Big( \sqrt{\log X} + \frac1c \Big) e^{-c \sqrt{\log X}} . $$
当$\sqrt{\log X} = \frac2c \log \tau$时，指数为$\tau^{-2}$，且$|s| \le \tau$。因此最后一项为$O\big( \frac{\log \tau}{\tau} \big) = O(1)$。合起来得到$O(\log X) = O(\log^2 \tau) = O(\log^2|t|)$。
2. 设$\rho = \beta_\rho + i\gamma_\rho$为零点且$s = \sigma + i\gamma_\rho$满足$1 < \sigma \le 2$。取@eq:anxf-local-sum的实部。每一项$\operatorname{Re} \frac{1}{s - \rho'}$均为正，而$\rho$项为$\frac{1}{\sigma - \beta_\rho}$。所以
$$ \frac{1}{\sigma - \beta_\rho} \le \operatorname{Re} \frac{\zeta'}{\zeta}(s) + O(\log|\gamma_\rho|) \le C \log^2|\gamma_\rho| . $$
设 $\sigma \to 1$。则 $1 - \beta_\rho \ge \frac{1}{C \log^2|\gamma_\rho|}$。
3. 给出这一误差的区域宽度为$\frac{c_0}{\log|\gamma_\rho|}$。我们只能得到$\frac{c'}{\log^2|\gamma_\rho|}$，它更窄。如果把这个区域用于@prop:anxf-region-to-error，那么$\alpha = 2$给出的指数是$\frac13$，而不是$\frac12$。因此，这条返回的路径会丢失一些信息。
:::

::: solution exr:anxf-short-gaps
设 $m(T) = \frac{T}{2\pi} \log \frac{T}{2\pi e}$。由 @thm:anxf-riemann-von-mangoldt 和 @prop:anxf-s-bound 可知，存在一个 $K$，满足 $|N(T) - m(T)| \le K \log T$ 对于 $T \ge 2$。导数 $m'(T) = \frac{1}{2\pi} \log \frac{T}{2\pi}$ 是递增的，且对于 $T \ge 40$，其值至少为 $\frac{1}{4\pi} \log T$，因为 $40 > 4\pi^2$。设 $C \ge 2$。则 $\log(T + C) \le \log T + \log C$，且对于 $T \ge 40$
$$ N(T + C) - N(T) \ge \frac{C}{4\pi} \log T - K \log T - K \log(T + C) \ge \Big( \frac{C}{4\pi} - 2K \Big) \log T - K \log C . $$
我们选取足够大的$C \ge 41$，使得$\frac{C}{4\pi} - 2K \ge K \log C + 1$成立。那么右边至少为$1$，因为$\log T > 1$。所以$(T, T + C]$包含一个高度。对于$0 \le T < 40$，区间$[T, T + C]$包含高度$40.9187$。
:::

::: solution exr:anxf-mean-square
设$U = \log X$和$g(u) = (\psi(e^u) - e^u) e^{-u/2}$。我们需要$\frac1U \int_{\log 2}^U g(u)^2 \, du$。

*公式。* 对于$\log 2 \le u \le U$，@eq:anxf-truncated取$T = X^2$可得$g(u) = -s(u) + E(u)$，其中
$$ s(u) = \sum_{|\gamma_\rho| \le X^2} \frac{e^{i\gamma_\rho u}}{\rho} , \qquad E(u) = O\Big( u e^{-u/2} + X^{-3/2} \log^2 X \Big) . $$
$E$的第一部分包含常数项、最后一个对数项、含有$\langle x \rangle$的项，以及$\psi$与$\psi_0$的差。所以$\int_{\log 2}^U |E(u)|^2 \, du = O(1)$。

*和的平方。* 函数$s(u)$是实函数。我们将其写成对不同零点的求和，乘上因子$m_\rho$，然后展开$s \bar s$。相等零点的配对给出
$$ (U - \log 2) \sum_{|\gamma_\rho| \le X^2} \frac{m_\rho^2}{|\rho|^2} . $$
对所有零点的级数收敛，因为由@lem:anxf-unit-interval可知$m_\rho = O(\log|\gamma_\rho|)$。对于两个不同的零点，有$\big| \int_{\log 2}^U e^{i(\gamma_\rho - \gamma_{\rho'})u} \, du \big| \le \min\big( U, \frac{2}{|\gamma_\rho - \gamma_{\rho'}|} \big)$。因此除以$U$后，其他配对项至多给出
$$ \sum_{\rho \neq \rho'} \frac{m_\rho m_{\rho'}}{|\rho \rho'|} \min\Big( 1, \frac{2}{U |\gamma_\rho - \gamma_{\rho'}|} \Big) . $$

*这一项趋于$0$。* 对于$U \ge 1$，每一项都不超过它在$U = 1$处的值。我们证明在$U = 1$处的级数收敛。固定$\rho$，其高度为$\gamma_\rho$。满足$n \le |\gamma_{\rho'}| < n + 1$的零点有$O(\log n)$个。其中满足$|\gamma_{\rho'} - \gamma_\rho| \le \frac12 |\gamma_\rho|$的零点之和为$O\big( \frac{\log|\gamma_\rho|}{|\gamma_\rho|} \sum_{j \le |\gamma_\rho|} \frac1j \big)$。更小的零点以及另一种符号的零点之和至多为这么多，更大的零点之和为$O\big( \sum_{n > |\gamma_\rho|} \frac{\log n}{n^2} \big)$。因此，对$\rho'$的求和为$O\big( \frac{\log^2|\gamma_\rho|}{|\gamma_\rho|} \big)$，且$\sum_\rho \frac{\log^2|\gamma_\rho|}{|\gamma_\rho|^2}$收敛。

现在设$\varepsilon > 0$。在$U = 1$处的级数中，有限多项之和与整个级数之和相差小于$\varepsilon$。在含$U$的求和中，这有限多项中的每一项当$U \to \infty$时都趋于$0$。因此当$U$足够大时，整个级数之和小于$2\varepsilon$。

*结尾。* 所以$\frac1U \int |s|^2 \, du$趋于$\sum \frac{m_\rho^2}{|\rho|^2}$。由柯西-施瓦茨不等式，混合项$\frac2U \int |s E| \, du$是$O\big( \frac{1}{\sqrt U} \big)$。若所有零点都是单重的，则由@exr:anxf-square-sum可知极限为$0.0462$。收敛很慢：当$X = 10^6$时，均值仍为$0.156$，因为小的$x$会给积分增加一个有界量。
:::

::: solution exr:anxf-von-mangoldt
阅读笔记。英文的论述见文献@edwards1974第3章。

1. 他取用了哈达玛1893年的论文，其中把$\xi(s)$写成零点上的乘积，并由此得到$\sum |\rho|^{-2}$的收敛性。他证明了满足$T \le \gamma_\rho \le T + 1$的零点个数为$O(\log T)$。这就是我们的@lem:anxf-unit-interval，思路相同：对零点在$\sigma = 2$处求和的实部。
2. 他并没有把一条线向左移过零点。他把零点上的和式写成$\frac{\zeta'}{\zeta}(s)$，放入积分中，然后逐项积分。项$\frac{1}{s - \rho} + \frac1\rho = \frac{s}{\rho(s - \rho)}$通过把@lem:anxf-perron-kernel的积分中的$s$换成$s - \rho$，得到$\frac{x^\rho}{\rho}$。困难的部分是交换求和与极限$T \to \infty$，而这需要短区间内的零点个数。我们的证明在良好高度处也需要同样的计数。它同时对每个$T$给出一个误差项。
3. 用同样的方法可以得到带参数$r \ge 0$的$\sum_{n \le x} \Lambda(n) n^{-r}$的公式，其中$r \neq 1$。各项是$\frac{x^{1 - r}}{1 - r}$、$-\frac{x^{\rho - r}}{\rho - r}$、$\frac{x^{-2k - r}}{2k + r}$和$-\frac{\zeta'}{\zeta}(r)$。现在有$\int_0^\infty n^{-r} \, dr = \frac{1}{\log n}$。因此对$r$积分把左边变成$\sum_{n \le x} \frac{\Lambda(n)}{\log n}$，它统计素数幂$p^k$，权重为$\frac1k$。右边的各项变成了黎曼对数积分。由此可通过莫比乌斯反演得到素数的个数。
:::

::: solution exr:anxf-compute
函数`PsiFromZeros`在`examples/T3/explicit/psi.go`中计算这个和，函数`Heights`在`zeros.go`中求零点。前$300$个零点的高度至多为$541.8$。在文件夹`examples`中运行：

```sh
go test -count=1 -timeout 30m -v -run TestExerciseCompute ./T3/explicit -args -long
```

最大的误差是$4.945$，出现在$x = 823.1$处。这个点在素数$823$的右边$0.1$处，而$\frac12 \log 823 = 3.36$已经是跳跃的一半。在离所有素数幂至少$\frac12$的地方，最大的误差是$4.017$，出现在$x = 823.5$处。在那里$\frac xT = 1.52$。所以锐度$\frac xT$大于$\frac12$，$300$对的求和仍然把$823$处的跳跃看成斜率。对于$x \le 100$，此时$\frac xT < 0.19$，在这个距离上的最大误差是$0.486$。
:::

::: solution exr:anxf-lean
矩形是两个闭区间的乘积，因此是紧集。其中的零点集合就是它与`riemannZetaZeros`的交集。$N(T)$统计了这个有限集合的一部分，每个零点都是有限阶的。

```lean
import Mathlib

open Complex

theorem finite_zeros_in_rectangle (T : ℝ) :
    {s : ℂ | riemannZeta s = 0 ∧ 0 ≤ s.re ∧ s.re ≤ 1 ∧ |s.im| ≤ T}.Finite := by
  have hK : IsCompact (Set.Icc (0 : ℝ) 1 ×ℂ Set.Icc (-T) T) :=
    isCompact_Icc.reProdIm isCompact_Icc
  refine hK.inter_riemannZetaZeros_finite.subset ?_
  rintro s ⟨hs, h0, h1, ht⟩
  exact ⟨⟨⟨h0, h1⟩, abs_le.mp ht⟩, hs⟩
```
:::
