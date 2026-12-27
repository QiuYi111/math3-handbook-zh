---
title: 答案与解法
---

## 自我检测

::: answer chk:anbv-opening
1. 两个类别是1和5，分别有11和12个素数。期望值是14.54，最大误差是3.54。
2. 模$q$的各类素数的个数之和等于具有$p \nmid q$的素数个数$p \le x$。共有$\varphi(q)$类，因此期望数值之和为$\operatorname{li}(x)$。
:::

::: answer chk:anbv-reduction
1. 模 8 有四个特征。主特征的导子是 1，满足$\chi(3) = \chi(7) = -1$的特征的导子是 4。其余两个是本原的。
2. 这里 $\chi^* = 1$，因此每一个素数的幂 $p \mid q$都会对差值贡献 $\log p$，且符号相同。
3. 左边是$\frac12 + \frac12 + \frac16 + \frac14 = 1.417$。右边是$\frac12 (1 + 1 + \frac12 + \frac12) = 1.5$。它们在$q = 9$方面不同，因为$\varphi(9) = 6 > \varphi(3)^2$。
:::

::: answer chk:anbv-mean-value
1. 项是$10^{12}$、$10^{10} \cdot 10^3 = 10^{13}$和$10^6 \cdot 10^6 = 10^{12}$。其中第二个最大。
2. 在第4步和第5步中，它对非主特征使用了波利亚-维诺格拉多夫不等式。在所有用到筛法的步骤中，特征都必须是本原的。
3. 对于$U = 1$，最大的项是$xQ$和$x^{1/2} Q^2$。对于$Q = x^\delta$，带有$0 < \delta \le \frac12$的情况，这比$x Q^2$好一个因子$Q$。但在下一节中我们除以$Q$，而$x$对一个块来说就不够了。
:::

::: answer chk:anbv-theorem
1. $B = 8$. 对于$x = e^{400}$我们有$\sqrt x = e^{200}$和$400^8 = e^{47.9}$，所以$Q \le e^{152}$。
2. @eq:anbv-large-conductors的第一项会是$x L^5$，这超过了平凡界。对于有界个数的特征，大筛法给不出任何结果。
3. 由带有$A = 1$的定理可知，该和为$O\big( \frac{x}{\log x} \big)$。因此，这样的模数有$O\big( \frac{Q}{\sqrt{\log x}} \big)$个。
:::

::: answer chk:anbv-forms
1. 对于$y = 2$，奇数$q$和$a = 2$处有一个质数，期望值为0。因此每个奇数$q$的最大误差至少为1。总计仅为$O(Q) = O(\sqrt x)$。
2. 这里 $r = 1$，且 $d$ 遍历 $1, 2, 3, 4, 6$。总和是 $M(6) + M(3) + M(2) + M(1) + M(1) = -1 - 1 + 0 + 1 + 1 = 0$。定义给出 $\mu(1) + \mu(5) = 0$。
:::

::: answer chk:anbv-mean-square
1. 这些误差是$-2.27$、$-0.27$、$-0.27$和$-2.27$。平方和为10.45。
2. 只有主特征。由特征的正交性，所有其他的$\psi(x, \chi)$都是0。
:::

::: answer chk:anbv-titchmarsh
1. 它们是$(1, 12), (2, 6), (3, 4), (4, 3), (6, 2), (12, 1)$。该公式统计满足$d = 1, 2, 3$的那些。
2. $\frac xd$在这个间隔上的和约为$x \log \frac{\sqrt x}{D_0} = 6x \log L$。这比主项大。素数补上了缺失的因子$\frac 1L$。
3. 主项相同，误差也相同。现在$d \mid p + 1$是模$d$的剩余类$-1$，它也与$d$互素。
:::

::: answer chk:anbv-level
1. 设 $\varepsilon > 0$ 和 $\varepsilon_1 = \varepsilon + \theta - \theta'$。则 $x^{\theta' - \varepsilon} = x^{\theta - \varepsilon_1}$，且 $\theta'$ 和 $\varepsilon$ 的结论是 $\theta$ 和 $\varepsilon_1$ 的结论。
2. 它界定了所有类别中平方均值的上限。每个$q$的最差类别的误差可能很大，却对这个均值造成很小的改变。
3. 对于$x^{0.99}$，对每个$A$，最大误差之和应为$O_A(x (\log x)^{-A})$。对于$x (\log x)^{-10}$，这是错的。
:::

::: answer chk:anbv-computing
1. $78498 \cdot 1000$，约七千八百万。
2. 它统计剩余类$p \bmod q$中的素数，这个类与$q$不互素。第3步不检查这个计数器。
:::

## 练习题

::: solution exr:anbv-trivial
1. 这是证明@cor:anbv-weighted中的平凡界$E^*(x, q) \le C_1 \frac{x \log x}{q}$。对$\frac1q$在$q \le Q$上的求和是$O(\log x)$。
2. 对于$y \le x$，我们有$\pi(y; q, a) \le \pi(x; q, a) = O\big( \frac{x}{\varphi(q) \log x} \big)$，因为$\frac xq \ge \sqrt x$。满足$j \ge 2$的素数幂$p^j$对$\psi$贡献$O(\sqrt x)$。所以$\psi(y; q, a) = O\big( \frac{x}{\varphi(q)} + \sqrt x \big)$，且$E^*(x, q)$有相同的界。我们对$q \le Q \le \sqrt x$求和，用@lem:anbv-phi-sum，得到$O(x \log x)$。该定理必须省出一个幂次$(\log x)^{A + 1}$和一个常数。
:::

::: solution exr:anbv-from-grh
由@eq:anbv-under-grh，该和等于 $O(Q \sqrt x \log^2 x)$，其中常数为绝对常数。对于$Q \le \sqrt x \, (\log x)^{-A - 2}$，这就是$O(x (\log x)^{-A})$。
:::

::: solution exr:anbv-totient-sum
每个$q \le Q$都是满足$p \le Q$的素数幂的乘积，而$\frac1\varphi$是乘性的。所以
$$ \sum_{q \le Q} \frac{1}{\varphi(q)} \le \prod_{p \le Q} \Big( 1 + \sum_{j \ge 1} \frac{1}{p^{j - 1}(p - 1)} \Big) \le \exp\Big( \sum_{p \le Q} \frac{p}{(p - 1)^2} \Big) . $$
由于$\frac{p}{(p - 1)^2} = \frac1p + O(p^{-2})$，由@thm:ands-mertens，指数是$\log\log Q + O(1)$。
:::

::: solution exr:anbv-zeta-product
我们有$p^2 - p + 1 = \frac{p^3 + 1}{p + 1} = \frac{p^6 - 1}{(p^3 - 1)(p + 1)}$。所以
$$ 1 + \frac{1}{p(p - 1)} = \frac{p^6 - 1}{p (p^3 - 1)(p^2 - 1)} = \frac{1 - p^{-6}}{(1 - p^{-2})(1 - p^{-3})} . $$
对三个因子的所有$p$的乘积绝对收敛，且为$\frac{1}{\zeta(6)}$、$\zeta(2)$和$\zeta(3)$。对$p \le 7$的乘积是$\frac32 \cdot \frac76 \cdot \frac{21}{20} \cdot \frac{43}{42} = 1.88125$。
:::

::: solution exr:anbv-theta-cost
1. 差别是$\log p$在$p^j \le y$中的和，其中$j \ge 2$是班级里的成员。最多有$\sqrt x$个素数$p \le \sqrt x$，每个最多贡献$\log x$。切比雪夫的界$\pi(\sqrt x) = O\big( \frac{\sqrt x}{\log x} \big)$挽救了对数项。
2. 每个奇数的平方模8余1，平方给出主要部分。对于$x = 10^6$，差值为1102.4（$q = 1$），1010.3（$q = 8$和$a = 1$）。在3类中，只出现满足$j \ge 3$的奇数次幂。它们给出约$\frac14 x^{1/3} = 25$。真实值是29.7。
:::

::: solution exr:anbv-abel
将$c_q = \frac{q}{\varphi(q)} f(q)$代入，并使用因子$\frac1t$进行分部求和：
$$ \sum_{R < q \le Q} \frac{f(q)}{\varphi(q)} = \sum_{R < q \le Q} \frac{c_q}{q} = \frac{F(Q)}{Q} - \frac{F(R)}{R} + \int_R^Q \frac{F(t)}{t^2} \, dt . $$
对于$f(q) = \sum^*_{\chi} \max_y |\psi(y, \chi)|$，该定理在$L = \log x$下给出$F(t) \le C_2 (x + x^{5/6} t + x^{1/2} t^2) L^4$。我们略去负项。含$x$的项给出$\frac xQ + x \big( \frac1R - \frac1Q \big) = \frac xR$，接下来的项给出$x^{5/6} \big( 1 + \log \frac QR \big)$，其余各项至多为$2 x^{1/2} Q$。代入$R = R_1$并乘上因子$C(1 + L)$，结果为@eq:anbv-large-conductors。
:::

::: solution exr:anbv-sieve-weight
1. 每个质数$p \mid q$仅整除$d$，仅整除$d'$，或同时整除两者。因此共有$3^{\omega(q)}$对。
2. 我们沿用@cor:anbv-weighted的证明，取$L = \log x$。权重的平方之和为$\sum \frac{\mu(q)^2 9^{\omega(q)}}{q} \le \prod_{p \le Q} \big( 1 + \frac9p \big) = O(L^9)$。由柯西不等式，当$Q \le \sqrt x \, L^{-A_1 - 5}$时该和满足$O_A\big( (x L^{10})^{1/2} (x L^{-A_1})^{1/2} \big)$。我们需要$A_1 = 2A + 10$，然后得$A_1 + 5 = 2A + 15$。
:::

::: solution exr:anbv-squarefree-shift
由$\mu(m)^2 = \sum_{d^2 \mid m} \mu(d)$，该数等于$\sum_{d < \sqrt x} \mu(d) \, \pi(x; d^2, 1)$。这些模数是平方数。设$L = \log x$，$B = A + 5$，$D = x^{1/4} L^{-B/2}$。对于$d \le D$，满足$d^2 \le \sqrt x \, L^{-B}$的模数是各不相同的数，所以@cor:anbv-pi-form把它们的误差之和限制在$O_A(x L^{-A})$以内。对于$d > D$，我们用$\pi(x; d^2, 1) \le \frac{x}{d^2}$，这些$d$给出$O\big( \frac xD \big) = O(x^{3/4} L^{B/2})$。主项是$\operatorname{li}(x) \sum_{d \le D} \frac{\mu(d)}{\varphi(d^2)}$，其中用到$\varphi(d^2) = d \, \varphi(d)$。该级数的尾部为$O(D^{-1/2})$，完整的和为$\prod_p \big( 1 - \frac{1}{p(p - 1)} \big) = 0.373956$。

对于$x = 10^6$这个数是29397，主项是29402.8。
:::

::: solution exr:anbv-omega-shift
设$L = \log x$。数$p - 1 < x$至多有两个大于$x^{1/3}$的素因子。所以该和对素数$\ell$求和$\sum_{\ell \le x^{1/3}} \pi(x; \ell, 1) + O(\pi(x))$。当$x$充分大时，有$x^{1/3} \le \sqrt x \, L^{-6}$，在$A = 1$下由@cor:anbv-pi-form得到$\operatorname{li}(x) \sum_{\ell \le x^{1/3}} \frac{1}{\ell - 1} + O\big( \frac xL \big)$。由梅滕斯定理，最后的和是$\log\log x + O(1)$。最后$\operatorname{li}(x) = \pi(x) + O(x L^{-2})$。对于$x = 10^6$，$\omega(p - 1)$的平均值为3.518，且$\log\log x = 2.626$。
:::

::: solution exr:anbv-phi-shift
如同@exr:ansg-totient-mean，总和为$\sum_{d < x} \frac{\mu(d)}{d} \pi(x; d, 1)$。设$L = \log x$，$D = \sqrt x \, L^{-A - 5}$。对于$d \le D$，由@cor:anbv-pi-form，误差之和为$O_A(x L^{-A})$。对于$d > D$，各项至多为$\frac{x}{d^2}$，它们的和为$O\big( \frac xD \big) = O(\sqrt x \, L^{A + 5})$。主项是$\operatorname{li}(x) \sum_{d \le D} \frac{\mu(d)}{d \, \varphi(d)}$，级数的尾部为$O(D^{-1/2})$。对于$x = 10^6$，总和为29360.9，主项为29402.8。
:::

::: solution exr:anbv-almost-all
设 $L = \log x$。我们用 @thm:anbv-bombieri-vinogradov，其中将 $2A$ 替换为 $A$，因此得到 $B = 2A + 5$。设 $Q_1 < q \le 2Q_1$，其中包含 $Q_1 = 2^{-j} Q$ 和 $j \ge 1$。例外情况 $q$ 有 $E^*(x, q) > \frac{x}{\varphi(q) L^A} \ge \frac{x}{2 Q_1 L^A}$。所有 $E^*(x, q)$ 的和为 $O_A(x L^{-2A})$。因此该块有 $O_A(Q_1 L^{-A})$ 个例外，所有块的总和为 $O_A(Q L^{-A})$。
:::

::: solution exr:anbv-fixed-class
没有一步会变容易。类仅在@eq:anbv-class-formula处出现，通过因子$\overline{\chi(a)}$。下一行把它们替换为绝对值1，从此以后，对每个$a$的界都相同。对单个类，必须利用数$\psi(y, \chi)$之间的抵消。这个证明把它丢掉了。
:::

::: solution exr:anbv-least-prime
设$Q_1$很大，$x = Q_1^2 (\log Q_1)^{19}$和$L = \log x$。则$L \le 3 \log Q_1$，且$\frac{x}{L^{18}} \ge 3^{-18} Q_1^2 \log Q_1 \ge 4 Q_1^2$。所以$2Q_1 \le \sqrt x \, L^{-9}$，且@exr:anbv-almost-all成立，其中$A = 2$适用于$q \le 2Q_1$。至多有$O(Q_1 L^{-2})$个例外时，对所有与$q$互素的$a$有$\theta(x; q, a) \ge \frac{x}{\varphi(q)} \big( 1 - \frac{1}{L^2} \big) - O(\sqrt x)$成立。最后一项小于第一项的一半，因为$\frac{x}{\varphi(q)} \ge \sqrt x \, L^9$。因此类$a$包含一个素数$p \le x$。对于$q > Q_1$，其值至多为$q^2 (\log q)^{19}$。

现在将$Q_1 = 2^{-j} Q$与$j \ge 1$和$Q_1 > \sqrt Q$相加。那里$L \ge \log Q$，例外项合计为$O\big( \frac{Q}{\log^2 Q} \big)$。所有的$q \le 2 \sqrt Q$都可以是例外项。
:::

::: solution exr:anbv-prime-plus-product
$R(n) = \sum_{p < n} \tau(n - p)$。设$L = \log n$和$D_0 = \sqrt n \, L^{-6}$。下面的常数$c_1$是绝对常数。

*整除$n$的素数。* 共有$O(L)$个，且$\tau(m) = O(m^{1/4})$。它们给出$O(\sqrt n)$。对$p \nmid n$，$n - p$的每个除子$d$都与$n$互素，因为公共素因子将整除$p$。

*对称性。* 如@eq:anbv-symmetry所示，我们把$d$与$d^2 < n - p$重复计算了两次：
$$ R(n) = 2 \sum_{\substack{d < \sqrt n \\ \gcd(d, n) = 1}} \pi(n - d^2; d, n) + O(\sqrt n) . $$
这里长度$n - d^2$依赖于$d$。所以对$d \le D_0$，我们需要@cor:anbv-pi-form，并对$y$取最大值。误差之和为$O\big( \frac nL \big)$。我们把$\operatorname{li}(n - d^2)$换成$\operatorname{li}(n)$。这付出代价$O\big( \sum_{d \le D_0} \frac{d^2}{\varphi(d)} \big) = O(D_0^2)$。间隔$D_0 < d < \sqrt n$给出$O\big( \frac{n \log L}{L} \big)$，如@eq:anbv-gap所示。

*对$d$求和。* 还需要在$\gcd(d, n) = 1$下求$G = \sum \frac{1}{\varphi(d)}$在$d \le D_0$上的值。函数$f(d) = \frac{d}{\varphi(d)}$在$\gcd(d, n) = 1$时取此值，其余情况取$f(d) = 0$，它是乘性函数，满足$f(p^j) = f(p)$。所以$f = \mathbf 1 * g$，其中$g$在非无平方因子数处为0，$g(p) = \frac{1}{p - 1}$对$p \nmid n$成立，$g(p) = -1$对$p \mid n$成立。然后
$$ G = \sum_{d \le D_0} \frac{f(d)}{d} = \sum_{e \le D_0} \frac{g(e)}{e} \Big( \log \frac{D_0}{e} + O(1) \Big) = C(n) \log D_0 + O\Big( \sum_{e = 1}^\infty \frac{|g(e)|}{e} (1 + \log e) \Big) . $$
这里$\sum \frac{g(e)}{e} = C(n)$是欧拉乘积，其超过$D_0$乘以$\log D_0$的部分属于误差项。

*误差。* 令$W = \sum \frac{|g(e)|}{e} \le C \prod_{p \mid n} \big( 1 + \frac1p \big) \le C \frac{n}{\varphi(n)} = O(\log\log n)$，由第1.8节中$\varphi(n)$的下界。对无平方因子的$e$，我们写$\log e = \sum_{p \mid e} \log p$。所以
$$ \sum_e \frac{|g(e)|}{e} \log e \le W \sum_p \frac{|g(p)| \log p}{p} \le W \Big( c_1 + \sum_{p \mid n} \frac{\log p}{p} \Big) . $$
素数$p \le L$在最后的和中至多贡献$\log L + O(1)$。至多有$\frac{L}{\log L}$个素数$p > L$整除$n$，每个素数至多贡献$\frac{\log L}{L}$。因此误差为$O((\log\log n)^2)$。

*合起来。* $R(n) = 2 \big( \frac nL + O\big( \frac{n}{L^2} \big) \big) \big( C(n) (\frac L2 - 6 \log L) + O(\log^2 L) \big) + O\big( \frac{n \log L}{L} \big)$。由于$C(n) \le C$，这正是结论。收敛很慢：对素数$n = 999983$，商$\frac{R(n)}{n}$为1.958且$C(n) = 1.944$，但对$n = 10^6$，它们分别为0.604和0.494。
:::

::: solution exr:anbv-bdh-asymptotic
设 $L = \log x$。

1. 该平方为$\psi(x; q, a)^2 - \frac{2x}{\varphi(q)} \psi(x; q, a) + \frac{x^2}{\varphi(q)^2}$。由@lem:anbv-small-conductors得$\psi(x) = x + O\big( \frac xL \big)$。$\psi(x; q, a)$在各剩余类上的和为$\psi(x) + O(L^2)$。所以最后两项给出$-\frac{x^2}{\varphi(q)} \big( 1 + O\big( \frac1L \big) \big)$。由@lem:anbv-phi-sum，它们在$q \le x$上的和为$-Cx^2 L + O(x^2)$。第一项是满足$m \equiv n$的各对之和。

2. 对于$m = n = p^j$，有$x - \frac xp + O(1)$个数$q \le x$与$p$互素。由$\psi(x) = x + O\big( \frac xL \big)$及部分求和可得$\sum_{n \le x} \Lambda(n)^2 = xL + O(x)$。由@thm:ands-mertens可知包含$\frac xp$的部分至多为$x \sum_{p^j \le x} \frac{\log^2 p}{p} = O(xL^2)$。

3. 对$m < n$，$q$是$n - m$的除子，且$q \le x$对它们全部成立。若$\gcd(q, mn) > 1$，某素数整除$q$，因而也整除$m$和$n$，所以$m$和$n$是同一素数$p \le \sqrt x$的幂。这样的数对有$O(\sqrt x \, L^2)$个，每个的权重为$O(L^2 x^{1/8})$。去掉它们得到$\tau(n - m)$，加上它们后变化为$O(x)$。

4. 与@eq:anbv-symmetry中一样，$\tau(n - m)$是满足$q^2 < n - m$的$q \mid n - m$的个数的两倍，再加上1（平方情形）。平方项至多给出$\sum_m \Lambda(m) \sqrt x \, L = O(x^{3/2} L)$。所以第3步的和为
$$ 4 \sum_{m \le x} \Lambda(m) \sum_{q^2 < x - m} \big( \psi(x; q, m) - \psi(m + q^2; q, m) \big) + O(x^2) . $$
由第3步，我们可以要求$\gcd(q, m) = 1$。设$Q_0 = \sqrt x \, L^{-6}$。

 *模$q \le Q_0$。* 括号为$\frac{x - m - q^2}{\varphi(q)}$，误差至多$2E^*(x, q)$。由@thm:anbv-bombieri-vinogradov取$A = 1$，这些误差之和为$O\big( \frac xL \big)$，对所有$m$成立，常数相同。对$m$求和得到$O\big( \frac{x^2}{L} \big)$。

 *模$Q_0 < q < \sqrt x$。* 由@thm:anls-brun-titchmarsh，括号为$O\big( \frac{x}{\varphi(q)} + \sqrt x \big)$。由@eq:anbv-gap，这些$q$对每个$m$给出$O(x \log L)$，总计$O(x^2 \log L)$。

 *主要项。* 它是$4 \sum_m \Lambda(m) \sum_q \frac{x - m - q^2}{\varphi(q)}$对满足$q^2 < x - m$和$\gcd(q, m) = 1$的$q \le Q_0$求和。我们舍去三项。含$q^2$的项对每个$m$为$O(Q_0^2)$。满足$p \mid q$的$q$取$m = p^j$时，贡献至多$4x \sum_{p^j \le x} \log p \cdot \frac{C(1 + L)}{p - 1} = O(xL^3)$。条件$q^2 < x - m$只对$x - m \le Q_0^2 = x L^{-12}$有影响，此时内层和为$O(x L^{-11})$。剩下的是
$$ 4 \Big( \frac{CL}{2} + O(\log L) \Big) \sum_{m \le x} \Lambda(m) (x - m) = 4 \Big( \frac{CL}{2} + O(\log L) \Big) \Big( \frac{x^2}{2} + O\Big( \frac{x^2}{L} \Big) \Big) = Cx^2 L + O(x^2 \log L) . $$
$m$的和是$\int_0^x \psi(u) \, du$的积分。

第一步和第四步中的$Cx^2 L$项相互抵消，第二步中的$x^2 L$项保留。
:::

::: solution exr:anbv-gallagher
1. 展开：$\frac{L'}{L}(1 - 2LG + L^2G^2) = \frac{L'}{L} - 2L'G + L'LG^2$
2. 设 $\sigma = 1 + \frac{1}{\log x}$。对于 $\operatorname{Re} s = \sigma$，我们有 $L(s, \chi) G(s, \chi) = \sum_n c(n) \chi(n) n^{-s}$，其中包含 $c(n) = \sum_{d \mid n, \, d \le z} \mu(d)$。因此 $c(1) = 1$，$c(n) = 0$ 对于 $1 < n \le z$，且 $|c(n)| \le \tau(n)$。我们将 $n > z$ 分成块 $N < n \le 2N$，每块大小为 $N = 2^i z$。由 @thm:anls-multiplicative 和 @eq:anbv-three-bounds 可知，每一块的平方均值至多为
$$ (N + R^2) \sum_{N < n \le 2N} \frac{\tau(n)^2}{n^{2\sigma}} = O\Big( \Big( 1 + \frac{R^2}{N} \Big) (1 + \log N)^3 N^{-2/\log x} \Big) . $$
平方根的三角不等式给出$\big( 1 + \frac{R}{\sqrt z} \big) \sum_i (1 + \log N)^{3/2} N^{-1/\log x}$。取$N = 2^i z$时，最后的和为$O(\log^{5/2} x)$。我们把它平方。
3. 这是个阅读任务。第一部分在1的右侧，很小，见第2部分。另外两部分的分母中没有$L$，因此直线可以进入临界带，且无需考虑零点。在那里需要$L$、$L'$和$G$的均值。
:::

::: solution exr:anbv-compute
到$10^7$为止有$664579$个质数。

| $Q$ | 对$q \le Q$的最大误差之和 | $\pi(10^7)$ 的占比 | $x = 10^6$ 的占比 |
| --- | --- | --- | --- |
| 10 | 2441 | 0.4 百分比 | 1.1 百分比 |
| 100 | 12217 | 1.8 百分比 | 5.9 百分比 |
| 1000 | 73059 | 11.0 百分比 | 35.0 百分比 |
| 3162 | 172293 | 25.9 百分比 | |

对同一个$Q$，份额从$10^6$到$10^7$按约$\sqrt{10} = 3.16\dots$倍下降。在$Q = \sqrt x$时，对$10^6$为35.0%，对$10^7$为25.9%。文件夹`examples`中的命令`go test -v ./T3/average -run TestLevel -args -level 10000000`打印此表。
:::

::: solution exr:anbv-lean
两个和的差是其中一个和，我们将它逐项与右边的和进行比较。对于$\gcd(n, q) = 1$，步骤`h1`是$\chi^*(n) = \chi(n)$。否则`h0`说$\chi(n) = 0$，而$|\chi^*(n)| \le 1$就足够了。

```lean
import Mathlib
open Finset ArithmeticFunction

theorem change {q : ℕ} [NeZero q] (χ : DirichletCharacter ℂ q) (N : ℕ) :
    ‖∑ n ∈ Icc 1 N, (vonMangoldt n : ℂ) * χ n -
        ∑ n ∈ Icc 1 N, (vonMangoldt n : ℂ) * χ.primitiveCharacter n‖ ≤
      ∑ n ∈ Icc 1 N with ¬ n.Coprime q, vonMangoldt n := by
  rw [← sum_sub_distrib, sum_filter]
  refine (norm_sum_le _ _).trans (sum_le_sum fun n _ => ?_)
  by_cases h : n.Coprime q
  · have h1 : χ.primitiveCharacter n = χ n := by
      simpa using χ.primitiveCharacter_apply_of_isCoprime
        (Nat.isCoprime_iff_coprime.2 h)
    rw [ite_eq_right (not_not.2 h)]
    exact le_of_eq (by rw [h1, sub_self, norm_zero])
  · have h0 : χ n = 0 := χ.map_nonunit fun u => h ((ZMod.isUnit_iff_coprime n q).1 u)
    rw [ite_eq_left h, h0, mul_zero, zero_sub, norm_neg, norm_mul, Complex.norm_real,
      Real.norm_of_nonneg vonMangoldt_nonneg]
    exact mul_le_of_le_one_right vonMangoldt_nonneg (DirichletCharacter.norm_le_one _ _)
```
:::
