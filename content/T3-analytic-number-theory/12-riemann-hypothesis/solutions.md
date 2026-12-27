---
title: 答案与解法
---

## 自测

::: answer chk:anrh-opening
1. 点$0.6 - 100i$、$0.4 - 100i$和$0.4 + 100i$也会是零点。
2. 一个不在直线上的零点会有一个等高的第二个零点，这样就会少两个零点。所以漏掉的零点在直线上，而且是单零点。函数$Z$在那里变号。在两个同号的相邻点之间，零点的个数是偶数。所以程序在某处留了空缺，比如在区间的一端。
:::

::: answer chk:anrh-equivalents
1. 积分至多为$C \int_1^\infty x^{-\sigma - 1/2} \, dx = \frac{C}{\sigma - \frac12}$。如果$\frac12 + i\gamma$是$m$重零点，左边在$s = \sigma + i\gamma$时会按$(\sigma - \frac12)^{-m}$增长，$\sigma \to \frac12$。所以$m = 1$。
2. 第 1 步的界只给出$\frac{1}{\zeta(s)} = O_\delta(|t|^A)$，其中某个固定数值$A$。这时新的竖直边将是$O(x^{1/2 + \varepsilon + A})$。
3. $\sigma(12) = 1 + 2 + 3 + 4 + 6 + 12 = 28$。@eq:anrh-robin的右边是$19.45$，所以不等式不成立，但$12$不超过 5040。@eq:anrh-lagarias的右边是$28.32$，其中$H_{12} = 3.1032$，所以这个不等式成立。
:::

::: answer chk:anrh-hardy
1. 积分是$22.615 + 8.924 = 31.539$。$Z$的积分是$22.615 - 8.924 = 13.691$。如果$Z$不变号，这两个数的模就相等。
2. 第 5 步。对于不变号的实函数，$\int |Z| = \big| \int Z \big|$；而实连续函数变号就意味着有零点。对复函数这两条都不成立。
3. $F'(t) = \frac12 \log \frac{t}{2\pi} - \log n$是$0$在$t = 2\pi n^2$。所以这些是具有$T \le 2\pi n^2 \le 2T$的$n$。
:::

::: answer chk:anrh-density
1. $2\pi (0.8 - 0.5) = 1.885$.
2. 然后 $P = 1$ 和 $f = \zeta - 1$。@eq:anrh-density-balance中的第一项是 $T \log^4 T$，我们不保留 $T$的幂。
3. $3(3 + 5\sigma) = 15(2 - \sigma)$给出$30\sigma = 21$，所以$\sigma = \frac{7}{10}$。
:::

::: answer chk:anrh-short
1. 在第2步中，积分的上界为$1 - \eta$。在$\sigma = 1$附近，密度估计允许有$\log^6 T$个零点。若零点满足$\beta_\rho$足够接近1，则它贡献$x^{\beta_\rho - 1} \approx 1$，而这一贡献不趋于$0$。
2. 由$1 - \frac1A$得$\theta > \frac{7}{12}$和$\theta > \frac{17}{30}$。
3. 每一个$\theta > 1 - \frac{0.1}{6.4} = \frac{63}{64} = 0.984375$。
:::

::: answer chk:anrh-lindelof
1. 凸性给出$\mu_\zeta(\frac34) \le \frac{1}{12}$。因此$\mu_\zeta(\frac14) = \frac14 + \mu_\zeta(\frac34) \le \frac13$。
2. 该引理需要$\sigma \ge \frac12 + 2\delta$，其常数依赖于$\delta > 0$。在$\sigma = \frac12$处，函数$\log \zeta$存在奇点。函数$\mu_\zeta$的连续性弥补了这一缺口。
:::

::: answer chk:anrh-turing
1. $N(g_n) = 1 + n$.
2. $N(1000)$是648或649。在第二种情况下，少了一个零点。该零点位于直线上，且为单零点，因为不在直线上的零点成对出现，且高度相同。因此，该列表尚未被证明是完整的。
3. $2 + \frac15 \log x_m$除以$x_m - x_0$，它的增长速度比这个长度慢。
:::

::: answer chk:anrh-consequences
1. 如果最小非二次剩余是$n = ab$，且满足$1 < a, b < n$，那么$a$和$b$都是二次剩余，$n$也是。
2. 在第2步中，对于$\chi_0$，函数$\frac{L'}{L}$在$1$处有极点，由此得到主项$y$。于是比较式两边一致。
3. 这没有一项成立，即使在黎曼假设下也是如此。该定理讨论的是$|\alpha| < 1$下的$F(\alpha, T)$，而密度需要所有$\alpha$。
:::

::: answer chk:anrh-computing
1. 这个界限$U = 650.0475$并不排除$N(1000) = 650$。
2. 在这一对之上，列表有$K \le N(T) - 2$个条目。该界限满足$U \ge N(T) \ge K + 2$，对所有点$x_j$成立。因此，@alg:anrh-turing的第3步永远不会返回“完成”，我们必须采用更小的步长进行搜索。
:::

## 练习题

::: solution exr:anrh-four-points
设$\rho = \beta + i\gamma$。由@eq:anzf-negative知，带状区域内没有实零点，所以$\gamma \neq 0$。$\rho$与$1 - \bar\rho = 1 - \beta + i\gamma$的高度为$\gamma$，$\bar\rho$与$1 - \rho$的高度为$-\gamma$。两个高度相同的数相等，当且仅当$\beta = \frac12$。因此，当$\beta = \frac12$时有两个数，否则有四个数。
:::

::: solution exr:anrh-modulus
对于$\rho = \beta + i\gamma$，我们有$|\rho|^2 - |1 - \rho|^2 = \beta^2 - (1 - \beta)^2 = 2\beta - 1$。它等于$0$当且仅当$\beta = \frac12$。
:::

::: solution exr:anrh-robin-values
对于$5040$，这个例子给出$19\,344 > 19\,237.1$。对于$10\,080 = 2^5 \cdot 3^2 \cdot 5 \cdot 7$，我们有$\sigma = 63 \cdot 13 \cdot 6 \cdot 8 = 39\,312$，而右边是$39\,877.5$。所以，当$10\,080$时该不等式成立。当$5040$时该不等式不成立，但罗宾判别法只讨论$n > 5040$。这两个数都不能否定该假设。
:::

::: solution exr:anrh-sign-change
在$a$和$b$之间，函数$Z$有有限个零点。如果$Z$在每个零点处都保持不变号，那么$Z(a) Z(b) > 0$。所以$Z$在某个$t$处变号。在这个$t$附近，有$Z(u) = (u - t)^m g(u)$且$g(t) \neq 0$，而$m$是奇数。由于$Z(u) = e^{i\vartheta(u)} \zeta(\frac12 + iu)$且$\vartheta$解析，$m$就是$\zeta$的零点$\frac12 + it$的阶。偶阶零点不会变号。目前没有已知的这种零点。
:::

::: solution exr:anrh-lcm
由@exr:cheb-lcm的第4部分，对整数$n \ge 2$有$\psi(n) = n + O(\sqrt n \log^2 n)$。这也就是$x = n$的第2部分。反过来，设$x \ge 2$且$n = \lfloor x \rfloor$。则$\psi(x) = \psi(n)$且$|x - n| < 1$。所以$\psi(x) = x + O(1) + O(\sqrt x \log^2 x)$。同样的论证对$O_\varepsilon(n^{1/2 + \varepsilon})$也成立。
:::

::: solution exr:anrh-liouville
$\lambda(n) = \sum_{d^2 \mid n} \mu(\frac{n}{d^2})$的两边都是积性函数。对于$n = p^k$，和为$\sum_{2j \le k} \mu(p^{k - 2j})$；当$k$为偶数时它是$1$，当$k$为奇数时它是$-1$。对$n \le x$求和得到第一个公式。对第二个公式，代入它：
$$ \sum_{d \le \sqrt x} \mu(d) L\Big( \frac{x}{d^2} \Big) = \sum_{d, e} \mu(d) M\Big( \frac{x}{d^2 e^2} \Big) = \sum_{m \le \sqrt x} M\Big( \frac{x}{m^2} \Big) \sum_{d \mid m} \mu(d) = M(x) . $$
如果其中一个函数是$O_\varepsilon(x^{1/2 + \varepsilon})$，那么另一个函数最多是$\sum_{d \ge 1} \big( \frac{x}{d^2} \big)^{1/2 + \varepsilon} = \zeta(1 + 2\varepsilon) \, x^{1/2 + \varepsilon}$的常数倍。现在使用@thm:anrh-mobius。
:::

::: solution exr:anrh-hardy-interval
设 $H = T^a \le T$。在第一步中，主项现在是 $H$，误差项不变：$\int_T^{T+H} |Z| \, dt \ge H - O(T^{1/2})$。步骤3和4中的界对 $[T, 2T]$ 的每一个子区间都成立，因此 $\int_T^{T+H} Z \, dt = O(T^{7/8})$。若 $Z$ 没有符号变化，则 $T^a = O(T^{7/8})$。这在 $a > \frac78$ 和较大的 $T$ 时为假。所以每一个 $a$ 满足 $\frac78 < a < 1$ 都成立。区间 $[T, 2T]$ 包含至少 $\frac12 T^{1 - a}$ 个没有公共点的这样的子区间。因此存在某个 $c_a > 0$，使得 $N_0(T) \ge c_a T^{1 - a}$，即几乎 $T^{1/8}$。
:::

::: solution exr:anrh-few-zeros
取$f = \zeta$、$a = \frac12 + \frac\delta2$、$b = 3$和$T_1 = 2$。设$T_2$是$[T, T + 1]$中一个不是零点高度的数。我们计数的每个零点对@eq:anrh-littlewood左边至少贡献$2\pi \cdot \frac\delta2$。在右边，对数函数是凹函数，所以詹森不等式和@thm:anzf-mean-square给出
$$ \int_2^{T_2} \log |\zeta(a + it)| \, dt \le \frac{T_2 - 2}{2} \log\Big( \frac{1}{T_2 - 2} \int_2^{T_2} |\zeta(a + it)|^2 \, dt \Big) = O_\delta(T) . $$
在$\sigma = 3$上我们有$\big| \log |\zeta| \big| \le \log \zeta(3)$，这给出$O(T)$。@prop:anxf-s-bound的证明显示了$\arg \zeta(\sigma + iT_2) = O(\log T)$对$\frac12 \le \sigma \le 3$成立。因此右边是$O_\delta(T)$，且$N(\frac12 + \delta, T) = O_\delta(T)$。由于$N(T)$涉及$\frac{T}{2\pi} \log T$，几乎所有的零点位于$\frac12 + \delta$左侧。
:::

::: solution exr:anrh-density-exponent
选择$a$与$1 - \theta < a < \frac1A \le \frac12$，并选择$T = x^a$。命题@thm:anrh-hoheisel的第1步不变。在第2步中，具有$\beta_\rho \le \frac12$的零点贡献$O(x^{a - 1/2} \log x) = o(1)$。数$N(\frac12, T) x^{-1/2}$有相同的上界。在积分中
$$ N(u, T) \, x^{u - 1} = O\big( x^{-(1 - Aa)(1 - u)} \log^B T \big) , \qquad 1 - Aa > 0 . $$
所以第二项是$O_a\big( x^{-(1 - Aa)\eta} \log^B T \big)$。在Vinogradov和Korobov的研究区域中，$\eta \log x$至少为$c'' (\log T)^{1/3} (\log\log T)^{-1/3}$，因此$x^{-(1 - Aa)\eta}$小于每个$\frac{1}{\log T}$的幂。第4步不变。对于$A = \frac{12}{5}$，我们得到每一个$\theta > \frac{7}{12}$。
:::

::: solution exr:anrh-lindelof-density
*第一步：凸函数。* 设$F$在$\frac12 \le \sigma \le 2$上全纯，且满足$F(s) = O(\frac{1}{1 + t^2})$。傅里叶变换理论给出$F(\sigma + it) = \int g(u) e^{(\sigma + it)u} \, du$，对所有$\sigma$存在一个函数$g$。因此$I(\sigma) = \int |F(\sigma + it)|^2 \, dt = 2\pi \int |g(u)|^2 e^{2\sigma u} \, du$，且$\log I(\sigma)$由霍尔德不等式可知是凸函数。

*第2步：两个均方值。* 取
$$ F(s) = f(s) \, \frac{s - 1}{s + 1} \, \exp\Big( \Big( \frac{s - \frac32 iT}{T} \Big)^2 \Big) , \qquad f = \zeta P - 1 , \quad X = T . $$
分数消除了$\zeta$的极点。最后一个因子在$T - 1 \le t \le 2T + 1$上从下方有界，并且在$|t| \ge 4T$上快速衰减。在$\sigma = \frac12$上，林德洛夫假设给出$\zeta = O_\varepsilon((1 + |t|)^\varepsilon)$，函数$P$在长度为$V \ge T$的区间上的平均平方值为$O(V \log T)$，由@thm:anls-mean-value得到。因此$I(\frac12) = O_\varepsilon(T^{1 + 2\varepsilon})$。在$\sigma_2 = 1 + \frac{1}{\log T}$上，有$f = \sum_{n > T} c_n n^{-s}$，其中$|c_n| \le \tau(n)$成立。平均值定理给出
$$ I(\sigma_2) = O\Big( \sum_{n > T} \frac{\tau(n)^2}{n^{2\sigma_2}} (T + n) \Big) = O\big( \zeta(1 + \tfrac{2}{\log T})^4 \big) = O(\log^4 T) . $$

*第三步：在行之间。* 对于$\frac12 \le \sigma_0 \le 1$，凸性给出$I(\sigma_0) \le I(\frac12)^\lambda I(\sigma_2)^{1 - \lambda}$与$\lambda = \frac{\sigma_2 - \sigma_0}{\sigma_2 - \frac12} \le 2(1 - \sigma_0) + \frac{2}{\log T}$。所以$\int_{T-1}^{2T+1} |f(\sigma_0 + it)|^2 \, dt = O_\varepsilon(T^{2(1 - \sigma_0) + 3\varepsilon})$。

*第4步：零点。* 对于$\sigma \ge \frac12 + \frac{1}{\log T}$代入$\sigma_0 = \sigma - \frac{1}{\log T}$。证明@thm:anrh-density中的第2、4和5步适用于$X = T$。在那里，直线$\sigma = 3$贡献了$O(T^{-3} \log^2 T)$。因此每个块有$O_\varepsilon(T^{2(1 - \sigma) + 4\varepsilon})$个零点。对于更小的$\sigma$，所有零点的上界$O(T \log T)$就足够了。这是对所有$\sigma$的密度假设。英格拉姆用$\mu_\zeta(\frac12) \le c$做了同样的事情，并得到了$A = 2 + 4c$[@ingham1937]。
:::

::: solution exr:anrh-least-prime
设 $x = C \varphi(q)^2 \log^4 q$ 与 $C \ge 10$。由于 $\varphi(q)^2 \ge \frac q2$ 和 $\log^4 2 > 0.23$，我们有 $x \ge q$。素数幂 $p^k \le x$ 与 $k \ge 2$ 对 $\psi(x; q, a)$ 贡献 $O(\sqrt x)$。所以
$$ \sum_{p \le x, \ p \equiv a \, (q)} \log p = C \varphi(q) \log^4 q + O\big( \sqrt C \, \varphi(q) \log^2 q \, \log^2 x \big) . $$
这里 $\log x = O\big( (1 + \log C) \log q \big)$。因此误差与主项的商是 $O\big( (1 + \log C)^2 / \sqrt C \big)$。对于较大的绝对值 $C$，它小于 1，且和为正数。
:::

::: solution exr:anrh-moments
设$0 < \eta \le \min(\sigma - \frac12, \frac12)$，且$\sigma - \eta \neq 1$，并设$1 \le t \le T$。由梅林反演公式$e^{-u} = \frac{1}{2\pi i} \int \Gamma(w) u^{-w} \, dw$，在$\operatorname{Re} w = 2$上成立。所以
$$ D(s) = \sum_{n = 1}^\infty \frac{d_k(n)}{n^s} \, e^{-n/N} = \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} \Gamma(w) \, \zeta(s + w)^k N^w \, dw . $$
将直线移至$\operatorname{Re} w = -\eta$，其中$\operatorname{Re}(s + w) \ge \frac12$。位于$w = 0$的极点给出$\zeta(s)^k$。函数$\zeta^k$在$w = 1 - s$处的极点给出$O(N e^{-t})$，因为$\Gamma$在高阶上衰减如$e^{-\pi |\operatorname{Im} w|/2}$。在新直线上，$\zeta(s + w) = O_\varepsilon((t + |w| + 1)^\varepsilon)$由林德勒夫假设和@prop:anrh-growth-exponent得到。因此$\zeta(s)^k = D(s) + E(s)$满足$E(s) = O_\varepsilon(N^{-\eta} T^\varepsilon + N e^{-t})$。

对于$N = T^{1/4}$我们得到$\int_1^T |E|^2 \, dt = O(T^{1 - \eta/2 + 2\varepsilon} + T^{1/2}) = o(T)$。现在@thm:anls-mean-value给出
$$ \int_1^T |D(\sigma + it)|^2 \, dt = \sum_{n = 1}^\infty \frac{d_k(n)^2}{n^{2\sigma}} \, e^{-2n/N} (T + O(n)) . $$
由于$d_k(n) = O_\varepsilon(n^\varepsilon)$，含有$O(n)$的项相加得到$O(N^{1 + \varepsilon}) = o(T)$。其余部分是$T \big( \sum d_k(n)^2 n^{-2\sigma} + o(1) \big)$，因为该级数在$2\sigma > 1$时收敛。Cauchy 与 Schwarz 不等式对$D \bar E$完成了证明。
:::

::: solution exr:anrh-hardy-theta
1. 设 $\Lambda(s) = \pi^{-s/2} \Gamma(\frac s2) \zeta(s)$，则 $H(t) = \Lambda(\frac12 + it)$。此函数为实数且为偶函数。我们代入 $e^{-u} = \frac{1}{2\pi i} \int \Gamma(w) u^{-w} \, dw$，其中包含 $u = \pi n^2 z$ 和 $w = \frac s2$。对 $n$ 的求和为
$$ \omega(z) = \frac{1}{4\pi i} \int_{2 - i\infty}^{2 + i\infty} \Lambda(s) \, z^{-s/2} \, ds \qquad (z > 0) . $$
将直线移动到$\sigma = \frac12$。位于$1$处的极点留数为 1，给出$\frac12 z^{-1/2}$。由于$H(t)$在除去$t$的幂次后，衰减速度与$e^{-\pi |t|/4}$相同，所以等式两边在$\operatorname{Re} z > 0$上全纯。对于$z = e^{2i\alpha}$，有$z^{-1/4 - it/2} = e^{-i\alpha/2} e^{\alpha t}$，且
$$ \omega(e^{2i\alpha}) = \tfrac12 e^{-i\alpha} + \frac{e^{-i\alpha/2}}{4\pi} \int_{-\infty}^\infty H(t) \, e^{\alpha t} \, dt . $$
最后一个积分是$2 \int_0^\infty H(t) \cosh(\alpha t) \, dt$。乘以$2\pi e^{i\alpha/2}$，并使用$\pi e^{-i\alpha/2} = 2\pi \cos\frac\alpha2 - \pi e^{i\alpha/2}$。

2. 设$\theta = 1 + 2\omega$。由于$e^{-\pi i n^2} = (-1)^n$，故有$\omega(i + \delta) = 2\omega(4\delta) - \omega(\delta)$。所以$\frac12 + \omega(i + \delta) = \theta(4\delta) - \frac12 \theta(\delta)$。由$\theta(\delta) = \delta^{-1/2} \theta(\frac1\delta)$，这正是我们要的$\frac12 \delta^{-1/2} \big( \theta(\frac{1}{4\delta}) - \theta(\frac1\delta) \big)$。对于$\alpha = \frac\pi4 - \kappa$，有$e^{2i\alpha} = i e^{-2i\kappa} = i + \delta$，并满足$\delta = 2\kappa + O(\kappa^2)$。所以$\operatorname{Re} \frac1\delta \to \infty$与$\frac{1}{2\kappa}$类似，而$\omega(\frac{1}{4\delta})$以指数速度趋于零。$\alpha$中的函数及其各阶导数，当$\alpha \to \frac\pi4$时趋于$0$。

3. 对第1部分关于$2n$求导$\alpha$次，令$\alpha \to \frac\pi4$。若$H$在$t \ge T_0$上符号一致，则单调收敛性允许将积分号移入极限：
$$ \int_0^\infty H(t) \, t^{2n} \cosh\frac{\pi t}{4} \, dt = (-1)^{n + 1} \, 2\pi \, 4^{-n} \cos\frac\pi8 \qquad (n = 0, 1, 2, \dots) . $$
假设 $H \ge 0$ 对于 $t \ge T_0$，且取 $n$ 为偶数。右边为负数，所以
$$ \int_{T_0}^\infty H(t) \, t^{2n} \cosh\frac{\pi t}{4} \, dt \le \int_0^{T_0} |H(t)| \, t^{2n} \cosh\frac{\pi t}{4} \, dt \le K \, T_0^{2n} $$
$K$与$n$无关。但左边至少为$m \, (2T_0)^{2n}$，其中$m > 0$是$H(t) \cosh\frac{\pi t}{4}$在$[2T_0, 2T_0 + 1]$上的积分。当$n$足够大时，这不成立。若$H \le 0$在$t \ge T_0$上成立，取$n$为奇数。因此$H$符号无限次变化，$Z$也如此。
:::

::: solution exr:anrh-log-zeta-sharp
设$0 < \varepsilon \le 1 - \sigma$。采用@lem:anrh-log-zeta的证明中的第2步，取$\delta < \frac\varepsilon4$，它也小于$\frac12(\sigma - \frac12)$。当$\sigma_1 \to \infty$时，数$\lambda$趋于$2(1 + \delta - \sigma) = 2 - 2\sigma + 2\delta$。所以存在某个固定的$\sigma_1$，使得$\lambda \le 2 - 2\sigma + \varepsilon$成立。那么$M_2 \le M_1^{1 - \lambda} M_3^\lambda$，取常数$M_1$和$M_3 = O_\delta(\log t)$，就得到$t$足够大时的结论。对于有界范围内的$t$，该函数有界。
:::

::: solution exr:anrh-argument
设 $L = \log t$，因此 $y = \sqrt L$ 和 $\log y = \frac12 \log\log t$。只需考察那些不是零点高度的大的 $t$。在假设下
$$ f(\sigma) = \sum_\rho \frac{\sigma - \frac12}{(\sigma - \frac12)^2 + (t - \gamma_\rho)^2} . $$

*第1部分。* 对于$u > 0$，积分$\frac{1}{2\pi i} \int u^w w^{-2} \, dw$在$\operatorname{Re} w = 2$上是$\max(\log u, 0)$。所以题中的积分给出$\sum_n \Lambda(n) k(n) n^{-s}$，其中当$n \le y$时$k(n) = 1$，当$y \le n \le y^2$时$k(n) = \frac{\log(y^2/n)}{\log y}$，当$n > y^2$时$k(n) = 0$。将直线移至$\operatorname{Re}(s + w) = -\frac12$，此处$\frac12 < \sigma \le 2$。在$w = 0$处的留数为$-\frac{\zeta'}{\zeta}(s)$。函数$\zeta$的极点给出$O(\frac{y}{t^2})$。在新直线上，$|y^w| \le \frac1y$和$\frac{\zeta'}{\zeta}(s + w) = O(\log(t + |w|))$，因此积分是$O(\frac Ly)$。所以
$$ -\frac{\zeta'}{\zeta}(s) = \sum_{n \le y^2} \frac{\Lambda(n) k(n)}{n^s} + \sum_\rho \frac{y^{2(\rho - s)} - y^{\rho - s}}{(\rho - s)^2 \log y} + O(\sqrt L) . $$

*第2部分。* 对$\rho$求和的每一项至多为$\frac{2 y^{1/2 - \sigma}}{\log y} \cdot \frac{1}{|\rho - s|^2}$。所以该和至多为$\frac{2 y^{1/2 - \sigma}}{(\sigma - \frac12) \log y} f(\sigma)$。在$\sigma_1$处，它是$e^{-2} f(\sigma_1)$。对$n$的求和是$O\big( \sum_{n \le y^2} \Lambda(n) n^{-1/2} \big) = O(y)$。当$s_1 = \sigma_1 + it$时，有$\big| \frac{\zeta'}{\zeta}(s_1) \big| \le e^{-2} f(\sigma_1) + O(\sqrt L)$。@eq:anzf-log-derivative的实部与斯特林公式给出
$$ f(\sigma_1) = \tfrac12 L + \operatorname{Re} \frac{\zeta'}{\zeta}(s_1) + O(1) \le \tfrac12 L + e^{-2} f(\sigma_1) + O(\sqrt L) . $$
所以 $f(\sigma_1) = O(L)$。商 $\frac{f(\sigma)}{\sigma - 1/2}$在 $\sigma$中递减。因此对于 $\sigma_1 \le \sigma \le 2$，对 $\rho$的求和至多为 $y^{1/2 - \sigma} f(\sigma_1) = O(y^{1/2 - \sigma} L)$。

*第3部分。* 我们有$\pi S(t) = -\int_{1/2}^\infty \operatorname{Im} \frac{\zeta'}{\zeta}(\sigma + it) \, d\sigma$，而关于$\sigma \ge 2$的部分是$O(1)$。对于$\sigma_1 \le \sigma \le 2$，这三项给出
$$ O\Big( \sum_{n \le y^2} \frac{\Lambda(n)}{\sqrt n \, \log n} \Big) + O\Big( \frac{L}{\log y} \Big) + O(\sqrt L) = O\Big( \frac{L}{\log L} \Big) . $$
设 $a = \sigma_1 - \frac12 = \frac{2}{\log y}$。对于 $\frac12 < \sigma \le \sigma_1$，令 $v = \sigma - \frac12$，并与 $s_1$ 比较。由 @eq:anzf-log-derivative
$$ \operatorname{Im} \frac{\zeta'}{\zeta}(s) = \operatorname{Im} \frac{\zeta'}{\zeta}(s_1) - \sum_\rho \frac{(t - \gamma_\rho)(a^2 - v^2)}{(v^2 + (t - \gamma_\rho)^2)(a^2 + (t - \gamma_\rho)^2)} + O(1) . $$
第一项是$O(L)$，它在长度为$a$的区间上的积分为$O(\frac{L}{\log L})$。对每个零点，$\int_0^\infty \frac{|t - \gamma|}{v^2 + (t - \gamma)^2} \, dv = \frac\pi2$。所以该和至多贡献$\frac\pi2 \sum_\rho \frac{a^2}{a^2 + (t - \gamma_\rho)^2} = \frac\pi2 \, a \, f(\sigma_1) = O(\frac{L}{\log L})$。
:::

::: solution exr:anrh-montgomery
1. $\int_0^\infty e^{-2v} (e^{iuv} + e^{-iuv}) \, dv = \frac{1}{2 - iu} + \frac{1}{2 + iu} = \frac{4}{4 + u^2}$。取$u = \gamma - \gamma'$时，二重和是
$$ \int_{-\infty}^\infty e^{-2|v|} \, \Big| \sum_{0 < \gamma \le T} T^{i\alpha\gamma} e^{i\gamma v} \Big|^2 \, dv \ge 0 . $$
$\gamma$与$\gamma'$的交换使$\alpha$变为$-\alpha$，但不改变总和。

2. 这是一项阅读任务。提纲如下。在$\alpha = 0$附近，函数$F(\alpha, T)$有一个峰值，其积分为1，但固定$\alpha \neq 0$时的极限看不出这一点。将$F$乘以$\frac1\lambda \max\big( 0, 1 - \frac{|\alpha|}{\lambda} \big)$，其中$0 < \lambda < 1$，然后积分。这个峰值给出$\frac1\lambda$，而$|\alpha|$给出$\frac\lambda3$。另一边是关于零点对的求和，权重为$\big( \frac{\sin x}{x} \big)^2 \frac{4}{4 + (\gamma - \gamma')^2} \ge 0$，其中$x = \frac{\lambda}{2} (\gamma - \gamma') \log T$。满足$\gamma = \gamma'$的零点对给出$\sum_\rho m_\rho$，其中$m_\rho$是$\rho$的阶，每个零点按它的阶计数。因此$\sum_\rho m_\rho \le \big( \frac1\lambda + \frac\lambda3 + o(1) \big) N(T)$。当$\lambda \to 1$时，上界为$\frac43 N(T)$。由于当$m_\rho \ge 2$时$2 - m_\rho \le 0$，单零点的个数至少为$\sum_\rho (2 - m_\rho) \ge \big( \frac23 - o(1) \big) N(T)$。
:::

::: solution exr:anrh-compute
| $T$ | 符号变化至 $T$ | $x_m$ | $U$ |
| --- | --- | --- | --- |
| 200 | 79 | 210 | 79.8075 |
| 300 | 138 | 315 | 138.6915 |
| 1000 | 649 | 1010 | 649.8188 |

每行都有$U < K + 1$，所以列表是完整的。当$T = 1000$时，点$x_m = 1005$给出 650.0475，离零点太近。程序包`examples/T3/critical`包含这些程序。其他点$x_j$位于$T$以上相邻零点之间。
:::

::: solution exr:anrh-lean
在 Mathlib 中，该命题有两个例外：平凡零点$s = -2(n + 1)$和点$s = 1$。前者的实部为负，后者的实部为 1。所以这两个点都不在开带内。

```lean
import Mathlib

theorem re_eq_half (h : RiemannHypothesis) {s : ℂ} (hs : riemannZeta s = 0)
    (h0 : 0 < s.re) (h1 : s.re < 1) : s.re = 1 / 2 := by
  refine h s hs ?_ ?_
  · rintro ⟨n, rfl⟩
    norm_num at h0
    have := n.cast_nonneg (α := ℝ)
    linarith
  · rintro rfl
    simp at h1
```
:::
