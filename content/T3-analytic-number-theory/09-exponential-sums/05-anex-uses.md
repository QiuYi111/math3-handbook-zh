---
title: 三种应用
---

导数判别法给出了三个问题的结论。

## 临界线上的ζ函数

::: theorem thm:anex-zeta-half (指数六分之一)
对于 $t \ge 2$
$$ \zeta(\tfrac12 + it) = O(t^{1/6} \log t) . $$ {#eq:anex-zeta-half}
:::

::: proof
*第一步：有限和。* 在@lem:anzf-approximation中取$x = t$。项$\frac{x^{1 - s}}{s - 1}$至多为$t^{1/2} \cdot t^{-1} \le 1$，误差为$O(t^{-1/2})$。所以$\zeta(\frac12 + it) = \sum_{n \le t} n^{-1/2 - it} + O(1)$。把和拆成项$n = 1$和若干块$N < n \le \min(2N, t)$，其中$N = 1, 2, 4, \dots$。共有$O(\log t)$块。

*第二步：一个块。* 因子$n^{-1/2}$递减，且至多为$N^{-1/2}$。由分部求和，该块至多为$N^{-1/2} \max_M |\sum_{N < n \le M} n^{-it} |$，其中$M \le 2N$。相位的导数见@ex:anex-zeta-block。当$N \le t^{2/3}$时，用@thm:anex-third-derivative，取$\lambda = \frac{t}{8\pi N^3}$和$R = 8$。该块为$O( N^{1/2} \lambda^{1/6} + \lambda^{-1/6} ) = O( t^{1/6} + N^{1/2} t^{-1/6} ) = O(t^{1/6})$。当$t^{2/3} < N \le t$时，用@thm:anex-second-derivative，取$\lambda = \frac{t}{8\pi N^2}$和$R = 4$。该块为$O( N^{1/2} \lambda^{1/2} + N^{-1/2} \lambda^{-1/2} ) = O( t^{1/2} N^{-1/2} + N^{1/2} t^{-1/2} ) = O(t^{1/6})$。把这$O(\log t)$个块相加。
:::

当$t = 10^5$时，有$|\zeta(\frac12 + it)| = 5.880$和$t^{1/6} = 6.813$。Bourgain证明了对每个$\varepsilon > 0$有$O_\varepsilon(t^{13/84 + \varepsilon})$[@bourgain2017]。Lindelöf猜想认为每个指数$\varepsilon > 0$都是可能的（@fig:anex-exponents）。

::: figure fig:anex-exponents {fig=t3-anex-exponents width=0.9}
指数$\mu$满足$\zeta(\frac12 + it) = O_\varepsilon(t^{\mu + \varepsilon})$：由凸性得$\frac14$，由@thm:anex-zeta-half得$\frac16$，Bourgain得到$\frac{13}{84} = 0.1548$。Lindelöf猜想对应点0。
:::

## 一个没有零点的更广区域

在直线$\sigma = 1$附近，短块和长块的分量一样大。对$N = t^{1/u}$，当$u$很大时，需要一个阶数$k$很高的导数检验。

::: lemma lem:anex-dyadic-power (短块)
设$2 \le N \le t$和$N < N' \le 2N$，其中$N$和$N'$是整数。令$u = \frac{\log t}{\log N}$，则$u \ge 1$。于是
$$ \Big|\sum_{N < n \le N'} n^{-it} \Big| \le 52 \, N^{1 - 2^{-u - 2}} . $$ {#eq:anex-dyadic-power}
:::

::: proof
设$k = \lfloor u \rfloor + 2$和$K = 2^{k - 1}$，则$k \ge 3$和$1 < k - u \le 2$。对$[N, 2N]$上的$f(x) = -\frac{t}{2\pi} \log x$，用@thm:anex-kth-derivative，取$\lambda = \frac{(k - 1)! \, t}{2\pi (2N)^k}$和$R = 2^k$。因为$t = N^u$，有$\lambda \le (k - 1)! \, N^{-1}$和$\frac1\lambda \le 2\pi \, 2^k \, N^2$。$(k - 1)!$和$2\pi \, 2^k$都不超过$4^{K - 1}$（当$k = 3$时，三个数是2、50.3和64）。所以它们的$2K - 2$次根不超过2。此外，$R^{2/K} = 2^{2k/K} \le 2^{3/2} \le 3$。定理给出界$36 N^{1 - \frac{1}{2K - 2}} + 16 N^{1 - \frac 2K + \frac{1}{K - 1}}$。这里$\frac2K - \frac{1}{K - 1} = \frac{K - 2}{K (K - 1)} \ge \frac{1}{2K - 2}$，因为$K \ge 4$。所以和的绝对值至多为$52 N^{1 - \frac{1}{2K - 2}}$。最后，$\frac{1}{2K - 2} \ge \frac{1}{2K} = 2^{-k} \ge 2^{-u - 2}$。
:::

::: theorem thm:anex-littlewood (兰兰)
存在常数$c > 0$，使得$\zeta(\sigma + it) \neq 0$对$t \ge 3$成立，并且
$$ \sigma \ge 1 - c \, \frac{\log\log t}{\log t} . $$ {#eq:anex-littlewood}
:::

::: proof
记$L = \log t$，$v = \log\log t$，$\theta(t) = \frac{v^2}{L}$。

*第一步：$\sigma \ge 1 - \theta(t)$和大的$t$时的$\zeta(s) = O(\log^2 t)$。* 当$\sigma \ge 2$时，有$|\zeta(s)| \le \zeta(2)$。设$1 - \theta(t) \le \sigma \le 2$。和上一个证明一样，用@lem:anzf-approximation取$x = t$得到$\zeta(s) = \sum_{n \le t} n^{-s} + O(1)$，共有$O(L)$块。块$N = 1$为$O(1)$。当$2 \le N \le t$时，分部求和和@lem:anex-dyadic-power给出块的界$52 \, N^{1 - \sigma - 2^{-u - 2}} \le 52 \exp(\frac Lu (\theta(t) - 2^{-u - 2}))$。如果$2^{-u - 2} \ge \theta(t)$，这个界至多为52。否则，$2^{u + 2} > \frac{L}{v^2}$，所以$u > \frac{v - 2 \log v}{\log 2} - 2 \ge v$对$v \ge 30$成立，因为$\frac{1}{\log 2} > 1.44$。此时块至多为$52 \exp(\frac{L\theta}{u}) \le 52 \, e^v = 52 \log t$。$O(\log t)$块的和为$O(\log^2 t)$。

*第二步：@thm:anzr-general-region的假设。* 由第一步，存在常数$C \ge 1$，使得当$t \ge t_0$且$\sigma \ge 1 - \theta(t)$时，$|\zeta(\sigma + it)| \le e^{\varphi(t)}$成立，其中$\varphi(t) = 2v + C$。取$t_0 \ge t_1$足够大，使得$v \ge 30$对$t \ge t_0$成立。则$\varphi$递增，且$\varphi \ge 1$。函数$\theta = v^2 e^{-v}$在$v \ge 2$时递减，且$\theta \le \frac12$。此外，$\log\frac1\theta = v - 2 \log v \le \varphi$。

*第三步：区域。* 当$t \ge t_0 + 1$时，没有$\sigma \ge 1 - \frac{1}{5600} \cdot \frac{\theta(2t + 1)}{\varphi(2t + 1)}$的零点。设$v_1 = \log\log(2t + 1) \ge v \ge 1$。则$\varphi(2t + 1) \le (2 + C) v_1$和$\log(2t + 1) \le 2L$，所以$\frac{\theta(2t + 1)}{\varphi(2t + 1)} \ge \frac{v_1}{(2 + C) \log(2t + 1)} \ge \frac{v}{2 (2 + C) L}$。这就证明了当$t \ge t_0 + 1$时@eq:anex-littlewood成立，常数为$c$。当$3 \le t \le t_0 + 1$时，只有有限个零点$\beta + i\gamma$，并且由@thm:anzr-zeta得$\beta < 1$。把$c$取得更小，就能把这些零点排除在区域之外。
:::

常数$c$是有效的，但很小。这个区域比@thm:anzr-zeta的区域宽$\log\log t$倍。Vinogradov和Korobov找到了更宽的区域（@sec:anzr-general）。

## 锯齿函数

设$\{x\} = x - \lfloor x \rfloor$，$b(x) = \{x\} - \frac12$。把$\lfloor x \rfloor$换成$x - \frac12$时，误差是$b(x)$。它的傅里叶级数不一致收敛，所以我们像@fig:anex-sawtooth那样，使用在$b(x)$上下方的三角多项式。

::: figure fig:anex-sawtooth {fig=t3-anex-sawtooth width=0.95}
函数$b(x)$，以及@lem:anex-sawtooth中的多项式$A^-$（虚线）和$A^+$：左边次数为5，$K = 5$；右边次数为20，$K = 10$。
:::

::: lemma lem:anex-sawtooth (锯齿函数)
设$K, D \ge 1$为整数。存在实三角多项式$A^{\pm}(x) = \sum_{|k| \le D} c_k^{\pm} e(kx)$，对所有$x$有$A^-(x) \le b(x) \le A^+(x)$，并且
$$ c_0^{\pm} = \pm \Big( \frac{1}{2K} + \frac{K}{\pi^2 D} \Big) , \qquad |c_k^{\pm}| \le \min\Big( \frac{1}{2\pi |k|} , \frac{K}{2\pi^2 k^2} \Big) \quad (k \neq 0) . $$ {#eq:anex-sawtooth}
因此，对实数$x_1, \dots, x_M$，
$$ \Big|\sum_{n = 1}^M b(x_n) \Big| \le \frac MK + \sum_{k = 1}^\infty \min\Big( \frac1k , \frac{K}{k^2} \Big) \Big|\sum_{n = 1}^M e(k x_n) \Big| . $$ {#eq:anex-sawtooth-sum}
:::

::: proof
当$u \ge 0$时，有$b(x) - b(x - u) = u - (\lfloor x \rfloor - \lfloor x - u \rfloor) \le u$。对$0 \le u \le \frac1K$取平均：
$$ b(x) \le \frac{1}{2K} + K \int_0^{1/K} b(x - u) \, du = \frac{1}{2K} + K \Big( \beta(x) - \beta(x - \tfrac1K) \Big) , \qquad \beta(x) = \frac{\{x\}^2 - \{x\}}{2} + \frac{1}{12} . $$
函数$\beta$在整数之间连续，且$\beta' = b$，并有$\beta(x) = \sum_{k \neq 0} \frac{e(kx)}{4\pi^2 k^2}$（由@lem:anzf-bernoulli-fourier得）。所以最后一项是$\sum_{k \neq 0} c_k e(kx)$，其中$c_k = \frac{K}{4\pi^2 k^2} (1 - e(-\frac kK))$。括号内的数至多为2，也至多为$\frac{2\pi |k|}{K}$。满足$|k| > D$的各项之和至多为$\frac{K}{\pi^2} \sum_{k > D} \frac{1}{k^2} \le \frac{K}{\pi^2 D}$。把这个数并入常数项。这就是$A^+$。由$b(x + u) \le b(x) + u$同样可得$A^-$。

对于@eq:anex-sawtooth-sum，将不等式$x = x_n$相加，令$D \to \infty$。数字$k$和$-k$给出共轭和。
:::

::: lemma lem:anex-fractional-sum (光滑函数的锯齿状波动)
设$l \le m$和$N \ge m - l + 1$为整数，$\lambda > 0$和$R \ge 1$。设$g$在$[l, m]$上二阶可导，且满足$\lambda \le g'' \le R\lambda$，或满足$\lambda \le -g'' \le R\lambda$。则
$$ \sum_{n = l}^m b(g(n)) = O_R(N \lambda^{1/3} + \lambda^{-1/2}) . $$ {#eq:anex-fractional-sum}
:::

::: proof
对于$\lambda \ge 1$，界限是显然的。设$\lambda < 1$和$K = \lceil \lambda^{-1/3} \rceil$。由@thm:anex-second-derivative得$\sum_n e(k g(n)) = O_R(N (k\lambda)^{1/2} + (k\lambda)^{-1/2})$。将此代入@eq:anex-sawtooth-sum。由于$\sum_{k \le K} k^{-1/2} + K \sum_{k > K} k^{-3/2} = O(K^{1/2})$且$\sum k^{-3/2}$收敛，得到$O_R(\frac NK + N (K\lambda)^{1/2} + \lambda^{-1/2})$。其中$\frac1K \le \lambda^{1/3}$和$K\lambda \le 2\lambda^{2/3}$。
:::

## 除数问题与圆问题

::: theorem thm:anex-divisor (沃罗诺伊、谢尔平斯基)
设$r_2(n)$为满足$u^2 + v^2 = n$的整数对$(u, v)$的个数。对于$x \ge 2$
$$ \sum_{n \le x} \tau(n) = x \log x + (2\gamma - 1) x + O(x^{1/3} \log x) , \qquad \sum_{0 \le n \le x} r_2(n) = \pi x + O(x^{1/3}) . $$ {#eq:anex-divisor}
:::

::: proof
*第 1 步：因数。* 设$w = \sqrt x$。双曲线法（@lem:ands-hyperbola）和$\lfloor y \rfloor = y - \frac12 - b(y)$给出
$$ \sum_{n \le x} \tau(n) = 2 \sum_{n \le w} \Big\lfloor \frac xn \Big\rfloor - \lfloor w \rfloor^2 = 2x \sum_{n \le w} \frac1n - 2 \sum_{n \le w} b\Big( \frac xn \Big) - \lfloor w \rfloor - \lfloor w \rfloor^2 . $$
由@thm:anzf-euler-maclaurin$\sum_{n \le w} \frac1n = \log w + \gamma - \frac{b(w)}{w} + O(w^{-2})$。又有$\lfloor w \rfloor + \lfloor w \rfloor^2 = (\lfloor w \rfloor + \frac12)^2 - \frac14 = (w - b(w))^2 - \frac14$。项$2w \, b(w)$相消，除数问题的误差为$-2 \sum_{n \le w} b(\frac xn) + O(1)$。$n \le x^{1/3}$在最后一项和中最多贡献$x^{1/3}$。其余$n$位于$O(\log x)$个区间中，从$N$到$\min(2N, w)$。在这些区间上，$g(u) = \frac xu$满足$\frac{x}{4N^3} \le g''(u) \le \frac{2x}{N^3}$。由@lem:anex-fractional-sum，取$\lambda = \frac{x}{4N^3}$和$R = 8$，每一区间为$O(x^{1/3} + (N^3 / x)^{1/2})$。第二项至多为$x^{1/4}$，因为$N \le \sqrt x$。

*第 2 步：圆。* 这个和统计的是$\mathbb{Z}^2$在半径为$w$的圆盘内的点数。坐标轴上有$1 + 4 \lfloor w \rfloor$个点，另有$4Q$个点，其中$Q$统计的是坐标满足$m, n \ge 1$的点。设$v = \frac{w}{\sqrt2}$和$g(u) = \sqrt{x - u^2}$。两个坐标中有一个不超过$v$，所以
$$ Q = 2 \sum_{1 \le n \le v} \lfloor g(n) \rfloor - \lfloor v \rfloor^2 = 2 \sum_{1 \le n \le v} g(n) - 2 \sum_{1 \le n \le v} b(g(n)) - \lfloor v \rfloor - \lfloor v \rfloor^2 . $$
在$[0, v]$上，导数$g'$单调，且绝对值不超过 1。分部求和给出
$$ \sum_{1 \le n \le v} g(n) = \int_0^v g(u) \, du - b(v) g(v) + b(0) g(0) + \int_0^v b(u) g'(u) \, du = \frac{\pi x}{8} + \frac{v^2}{2} - v \, b(v) - \frac w2 + O(1) . $$
这里第一个积分是扇形与三角形的面积之和，第二个积分通过分部积分得到$O(1)$。如同步骤1一样，$\lfloor v \rfloor + \lfloor v \rfloor^2 = v^2 - 2v \, b(v) + O(1)$。因此$Q = \frac{\pi x}{4} - w - 2 \sum b(g(n)) + O(1)$，点的个数是$1 + 4 \lfloor w \rfloor + 4Q = \pi x - 8 \sum b(g(n)) + O(1)$。由于$-g''(u) = x (x - u^2)^{-3/2}$位于$\frac1w$与$\frac{3}{w}$之间，由@lem:anex-fractional-sum结合$\lambda = \frac1w$和$N \le w$可得$O(w^{2/3} + w^{1/2}) = O(x^{1/3})$。
:::

当$x = 10^{10}$时，除数误差为 622.6，圆的误差为$-1078.9$，而$x^{1/3} = 2154.4$，$x^{1/4} = 316.2$。@fig:anex-divisor-error显示出更小的误差随$x$的变化。

::: figure fig:anex-divisor-error {fig=t3-anex-divisor-error width=0.95}
误差$\Delta(x) = \sum_{n \le x} \tau(n) - x \log x - (2\gamma - 1) x$在$x \le 10^5$时的变化，曲线为$\pm x^{1/3}$（虚线）和$\pm x^{1/4}$。最高峰出现在因数较多的数处。
:::

人们预期两个问题中的界都是$O_\varepsilon(x^{1/4 + \varepsilon})$，且指数不能低于$\frac14$。Huxley 用$\log x$的幂证明了指数$\frac{131}{416} = 0.3149$[@huxley2003]。

::: check chk:anex-uses
1. 在@thm:anex-zeta-half的证明中，取哪个$N$时，在两个检验中一个区间的界都约为$t^{1/6}$？
2. 设$t = N^{5.5}$。证明@lem:anex-dyadic-power用的是哪一种阶$k$的估计，该引理从中省去了$N$的多少次幂？
:::
