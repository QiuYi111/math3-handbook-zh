---
title: 答案与解法
---

## 自我检测

::: answer chk:anch-opening
1. 取$\chi(2) = z$。于是$\chi(1) = \chi(4) = z^2$必须是$1$。所以$z = 1$或$z = -1$：有两个函数，分别在$n = 1, 2, 3$处取$1, 1, 0$和$1, -1, 0$。
2. 当$4$时，四行中$z^2$的值的共轭是：$1, -1, 1, -1$。
:::

::: answer chk:anch-characters
1. 共有$\varphi(24) = 8$个特征。每个模$24$的单位$n$都满足$n^2 \equiv 1$，所以特征值为$0$、$1$和$-1$。
2. $\chi(n)^2 = \chi(n^2)$。当$n = 2$时，$4$所属的剩余类不是$1$，所以和为$0$。当$n = 4$时，有$16 \equiv 1$，所以和为$4$。
:::

::: answer chk:anch-primitive-characters
1. 不是$3$：$7 \equiv 1$模$3$，但$\chi(7) \neq 1$。导子是$5$。与$15$互素且满足$n \equiv 1$模$5$的数$n$是$1$和$11$，$\chi$在这两个数处的值都是$1$。导子不是$1$，因为$\chi \neq \chi_0$。
2. $\bar\chi$总是本原的，因为判别@eq:anch-induced-test对$\chi$和$\bar\chi$是相同的。但$\chi^2$不是，例如当模$5$的因子是勒让德符号时。它的平方是主特征。
:::

::: answer chk:anch-real
1. $-20 = (-4) \cdot 5$满足条件。$20 = 4 \cdot 5$与$5 \equiv 1 \pmod 4$不满足，$-12 = 4 \cdot (-3)$与$-3 \equiv 1 \pmod 4$也不满足。
2. $21 \equiv 5 \pmod 8$，所以 $\chi_{21}(2) = -1$。接着 $\chi_{21}(5) = \big( \frac{21}{5} \big) = \big( \frac15 \big) = 1$。由于 $21 > 0$，$\chi_{21}(-1) = 1$。
3. 所有$8$个特征都是实的。它们是$\chi_0$以及由满足$D = -3, -4, 8, -8, 12, 24, -24$的$\chi_D$诱导出的特征。
:::

::: answer chk:anch-gauss-sums
1. 它是$\chi_{12}$，且是$12 > 0$。所以$g(\chi) = \sqrt{12} = 2 \sqrt3$。
2. $a$与$-a$的项相互抵消，因为$\chi(-a) = -\chi(a)$且余弦是偶函数。
:::

::: answer chk:anch-l-functions
1. 从和：$L(0, \chi) = -\frac16 (1 - 5) = \frac23$。从@eq:anch-l-induced：$L(0, \chi_{-3}) (1 - \chi_{-3}(2)) = \frac13 \cdot 2 = \frac23$。
2. 留数对所有$1$都为$a$，所以在带有权重$\chi(a)$的求和中，它们贡献为$\sum_a \chi(a) = 0$。
:::

::: answer chk:anch-functional
1. 在$t = 1$得到$\theta(1, \chi) = -\theta(1, \chi)$，所以$\theta(1, \chi) = 0$。在$s = \frac12$得到$\xi(\frac12, \chi) = 0$，所以$L(\frac12, \chi) = 0$。由@cor:anch-real-root-number可知此情况不会发生。
2. $\xi(1, \chi) = \frac3\pi \Gamma(1) L(1, \chi) = \frac{1}{\sqrt3}$和$\xi(0, \chi) = \big( \frac3\pi \big)^{1/2} \sqrt\pi \, L(0, \chi) = \sqrt3 \, L(0, \chi)$相等，因此$L(0, \chi) = \frac13$。
:::

::: answer chk:anch-zeros
1. $\bar\chi$是偶数，也是本原的。所以它们是$0, -2, -4, \dots$
2. $1 - \bar\rho = 0.4 + 7i$用于$L(s, \chi)$，且$\bar\rho = 0.6 - 7i$和$1 - \rho = 0.4 - 7i$用于$L(s, \bar\chi)$。
:::

::: answer chk:anch-computing
1. 以$N = 60$和$K = 20$为例。有$\varphi(100) = 40$个班级，因此大约需要$40 \cdot 80 = 3200$个步骤。
2. $L(s, \chi)$的零点不对称地分布在实轴两侧。其下方的零点是$L(s, \bar\chi)$上方零点的共轭。
:::

## 练习题

::: solution exr:anch-mod-eight
1. 所有单位都有 $n^2 \equiv 1$、$\chi(3), \chi(5) = \pm 1$ 和 $\chi(7) = \chi(3) \chi(5)$。这给出了四个函数，根据 @thm:anch-count，有四个特征。单位 $n \equiv 1$ 模 $4$ 是 $1$ 和 $5$。因此，$\chi$ 是由 $4$ 诱导的，当且仅当 $\chi(5) = 1$。具有 $\chi(5) = -1$ 的两个特征是本原的：较小的模数会整除 $4$。它们分别是 $\chi_8$ 与 $\chi(3) = -1$，以及 $\chi_{-8}$ 与 $\chi(3) = 1$。
2. $\chi$是由$8$诱导而得，当且仅当$\chi(9) = 1$，且$9 \equiv 5^2$。因此$\chi$是本原的，当且仅当$\chi(5)^2 \neq 1$，即$\chi(5) = \pm i$。结合$\chi(-1) = \pm 1$，共有四个本原特征。
:::

::: solution exr:anch-values
若$\gcd(n, q) = 1$，则$n^{\varphi(q)} \equiv 1$，所以$\chi(n)^{\varphi(q)} = \chi(1) = 1$，且$\chi(n)$的顺序整除$\varphi(q)$。其他值为$0$。对于$q = 63 = 9 \cdot 7$，$\varphi(9)$和$\varphi(7)$均为$6$。因此$n^6 \equiv 1$模$9$且模$7$，故模$63$。由此得$\chi(n)^6 = 1$。更小的$m$不成立，因为模$7$的特征在$3$处取值为$e(\frac16)$。所以$m = 6$，且$\varphi(63) = 36$。
:::

::: solution exr:anch-two-m
设 $\gcd(n, 2m) = 1$ 和 $n \equiv 1 \pmod m$。则 $n$ 为奇数，因此 $n \equiv 1$ 模 $2$ 以及模 $m$，从而模 $2m$。所以 $\chi(n) = 1$。由 @lem:anch-induced，$\chi$ 是来自模 $m$ 的诱导。
:::

::: solution exr:anch-mean-square
展开平方：$\sum_\chi \sum_{a, b} c_a \bar c_b \, \chi(a) \overline{\chi(b)}$。含有 $\gcd(b, q) > 1$ 的项为 $0$。对于其他 $b$，其关于 $\chi$ 的和为 $\varphi(q)$ 若 $a = b$，否则为 $0$，由 @eq:anch-orthogonality-chi。由此得到该公式。当 $c_a = 1$ 时为 $1 \le a \le N$，否则为 $0$，右边是与 $a \le N$ 互素的 $q$ 的个数，且该值至多为 $N$。因此，长度为 $N$ 的和在平均意义下大小为 $\sqrt N$。
:::

::: solution exr:anch-primitive-count
1. 莫比乌斯反演得到 $\varphi^*(q) = \sum_{d \mid q} \mu(d) \varphi(\frac qd)$。对于具有互质因子的 $q = q_1 q_2$，每个 $d \mid q$ 恰好对应一个 $d_1 d_2$，而 $\mu$ 和 $\varphi$ 是乘性的。因此，该和等于 $q_1$ 和 $q_2$ 的和的乘积。
2. 只有$d = 1$和$d = p$计入$q = p^k$。所以$\varphi^*(p) = (p - 1) - 1 = p (1 - \frac2p)$，以及$k \ge 2$。
$$ \varphi^*(p^k) = p^{k - 1}(p - 1) - p^{k - 2}(p - 1) = p^{k - 2} (p - 1)^2 = p^k \Big( 1 - \frac1p \Big)^2 . $$
$q$中素数幂的乘积是@eq:anch-primitive-count。
:::

::: solution exr:anch-gauss-induced
移除条件$\gcd(n, q) = 1$，保留条件@prop:arf-mobius-sum：
$$ g(\chi) = \sum_{e \mid q} \mu(e) \chi^*(e) \sum_{m \bmod q/e} \chi^*(m) \, e\Big( \frac{m}{q/e} \Big) . $$
含有$\gcd(e, f) > 1$的项是$0$。若$\gcd(e, f) = 1$，则$e \mid r$，且$\frac qe = f \cdot \frac re$。将$m = m_0 + f j$以$j$模$\frac re$表示。$e(\frac{j}{r/e})$在$j$上的和为$0$，除非$e = r$。对于$e = r$，内层和为$g(\chi^*)$。若$\gcd(r, f) > 1$，则不存在这样的项，且$\chi^*(r) = 0$也不存在。

所以$g(\chi) = 0$当且仅当$r$不是无平方因子数或与$f$有公因数时成立。对于$\chi_0$，我们有$f = 1$和$g(\chi^*) = 1$。因此$\sum_{\gcd(n, q) = 1} e(\frac nq) = \mu(q)$。
:::

::: solution exr:anch-power-solutions
1. 设$g$为一个原根且$\chi(g) = e(\frac{j}{p - 1})$。则$\chi^k = \chi_0$表示$(p - 1) \mid kj$，即$\frac{p - 1}{d} \mid j$。这在模$p - 1$的$d$个数$j$中成立。
2. 由@eq:anch-orthogonality-chi可知解的个数是
$$ \sum_{x \bmod p} \frac{1}{p - 1} \sum_\chi \chi(x^k) \overline{\chi(a)} = \sum_\chi \overline{\chi(a)} \cdot \frac{1}{p - 1} \sum_x \chi^k(x) = \sum_{\chi^k = \chi_0} \overline{\chi(a)} . $$
这些$\chi$的集合在共轭下封闭，因此可以省略条线。若$\psi(a) \neq 1$对其中一个字符成立，则将$\chi$替换为$\psi\chi$可得该和为$0$。否则该和为$d$。因此这些值为$0$和$d$。
3. 这里 $d = 4$，所以有 $\frac{12}{4} = 3$个班级 $a \not\equiv 0$：它们是 $1$、$2^4 \equiv 3$ 和 $4^4 \equiv 3^2 = 9$。另外 $a \equiv 0$ 的解是 $x \equiv 0$。
:::

::: solution exr:anch-jacobi-sum
1. 按$c = a + b$整理双重求和：
$$ g(\chi) g(\psi) = \sum_{a, b} \chi(a) \psi(b) \, e\Big( \frac{a + b}{p} \Big) = \sum_{c \bmod p} e\Big( \frac cp \Big) \sum_{a \bmod p} \chi(a) \psi(c - a) . $$
对于$c \neq 0$代入$a = cn$。内层和为$\chi(c) \psi(c) J(\chi, \psi)$。对于$c = 0$它是$\psi(-1) \sum_a \chi(a) \psi(a) = 0$。因此$g(\chi) g(\psi) = g(\chi\psi) J(\chi, \psi)$。这三个字符是原始的，所以绝对值是$\frac{\sqrt p \sqrt p}{\sqrt p}$。
2. 有一个阶为$\chi$的元素$4$，因为$4 \mid p - 1$。于是$\chi^2 \neq \chi_0$。$\chi$的值为$0, \pm 1, \pm i$，所以$J(\chi, \chi) = a + bi$与整数$a$和$b$。由第1部分可知$a^2 + b^2 = p$。
3. $2$对$13$的幂是$1, 2, 4, 8, 3, 6, 12, 11, 9, 5, 10, 7$。各项为$\chi(n(1 - n))$，而$n$和$1 - n$给出相同的项。

| $n$ | $2, 12$ | $3, 11$ | $4, 10$ | $5, 9$ | $6, 8$ | $7$ |
|---|---|---|---|---|---|---|
| $n(1 - n)$模$13$ | $11$ | $7$ | $1$ | $6$ | $9$ | $10$ |
| $\chi(n(1 - n))$ | $-i$ | $-i$ | $1$ | $i$ | $1$ | $-1$ |

和是 $J(\chi, \chi) = 2(-i - i + 1 + i + 1) - 1 = 3 - 2i$，以及 $9 + 4 = 13$。
:::

::: solution exr:anch-lower-sum
部分求和结合$f(t) = e(\frac tq)$得到$g(\chi) = S(q) f(q) - \int_0^q S(t) f'(t) \, dt$。这里$S(q) = 0$和$f'(t) = \frac{2\pi i}{q} e(\frac tq)$。所以
$$ \sqrt q = |g(\chi)| \le \frac{2\pi}{q} \int_0^q |S(t)| \, dt \le 2\pi \max_t |S(t)| . $$
:::

::: solution exr:anch-l-one-odd
这里$a = 1$是奇偶性，因此$\xi(1, \chi) = \frac q\pi L(1, \chi)$和$\xi(0, \bar\chi) = \big( \frac q\pi \big)^{1/2} \sqrt\pi \, L(0, \bar\chi) = \sqrt q \, L(0, \bar\chi)$。在$s = 1$处的函数方程给出
$$ L(1, \chi) = \frac{\pi}{q} \cdot \frac{g(\chi)}{i \sqrt q} \cdot \sqrt q \, L(0, \bar\chi) = \frac{\pi \, g(\chi)}{iq} \, L(0, \bar\chi) , \qquad L(0, \bar\chi) = - \frac1q \sum_{a = 1}^q a \bar\chi(a) . $$
因为$-\frac1i = i$，这就是公式。对于$D < 0$，我们有$g(\chi_D) = i \sqrt{|D|}$，所以
$$ L(1, \chi_D) = - \frac{\pi}{|D|^{3/2}} \sum_{a = 1}^{|D|} a \, \chi_D(a) . $$
对于$D = -7$模$7$的平方数是$1, 2, 4$。和为$(1 + 2 + 4) - (3 + 5 + 6) = -7$。所以$L(1, \chi_{-7}) = \frac{\pi}{\sqrt7} = 1.187410\ldots$
:::

::: solution exr:anch-negative-values
设原始特征$\chi^*$模$f$诱导$\chi$。它具有相同的奇偶性。使用@eq:anch-l-induced。

1. 有限积没有极点，所以对于$f > 1$而言，只需满足$L(-n, \chi^*) = 0$。这是@prop:anch-zeros中关于$n \ge 1$的第2部分，而对于$n = 0$，它是@ex:anch-l-zero。对于$f = 1$，特征是$\chi_0$，为偶函数，因此$n$是偶函数。若$n \ge 2$，则$\zeta(-n) = 0$。若$n = 0$且$q > 1$，积中有因子$1 - p^{-0} = 0$。只剩下$q = 1$，其为$\zeta(0) = -\frac12$。
2. 对于$n \ge 1$，点$-n$位于带状区域之外，不是$L(s, \chi^*)$的平凡零点，因为$n$的奇偶性错误。对于$f = 1$，使用@prop:anzf-zeros。因子$1 - \chi^*(p) p^n$并非$0$，因为$|\chi^*(p) p^n|$是$0$或至少$2$。
3. 对于$n = 0$，$1 - \chi^*(p)$是$0$，如果$\chi^*(p) = 1$。取字符模$20$由$\chi_{-4}$诱导出的，因为$\chi_{-4}(5) = 1$。
:::

::: solution exr:anch-pv-even
1. $\chi$是偶数且$\chi(0) = 0$，所以$S = \frac12 \sum_{|n| \le N} \chi(n)$。插入@eq:anch-chi-expansion。$e(\frac{an}{q})$在$|n| \le N$上的和为$\frac{\sin(\pi a m/q)}{\sin(\pi a/q)}$。正弦$\sin(\pi a m/q)$的绝对值最多为$1$，所以$|S| \le \frac{1}{2\sqrt q} \sum_a \frac{1}{\sin(\pi a/q)}$。证明@thm:anch-polya-vinogradov的第2步将最后一个和有界地限制为$\frac{2q}{\pi} \log \frac{4q}{\pi}$。
2. 设$x_a = \frac{\pi a}{q}$和$\Sigma = \sum_{a = 1}^{q - 1} \frac{1}{\sin x_a}$。所给级数得出
$$ \sum_{a = 1}^{q - 1} \frac{|\sin m x_a|}{\sin x_a} = \frac2\pi \Sigma - \frac4\pi \sum_{k \ge 1} \frac{C_k}{4k^2 - 1} , \qquad C_k = \sum_{a = 1}^{q - 1} \frac{\cos 2km x_a}{\sin x_a} = \Sigma - 2 \sum_{a = 1}^{q - 1} \frac{\sin^2 km x_a}{\sin x_a} . $$
我们从上方界估计 $-C_k$。数 $\sin^2 km x_a$仅依赖于 $\pm km$对 $q$取模，因此将 $km$替换为一个整数 $l$，使得 $0 \le l \le \frac q2$成立。第二个给定公式与 $\sum_{a = 1}^{q - 1} \sin \frac{(2j - 1) \pi a}{q} = \cot \frac{(2j - 1)\pi}{2q}$结合得到
$$ 2 \sum_{a = 1}^{q - 1} \frac{\sin^2 l x_a}{\sin x_a} = 2 \sum_{j = 1}^l \cot \frac{(2j - 1) \pi}{2q} \le \frac{4q}{\pi} \sum_{j = 1}^l \frac{1}{2j - 1} \le \frac{2q}{\pi} (2 + \log q) . $$
另一边 $\frac{1}{\sin x} \ge \frac1x$。将此式用于 $a$ 和 $q - a$，得到 $\Sigma \ge \frac{2q}{\pi} \sum_{1 \le a < q/2} \frac1a \ge \frac{2q}{\pi} \log \frac q2$。所以 $-C_k \le \frac{2q}{\pi}(2 + \log 2) < 2q$。由于 $\sum_{k \ge 1} \frac{1}{4k^2 - 1} = \frac12$，
$$ |S| \le \frac{1}{2\sqrt q} \Big( \frac2\pi \Sigma + \frac{4q}{\pi} \Big) \le \frac{2}{\pi^2} \sqrt q \, \log \frac{4q}{\pi} + \frac2\pi \sqrt q . $$
:::

::: solution exr:anch-gauss-squares
1. 我们有 $g(\chi)^2 = \sum_{a, b} \chi(ab) \, e(\frac{a + b}{p})$。对 $\chi$ 求和。由 @eq:anch-orthogonality-chi，仅剩下满足 $ab \equiv 1$ 的配对，每项都有因子 $p - 1$。
2. 这些数对是 $(1, 1), (2, 4), (4, 2), (3, 5), (5, 3), (6, 6)$，其和为 $2, 6, 6, 1, 1, 5$ 模 $7$。因此 $K(1) = 2 \cos \frac{4\pi}{7} + 4 \cos \frac{2\pi}{7} = -0.4450 + 2.4940 = 2.0489$。该程序求出 $12.2935 = 6 \cdot 2.0489$ 作为六个平方和 $g(\chi)^2$ 的值。
3. 按$c = ab$排序得$g(\chi)^2 = \sum_c K(c) \chi(c)$。由@exr:anch-mean-square可知$\sum_c |K(c)|^2 = \frac{1}{p - 1} \sum_\chi |g(\chi)|^4$。对于$\chi \neq \chi_0$，有$|g(\chi)|^4 = p^2$，且$g(\chi_0) = -1$。因此总和为$\frac{(p - 2)p^2 + 1}{p - 1} = p^2 - p - 1$。故$|K(c)|^2 < p^2$，而$|K(c)|^2$在$p - 1$个类上的平均值小于$p$。对于$p = 7$，总和为$41$。
:::

::: solution exr:anch-hurwitz-functional
1. 取$K = 0$和$N = 0$代入@eq:anch-hurwitz-em，并使用$v = u + a$。对于$\sigma > -1$
$$ \zeta(s, a) = \frac{a^{1 - s}}{s - 1} + \frac{a^{-s}}{2} + \frac{s \, a^{-s - 1}}{12} - \frac{s(s + 1)}{2} \int_a^\infty \tilde B_2(v - a) \, v^{-s - 2} \, dv . $$
由于$\tilde B_2$在周期内的平均值为$0$，通过分部积分可知，当$\sigma > -2$时，积分在$s$上局部一致收敛。因此该公式对$\sigma > -2$成立。当$0 < v < a$时，有$\tilde B_2(v - a) = (v - a)^2 + (v - a) + \frac16$。若$\sigma < -1$，两次分部积分可得
$$ - \frac{s(s + 1)}{2} \int_0^a \Big( (v - a)^2 + (v - a) + \frac16 \Big) v^{-s - 2} \, dv = \frac{s \, a^{-s - 1}}{12} + \frac{a^{-s}}{2} + \frac{a^{1 - s}}{s - 1} . $$
所以前三项就是积分中缺失的部分。
2. 在$[0, T]$上，$\tilde B_2$的级数一致收敛，且$v^{-\sigma - 2}$可积，所以可以逐项积分。由分部积分，$\cos(2\pi n(v - a)) v^{-s - 2}$在$[T, \infty)$上的积分为$O_s(\frac{T^{-\sigma - 2}}{n})$。以权重$n^{-2}$加权后，这些尾项之和趋于$0$。因此可以在$[0, \infty)$上逐项积分。将余弦写成$\frac12 (e(-na) e^{2\pi inv} + e(na) e^{-2\pi inv})$，并用给定的积分，取$w = -s - 1$：
$$ \zeta(s, a) = - \frac{s(s + 1)}{4\pi^2} \Gamma(-s - 1) \sum_{n = 1}^\infty \frac{(2\pi n)^{s + 1}}{n^2} \Big( e(-na) e^{-\pi i (s + 1)/2} + e(na) e^{\pi i (s + 1)/2} \Big) . $$
这里$s(s + 1) \Gamma(-s - 1) = \Gamma(1 - s)$和$-e^{\pm \pi i (s + 1)/2} = e^{\mp \pi i (1 - s)/2}$。这是公式。
3. 令$a = \frac rq$，乘以$\chi(r) q^{-s}$，再对$r$求和。由@eq:anch-l-hurwitz和@eq:anch-gauss-shift可知，
$$ L(s, \chi) = \frac{g(\chi)}{q} \Big( \frac{q}{2\pi} \Big)^{1 - s} \Gamma(1 - s) \Big( e^{-\pi i (1 - s)/2} + \chi(-1) e^{\pi i (1 - s)/2} \Big) L(1 - s, \bar\chi) . $$
对于偶数$\chi$，括号是$2 \sin \frac{\pi s}{2}$；对于奇数$\chi$，它是$-2i \cos \frac{\pi s}{2}$。由@thm:gz-duplication得$\Gamma(1 - s) = \frac{2^{-s}}{\sqrt\pi} \Gamma(\frac{1 - s}{2}) \Gamma(1 - \frac s2)$。由@thm:gz-reflection得$\Gamma(1 - \frac s2) \sin \frac{\pi s}{2} = \frac{\pi}{\Gamma(s/2)}$和$\Gamma(\frac{1 - s}{2}) \cos \frac{\pi s}{2} = \frac{\pi}{\Gamma(\frac{1 + s}{2})}$。代入这些结果并得到$g(\chi) = i^a \sqrt q \, W(\chi)$。最终结果为@eq:anch-l-asymmetric适用于$-2 < \sigma < -1$，而@thm:cif-identity给出所有$s$。
:::

::: solution exr:anch-off-line
1. $c_n$等于$\frac12 (1 - i\kappa) \chi(n)$加上其共轭，因此$c_n = \operatorname{Re}((1 - i\kappa) \chi(n))$。这是$1$在$1$处的值，以及$\operatorname{Re}(i + \kappa) = \kappa$在$2$处的值。函数$c_n$是奇函数。设$F(s) = \big( \frac5\pi \big)^{(s + 1)/2} \Gamma(\frac{s + 1}{2}) f(s)$。则$F(s) = \frac{1 - i\kappa}{2} \xi(s, \chi) + \frac{1 + i\kappa}{2} \xi(s, \bar\chi)$。由$\kappa$的选择可知$W(\chi) = \frac{1 + i\kappa}{1 - i\kappa}$，所以$(1 - i\kappa) \xi(s, \chi) = (1 + i\kappa) \xi(1 - s, \bar\chi)$。第二项的行为类似。因此$F(s) = F(1 - s)$。
2. 程序通过 $|f'(s_0)| = 1.256$ 找到 $s_0 = 0.808517 + 85.699348 i$。对于矩形 $0.7 \le \sigma \le 0.9$、$85.5 \le t \le 85.9$，沿边界得到 $f$，$f$ 绕 $0$ 一圈。到 @thm:argp-argument-principle 时，内部有一个零点。该矩形远离临界线，由对称性可知 $1 - \bar s_0$ 是另一个零点。这是一次计算，而非证明。对于 $N = 60$ 和 $K = 20$，误差的界 @alg:anch-l-value 低于 $10^{-27}$，但程序的舍入误差更大，且我们无法对它们给出界。区间算术可使其成为证明。在边界相邻两点之间，$f$ 的幅角变化小于 $0.1$ 转，因此不会出现错误计数。
3. $f$没有欧拉乘积。系数不具备乘性：$c_2 c_3 = -\kappa^2$，但$c_6 = c_1 = 1$。蒂奇马什在书中第10.25节描述了这个函数[@titchmarsh1986]。因此，函数方程和实系数并不能保证零点位于临界线上，对$L(s, \chi)$的黎曼猜想的证明必须以某种方式使用欧拉乘积。
:::

::: solution exr:anch-schur
1. @eq:anch-pv-first的和在$a$和$q - a$处有相等的项，因此只需$a \le \frac q2$，并带有因子$2$。设$q$为偶数且$a = \frac q2$。由@prop:anch-primitive-count得$4 \mid q$。所以$\gcd(\frac q2, q) = \frac q2 \ge 2$，且@eq:anch-chi-expansion中的因子$\bar\chi(\frac q2)$是$0$。
2. 正弦函数在$[0, \frac\pi2]$上是凹的，因此得到$\sin \pi x \ge 2x$。级数$\log \frac{1 + x}{1 - x} = 2(x + \frac{x^3}{3} + \cdots)$在$x = \frac{1}{2a}$处给出第二个不等式。令$A$为小于$\frac q2$的最大整数，则
$$ |S| \le \frac{2}{\sqrt q} \sum_{a = 1}^A \frac{q}{2a} < \sqrt q \sum_{a = 1}^A \log \frac{2a + 1}{2a - 1} = \sqrt q \, \log(2A + 1) \le \sqrt q \, \log q . $$
证明更简短，并直接得出常数$1$。我们的证明使用了正弦函数在$0$附近的大小，其中$\sin \pi x$约为$\pi x$，而非$2x$。因此，在@eq:anch-pv-sharp中具有更小的常数$\frac2\pi$。
:::

::: solution exr:anch-compute
到$x$和到$p - 1 - x$的和的绝对值相同，因此$x \le \frac p2$足够。$9591$个质数需要约$2.3 \cdot 10^8$次加法（程序中为`LegendreMax`次）。

| | 数值 |
|---|---|
| 最小值 | $0.4472$ 在 $p = 5$ |
| 中位数 | $0.8047$ |
| 最大值 | $2.0322$ 在 $p = 88919$ |
| $4k + 1$的平均值 | $0.6818$ |
| $4k + 3$的平均值 | $1.1499$ |

这个比值远小于$\log p$。两类之所以不同，是因为奇偶性不同。对于$p = 4k + 1$，该特征为偶，所以$\sum_{n < p/2} \big( \frac np \big) = 0$，部分和的路径在中点回到$0$。@exr:anch-pv-even对偶特征也得到一个因子$2$。对于$p = 4k + 3$，该特征为奇，$[0, \frac p2]$上的项不会抵消。于是这些和围绕一个不为$0$的平均值移动。
:::

::: solution exr:anch-lean
如果对所有单位 $\chi(b) = 1$ 都有 $b$，则 $\chi$ 是主特征。因此存在一个单位 $b$ 满足 $\chi(b) \neq 1$。乘以 $b$ 会置换这些类，且和等于 $\chi(b)$ 乘以自身。Mathlib 中的结论为 `MulChar.sum_eq_zero_of_ne_one`。

```lean
import Mathlib

theorem sum_character {q : ℕ} [NeZero q] (χ : DirichletCharacter ℂ q) (h : χ ≠ 1) :
    ∑ a : ZMod q, χ a = 0 := by
  obtain ⟨b, hb⟩ : ∃ b : (ZMod q)ˣ, χ b ≠ 1 := by
    by_contra! hall
    exact h (MulChar.ext fun b => by rw [hall b, MulChar.one_apply_coe])
  have key : χ b * ∑ a : ZMod q, χ a = ∑ a : ZMod q, χ a := by
    simp_rw [Finset.mul_sum, ← map_mul]
    exact Fintype.sum_bijective _ (Units.mulLeft_bijective b) _ _ fun _ => rfl
  have : (χ b - 1) * ∑ a : ZMod q, χ a = 0 := by rw [sub_mul, one_mul, key, sub_self]
  exact (mul_eq_zero.mp this).resolve_left (sub_ne_zero.mpr hb)
```
:::
