---
title: 答案与解法
---

## 自我检测

::: answer chk:ansg-opening
1. $\log x = 230.26$，所以$\log^2 x = 53019$和$e^{\sqrt{\log x}} = e^{15.17} \approx 3.9 \cdot 10^6$。这里两个函数的顺序是当$x$趋大时的顺序。
2. 当$q = x$时，每个同余类中恰好包含一个满足$n \le x$的数。所以对大多数类，$\psi(x; q, a) = \Lambda(n)$等于$0$，对其余的类则是对数。它不可能对所有类都接近同一个份额。
:::

::: answer chk:ansg-exceptional-term
1. 各类的$\chi_1(a)$之和为$0$，因为$\chi_1 \neq \chi_0$。所以坏的项相互抵消，主要项之和为$x$。
2. 它们来自因子$1 - \chi^*(p) p^{-s}$。证明并不将它们作为零点使用。它们在$\psi(x, \chi)$中的部分体现在@eq:anxf-imprimitive的附加项$O(\log q \log x)$中。
3. 我们需要$(1 - \beta_1) \log x = \log 10$，所以$x = 10^{1/(1 - \beta_1)}$。当$\beta_1 = 0.99$时，这就是$10^{100}$。
:::

::: answer chk:ansg-siegel
1. 此时$\chi_1 \chi = \chi_1^2$是主特征，$L(s, \chi_1^2)$在$1$处有极点。乘积在那里有二阶极点，所以@lem:ansg-disc不适用。
2. 不。任何不依赖于$\chi$的固定选择都给出一个常数。最小模只是让选择确定下来。
3. 乘积的系数$\chi_1(p) + \chi_2(p) + \chi_1 \chi_2(p)$可能是$-1$，所以系数不全$\ge 0$。此外在$1$处没有极点，所以不会用到$\lambda$。
:::

::: answer chk:ansg-ineffective
1. 例如“对所有的$n \ge n_0$，$2^n > n^2$”。检查$n = 5$并归纳，可以得到$n_0 = 5$。所以证明本身给出了这个数。
2. 对于$\varepsilon \ge \frac14$，有$\delta \ge \frac{1}{96}$。这时零点在$[1 - \delta, 1)$内，情形2中的$q_1$和$\beta_1$是已知的数。对更小的$\varepsilon$，零点可能在区间外。
3. 不。该定理允许一个例外，但没有说$\chi_{-163}$不是这个例外。不过我们可以直接知道值$L(1, \chi_{-163}) = 0.2461$。
:::

::: answer chk:ansg-zero
1. 由@eq:ansg-value-from-zero，当$1 - \beta \le \frac{1}{\log q}$时，$1 - \beta \ge \frac{1}{30 \log^3 q}$。对其他零点，$1 - \beta$更大。
2. 这一步需要$L(1 - \eta, \chi) > 0$。我们知道$L(1, \chi) > 0$，如果中间没有零点，符号就不变。如果中间有零点，$L(1 - \eta, \chi)$可能是负的，这时它与$\zeta(1 - \eta)$的乘积为正。
:::

::: answer chk:ansg-siegel-walfisz
1. 这就是$\psi(x) = x + O(x e^{-\kappa \sqrt{\log x}})$，即带误差项的素数定理。模$1$没有例外零点，所以当$q = 1$时，常数可以计算。
2. 当$q = (\log x)^3$时，有效界只给出$(1 - \beta_1) \log x \ge \frac{c_1 (\log x)^{-1/2}}{27 (\log \log x)^3}$。它趋于$0$，所以$x^{\beta_1 - 1}$不一定小。
3. 误差与份额的商至多是常数乘以$(\log x)^A e^{-\kappa \sqrt{\log x}}$，而它趋于$0$。
:::

::: answer chk:ansg-class-number
1. 由$a \le \sqrt 5$得$a \le 2$，且$b$是奇数。所以$b = \pm 1$，且$ac = 4$。这些形式是$(1, 1, 4)$和$(2, 1, 2)$。三元组$(2, -1, 2)$不是约化的，因为$a = c$且$b < 0$。所以$h(-15) = 2$。
2. 由$1 \ge \frac{1}{10} |D|^{1/4}$得$|D| \le 10^4$。
3. 我们有$\lfloor 2 \sqrt p \rfloor \le 2 \sqrt p < p + 1$，因为$(\sqrt p - 1)^2 > 0$。所以每个因式都是正数。
:::

::: answer chk:ansg-applications
1. 小于$30$的质数给出$28$、$27$、$25$、$23$、$19$、$17$、$13$、$11$、$7$、$1$。前三个含平方因子。所以共有$7$种：$30 = 7 + 23 = 11 + 19 = 13 + 17 = 17 + 13 = 19 + 11 = 23 + 7 = 29 + 1$。主要项是$0.944731 \cdot 11.98 = 11.3$。对这么小的$n$，两个数还相距很远。
2. 该定理要求的模$d^2$至多是$\log n$的固定次幂。当$d$接近$\sqrt n$时，模几乎为$n$。
3. 对于$\varepsilon > \frac12$，指数$A = \frac1\varepsilon$小于$2$。第8.6节对此范围有一个有效定理，其误差约为$x \exp(-(\log x)^\delta)$。当$x$较大时，该误差仍小于$\frac xq$。
:::

::: answer chk:ansg-computing
1. 当$a = 1$时，三元组是$(1, 0, 1)$、$(1, 0, 2)$、$(1, 1, 1)$和$(1, 1, 2)$，对应$n = 4, 8, 3, 7$。当$a = 2$时，有$n \ge 12$。所以$h(-3) = h(-4) = h(-7) = h(-8) = 1$。
2. 当$b \le a \le c$时，有$n = 4ac - b^2 \ge 4a^2 - a^2 = 3a^2$。
3. $\frac{\sqrt{991027}}{\pi} = 316.9$，所以大约是$317$。
:::

## 练习题

::: solution exr:ansg-range
我们有$\log^2 x = 530.19$，所以最大模是$q = 530$。模$1000$需要$\log x \ge \sqrt{1000} = 31.62$，所以$x \ge 5.42 \cdot 10^{13}$。
:::

::: solution exr:ansg-upper-l-one
前$q$项之和至多为$\sum_{n \le q} \frac1n \le \log q + 1$。由@eq:anch-l-tail取$s = 1$和$x = q$，其余部分至多为$q \cdot \frac1q = 1$。
:::

::: solution exr:ansg-small-class-numbers
由@eq:ansg-class-formula，得$h(D) = \frac{\sqrt{|D|}}{\pi} L(1, \chi_D)$。这得出$0.84217 \cdot 1.187410 = 1.0000$、$1.23281 \cdot 1.622311 = 2.0000$和$1.52656 \cdot 1.965202 = 3.0000$。因此，类数为$1$、$2$和$3$。
:::

::: solution exr:ansg-two-cases
*情形1：*$a$是有理数。那么$u = v = \sqrt 2$就是这样的一对。*情形2：*$a$是无理数。那么$u = a$和$v = \sqrt 2$就是这样的一对，因为$a^{\sqrt 2} = \sqrt 2^{\, 2} = 2$。

证明没有说明哪种情形成立。所以它只给出两个候选值，却没有给出一对解。这和西格尔定理的情形相同。（如今已知，通过一个难得多的定理，$a$是无理数。）
:::

::: solution exr:ansg-local-factors
设$u = p^{-s}$，$e_1 = \chi_1(p)$，且$e_2 = \chi_2(p)$。在$F$的欧拉乘积中，$p$的因子是
$$ \sum_{k \ge 0} b(p^k) u^k = \frac{1}{(1 - u)(1 - e_1 u)(1 - e_2 u)(1 - e_1 e_2 u)} . $$

- 对于$e_1 = e_2 = 1$来说是$(1 - u)^{-4}$，且$b(p^k) = \binom{k + 3}{3}$。
- 如果$e_1, e_2 \in \{1, -1\}$不同时为$1$，那么四个数$1, e_1, e_2, e_1 e_2$中有两个是$1$，两个是$-1$。因子为$(1 - u^2)^{-2}$。所以当$k$为偶数时$b(p^k) = \frac k2 + 1$，当$k$为奇数时$b(p^k) = 0$。
- 如果其中一个为$0$，另一个为$1$，则因数为$(1 - u)^{-2}$，且$b(p^k) = k + 1$。
- 如果其中一个为$0$，另一个为$-1$，则为$(1 - u^2)^{-1}$。那么当$k$为偶数时$b(p^k)$为$1$，当$k$为奇数时为$0$。
- 对于$e_1 = e_2 = 0$，有$(1 - u)^{-1}$，并且$b(p^k) = 1$。

所有这些数都是$\ge 0$。四个欧拉乘积的乘积绝对收敛，因此$b$是乘性的，并且对所有满足$b(1) = 1$的$n$，有$b(n) \ge 0$。对于$D = -3$和$D = -4$，素数$5$满足$e_1 = -1$和$e_2 = 1$，所以$b(5) = 0$，并且$b(25) = 2$。
:::

::: solution exr:ansg-way-back
设$\eta = \min\big( \frac C2 q^{-\varepsilon}, \frac18 \big)$。每个实零点都满足$\beta \le 1 - C q^{-\varepsilon} < 1 - \eta$。因此$L(s, \chi)$在$1 - \eta \le s \le 1$中没有零点，并且在$1$处为正，所以$L(1 - \eta, \chi) > 0$。由于$\zeta(1 - \eta) < 0$，@eq:ansg-two-below的左边在$s = 1 - \eta$处为负。因此
$$ L(1, \chi) \ge \frac \eta2 \, (256 \, q)^{-6 \eta} . $$
我们有$256^{-6\eta} \ge 256^{-3/4} = \frac{1}{64}$。函数$q^{-\varepsilon} \log q$至多为$\frac{1}{e \varepsilon}$，所以$6 \eta \log q \le \frac{3C}{e\varepsilon} \le \frac{3}{e \varepsilon}$。另外$\eta \ge \frac C8 q^{-\varepsilon}$。合起来
$$ L(1, \chi) \ge \frac{C}{1024} \, e^{-3/(e\varepsilon)} \, q^{-\varepsilon} . $$
如果能计算$C$，那么也能计算这个常数。
:::

::: solution exr:ansg-pi-form
设$L = \log x$。对于$L < 2^{A + 1} + 2$，两边都被一个依赖于$A$的常数界住。因此设$L \ge 2^{A + 1} + 2$和$q \le L^A$。分部求和给出
$$ \pi(x; q, a) = \frac{\theta(x; q, a)}{\log x} + \int_2^x \frac{\theta(t; q, a)}{t \log^2 t} \, dt . $$

$t$的取值范围。对于$\sqrt x \le t \le x$，我们有$\log t \ge \frac L2 \ge 2^A$。因此$q \le L^A \le 2^A (\log t)^A \le (\log t)^{A + 1}$。将$A + 1$代入$A$中的$\theta$的公式得$\theta(t; q, a) = \frac{t}{\varphi(q)} + O_A\big( t e^{-\kappa \sqrt{\log t}} \big)$。常数$\kappa$在$A$和$A + 1$中相同。

*小的$t$。* 对于$2 \le t \le \sqrt x$，$\theta(t; q, a)$和$\frac{t}{\varphi(q)}$都是$O(t)$。因此这部分积分，无论用其中哪一个，都是$O\big( \int_2^{\sqrt x} \frac{dt}{\log^2 t} \big) = O(\sqrt x)$。

*大的$t$时的误差。* 它至多是一个常数乘以$\int_{\sqrt x}^x e^{-\kappa \sqrt{\log t}} \, dt$。函数$\sqrt t \, e^{-\kappa \sqrt{\log t}}$在那里是递增的：它的对数是$\frac v2 - \kappa \sqrt v$，其中$v = \log t \ge 1$，并且导数$\frac12 - \frac{\kappa}{2 \sqrt v}$为正。所以
$$ \int_{\sqrt x}^x e^{-\kappa \sqrt{\log t}} \, dt \le \sqrt x \, e^{-\kappa \sqrt L} \int_0^x \frac{dt}{\sqrt t} = 2 x e^{-\kappa \sqrt L} . $$

*主项。* 剩下的是$\frac{1}{\varphi(q)} \big( \frac{x}{\log x} + \int_2^x \frac{dt}{\log^2 t} \big)$。分部积分表明，括号内是$\operatorname{li}(x) + \frac{2}{\log 2}$。误差$O(\sqrt x)$小于$x e^{-\kappa \sqrt L}$乘以一个常数。这就证明了该公式。
:::

::: solution exr:ansg-mobius
设$L = \log x$、$T = e^{\sqrt L}$和$q \le L^A$。我们可以假设$x$很大，这里的"很大"取决于$A$。对于其他$x$，该和有界。于是$\log(q(T + 2)) \le A \log L + \sqrt L + \log 2 \le 2 \sqrt L$。

*关于$\chi \neq \chi_0$的积分。* 级数$\frac{1}{L(s, \chi)} = \sum \mu(n) \chi(n) n^{-s}$在$\sigma > 1$时绝对收敛。设$b = 1 + \frac1L$。系数的绝对值至多为$1$。因此@exr:anxf-perron-mobius的误差在这里也是这样，只差一个绝对常数：
$$ \sum_{n \le x} \mu(n) \chi(n) = \frac{1}{2\pi i} \int_{b - iT}^{b + iT} \frac{x^s}{s \, L(s, \chi)} \, ds + O\Big( \frac{x L}{T} + 1 \Big) . $$

*新线.* 设 $\sigma_1 = 1 - \frac{c}{2 \log(q (T + 2))}$。对于 $|t| \le T$ 和 $\sigma \ge \sigma_1$，数 $s$ 位于区域 @prop:anzr-bounds-l 内。在此区域内，$L(s, \chi)$ 至多有一个零点，一个例外零点 $\beta_1$。若存在，则 @cor:ansg-zero 与 $\varepsilon = \frac{1}{4A}$ 相乘得 $1 - \beta_1 \ge C L^{-1/4}$。另一方面 $\log(q(T + 2)) \ge \sqrt L$，因此 $1 - \sigma_1 \le \frac{c}{2 \sqrt L}$。当 $x$ 足够大时，我们得到
$$ \sigma_1 - \beta_1 \ge C L^{-1/4} - \frac{c}{2 \sqrt L} \ge \frac{c}{2 \sqrt L} . $$
所以$\frac{x^s}{s \, L(s, \chi)}$在$\sigma_1 \le \sigma \le b$、$|t| \le T$上是全纯的。在该命题的两部分中
$$ \frac{1}{L(s, \chi)} = O\Big( \log(q (T + 2)) + \frac{1}{\sigma_1 - \beta_1} \Big) = O(\sqrt L) , $$
其中第二个分数仅在$\beta_1$存在时出现。

*三条边。* 水平边给出$O\big( \frac{x \sqrt L}{T} \big)$。左边上$\int_{-T}^T \frac{dt}{|\sigma_1 + it|} = O(\sqrt L)$，所以这条边给出$O(x^{\sigma_1} L)$。这里
$$ x^{\sigma_1} = x \exp\Big( - \frac{c L}{2 \log(q (T + 2))} \Big) \le x e^{-\frac c4 \sqrt L} . $$
由于$\kappa \le \frac c8$和$\kappa \le \frac14$，所有因子$L$都进入指数部分，和为$O_A(x e^{-\kappa \sqrt L})$。

*主特征。* 对于$\sigma > 1$
$$ \frac{1}{L(s, \chi_0)} = \frac{1}{\zeta(s)} \prod_{p \mid q} \frac{1}{1 - p^{-s}} = \sum_{m = 1}^\infty \frac{\mu(m)}{m^s} \cdot \sum_{d \in \mathcal{D}} \frac{1}{d^s} , $$
其中$\mathcal{D}$是满足$d \ge 1$且所有素因数都整除$q$的数的集合。所以
$$ \sum_{n \le x} \mu(n) \chi_0(n) = \sum_{d \in \mathcal{D}, \, d \le x} M\Big( \frac xd \Big) . $$
设$d \le e^{\sqrt L}$。则$\log \frac xd \ge L - \sqrt L \ge (\sqrt L - 1)^2$，并且由@thm:anxf-prime-number-error得$M(\frac xd) = O\big( \frac xd e^{-\kappa_0 (\sqrt L - 1)} \big)$。$\frac1d$在$\mathcal{D}$上的和是$\prod_{p \mid q} \frac{p}{p - 1}$。第$i$个素因子至少是$i + 1$，因此这个乘积至多为$1 + \omega$，其中$\omega$是$q$的素因子个数，并且$\omega = O(\log 2q)$。这些$d$给出$O\big( x \log(2q) e^{-\kappa_0 \sqrt L} \big)$。

对于$d > e^{\sqrt L}$，我们使用$|M(\frac xd)| \le \frac xd$和$\frac1d \le e^{-\frac12 \sqrt L} d^{-1/2}$。$d^{-1/2}$在$\mathcal{D}$上的和是$\prod_{p \mid q} (1 - p^{-1/2})^{-1} \le 4^\omega \le q^2$。因此这些$d$至多给出$x q^2 e^{-\frac12 \sqrt L}$。由于$q \le L^A$、$\kappa \le \frac{\kappa_0}{2}$和$\kappa \le \frac14$，两部分都是$O_A(x e^{-\kappa \sqrt L})$。对于$q = 1$，只出现$d = 1$，并且和是$M(x)$。

*各个类。* 由@eq:anch-orthogonality-chi，$\mu(n)$在类$a$上的和是$\frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \sum_{n \le x} \mu(n) \chi(n)$。这是$\varphi(q)$个和（有相同的界）的平均值。
:::

::: solution exr:ansg-cubefree
$m$是立方自由数当且仅当$\sum_{d^3 \mid m} \mu(d) = 1$，否则该和为$0$。设$R_3(n)$为方式的个数。@thm:ansg-prime-squarefree的证明在把$d^2$换成$d^3$后仍然成立。设$y = (\log n)^A$。对于$d > y$，至多有$\frac{n}{d^3}$个数$m < n$满足$d^3 \mid m$，合计为$O\big( \frac{n}{y^2} \big)$。对于$d \le y$，模数$d^3$至多为$(\log n)^{3A}$。由于$\varphi(d^3) = d^2 \varphi(d)$，$\frac{\mu(d)}{\varphi(d^3)}$的和的尾部为$O(\frac1y)$。因此对每个$A \ge 1$
$$ R_3(n) = \operatorname{li}(n) \prod_{p \nmid n} \Big( 1 - \frac{1}{p^2 (p - 1)} \Big) + O_A\Big( \frac{n}{(\log n)^A} \Big) . $$
对于$n = 10^6$，乘积遍历$p \neq 2, 5$，其值为$0.939396$。主项是$73861.4$，计数$73735$比它小$0.17$%。遍历所有素数的乘积是$0.697501$，所以每个大的$n$都有这样的表示。
:::

::: solution exr:ansg-totient-mean
由$\varphi(m) = m \prod_{p \mid m} (1 - \frac1p)$得$\frac{\varphi(m)}{m} = \sum_{d \mid m} \frac{\mu(d)}{d}$。所以
$$ \sum_{p \le x} \frac{\varphi(p - 1)}{p - 1} = \sum_{d < x} \frac{\mu(d)}{d} \, \pi(x; d, 1) . $$
设$L = \log x$和$y = L^2$。对于$d > y$，我们使用$\pi(x; d, 1) \le \frac xd$。这些$d$至多贡献$x \sum_{d > y} d^{-2} = O\big( \frac{x}{L^2} \big)$。对于$d \le y$，@thm:ansg-siegel-walfisz且$A = 2$，得到$\pi(x; d, 1) = \frac{\operatorname{li}(x)}{\varphi(d)} + O(x e^{-\kappa \sqrt L})$。误差之和为$O(x \log(2L) e^{-\kappa \sqrt L})$。主项是$\operatorname{li}(x)$乘以$\frac{\mu(d)}{d \varphi(d)}$在$d \le y$上的和。完整的和是$\prod_p \big( 1 - \frac{1}{p(p - 1)} \big)$，而它在$y$之后的尾部趋于$0$。我们除以$\pi(x) \sim \operatorname{li}(x) \sim \frac xL$，就得到要证的结论。

对于$x = 10^3, 10^4, 10^5, 10^6$，平均值是$0.38249$、$0.37498$、$0.37436$和$0.37403$。极限是$0.373956$。
:::

::: solution exr:ansg-shifted-squarefree
计数为$\sum_{d \le \sqrt{x + 2}} \mu(d) \, \# \{ p \le x : p \equiv -2 \; (\operatorname{mod} d^2) \}$。对于偶$d$，只有$p = 2$可能，而$p + 2 = 4$是一项。对于奇$d$，模$d^2$的类$-2$与$d^2$互素。如同@thm:ansg-prime-squarefree中关于$y = (\log x)^{2A}$的情形，@thm:ansg-siegel-walfisz用于$d \le y$，而对于$d > y$，界$\frac{x + 2}{d^2}$就足够了。因此对每个$A \ge 1$和$x \ge 3$，计数为
$$ \operatorname{li}(x) \prod_{p > 2} \Big( 1 - \frac{1}{p(p - 1)} \Big) + O_A\Big( \frac{x}{(\log x)^A} \Big) . $$
乘积是$2 \cdot 0.373956 = 0.747912$。对于$x = 10^6$，主项是$58805.7$，计数是$58692$。
:::

::: solution exr:ansg-tatuzawa
设$C_0 = \frac{\varepsilon^3}{7776}$和$\delta = \frac{\varepsilon}{48} \le \frac18$。假设模$q$的$\chi$*违反*该界：$L(1, \chi) < C_0 q^{-\varepsilon}$。对于$q < 8$，实的本原特征为$\chi_D$，其中$D = -3, -4, 5, -7$。它们在$1$处的值是$0.6046$、$0.7854$、$0.4304$和$1.1874$，全都大于$C_0$。所以$q \ge 8$。

*违反者有一个靠近 1 的零点。* 假设$L(s, \chi)$在$[1 - \delta, 1)$中没有零点。那么@eq:ansg-two-below在$s = 1 - \delta$处（按照西格尔证明的情形 1）给出
$$ L(1, \chi) \ge \frac \delta2 \, (256 \, q)^{-6\delta} = \frac{\varepsilon}{96} \cdot 256^{-\varepsilon/8} q^{-\varepsilon/8} \ge \frac{\varepsilon}{192} \, q^{-\varepsilon} \ge C_0 q^{-\varepsilon} . $$
这里$256^{\varepsilon/8} \le 256^{1/8} = 2$。这是矛盾。所以违反者有一个零点$\beta$，其中$1 - \delta \le \beta < 1$。

*两个违反者。* 假设$\chi_1 \neq \chi_2$的模$q_1 \le q_2$都违反该界。设$\beta_1 \in [1 - \delta, 1)$是$L(s, \chi_1)$的一个零点。由@eq:ansg-four-below在$s = \beta_1$处
$$ \lambda = L(1, \chi_1) L(1, \chi_2) L(1, \chi_1 \chi_2) \ge \frac{1 - \beta_1}{2} \big( 256 \, (q_1 q_2)^2 \big)^{-\varepsilon/8} \ge \frac{1 - \beta_1}{4} \, q_2^{-\varepsilon/2} . $$
由上可知，我们有两个界限。

- $L(1, \chi_1) \le 3 (1 - \beta_1) \log^2 q_1$。当$1 - \beta_1 \le \frac{1}{\log q_1}$时，这就是@eq:ansg-value-from-zero。否则右边大于$3 \log q_1$，而这至少是$\log q_1 + 2$。然后@exr:ansg-upper-l-one给出结论。
- $|L(1, \chi_1 \chi_2)| \le \log(q_1 q_2) + 2 \le 2 \log q_2 + 2 \le 3 \log q_2$，因为 $\log q_2 \ge \log 8 > 2$。

我们相除。未知的因子$1 - \beta_1$消去了，并且由$q_1 \le q_2$
$$ L(1, \chi_2) \ge \frac{q_2^{-\varepsilon/2}}{36 \log^3 q_2} . $$
由$\log y \le y$和$y = q_2^{\varepsilon/6}$得$\log^3 q_2 \le \frac{216}{\varepsilon^3} \, q_2^{\varepsilon/2}$。所以$L(1, \chi_2) \ge \frac{\varepsilon^3}{36 \cdot 216} q_2^{-\varepsilon} = C_0 q_2^{-\varepsilon}$。这与$\chi_2$的选择矛盾。因此至多有一个违反者。
:::

::: solution exr:ansg-grh-class-number
设 $\chi = \chi_D$ 和 $q = |D| \ge 3$。令 $\eta = \frac{1}{6 \log(256 q)}$，使得 $\eta < \frac18$。由假设 $L(s, \chi)$ 在 $1 - \eta \le s \le 1$ 上无零点，所以 $L(1 - \eta, \chi) > 0$。由于 $\zeta(1 - \eta) < 0$，由 @eq:ansg-two-below 可得
$$ L(1, \chi) \ge \frac \eta2 \, (256 \, q)^{-6\eta} = \frac{1}{12 e \log(256 q)} . $$
由@eq:ansg-class-formula$h(D) \ge \frac{\sqrt{|D|}}{\pi} L(1, \chi_D)$对所有$D < 0$成立。所以
$$ h(D) \ge \frac{\sqrt{|D|}}{12 \pi e \, \log(256 |D|)} . $$
对于$|D| \ge 3$我们有$\log(256 |D|) \le \big( 1 + \frac{\log 256}{\log 3} \big) \log |D| \le 6.05 \log |D|$，和$12 \pi e < 102.5$。所以$c = \frac{1}{621}$是可能的。

该证明仅依赖于 $[\frac78, 1)$ 中没有实零点这一事实。在这一假设下，$h(D) = 1$ 推出 $\sqrt{|D|} \le 102.5 \log(256 |D|)$，而 $|D| \ge 5 \cdot 10^6$ 表明这是错误的。因此，有限搜索将找到所有类数为 $1$ 的 $D$。
:::

::: solution exr:ansg-heilbronn
实部为正的 $L(s, \chi_1)$ 的零点，是诱导 $\chi_1$ 的本原特征所对应 L 函数的零点。因此设 $\chi_1$ 为模 $k$ 的本原特征。对于 $k = 1$，该函数为 $\zeta(s)$。由无零点区域，$\sigma_0 = \operatorname{Re} \rho$ 满足 $\frac12 < \sigma_0 < 1$。假设对固定的 $H$ 和无穷多个 $D$，有 $h(D) \le H$。我们只考虑这些 $D$，令 $|D| \to \infty$，并寻求矛盾。常数可能依赖于 $\chi_1$、$\rho$ 和 $H$。令 $\chi = \chi_D$、$x = |D|$ 和
$$ T = \sum_{n = 1}^\infty \chi_1(n) \, r(n) \, n^{-\rho} e^{-n/x} . $$

*第一种方法：$T \to 0$。* 对于 $\sigma > 1$，我们有 $\sum \chi_1(n) r(n) n^{-s} = L(s, \chi_1) L(s, \chi_1 \chi)$。对于 $u > 0$，函数 $e^{-u}$ 在直线 $\operatorname{Re} w = 2$ 上是 $\frac{1}{2\pi i} \int \Gamma(w) u^{-w} \, dw$ 的：将直线向左平移，得到留数 $\frac{(-u)^m}{m!}$。所以
$$ T = \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} L(\rho + w, \chi_1) \, L(\rho + w, \chi_1 \chi) \, \Gamma(w) \, x^w \, dw . $$
由 @cor:anzf-gamma-size 可知，函数 $\Gamma(w)$ 在竖直条带中指数衰减，而 L 函数至多呈幂次增长。因此我们可以将直线移至 $\operatorname{Re} w = -\sigma_0 > -1$。对于 $|D| > k$，特征 $\chi$ 与 $\overline{\chi_1}$ 不同，且都是本原特征，所以 $\chi_1 \chi$ 不是主特征。中间的极点就是这些。

- 在$w = 0$处，函数$\Gamma(w)$有一个简单极点，但$L(\rho, \chi_1) = 0$。因此没有留数。这里使用了该假设。
- 若$k = 1$，则$L(s, \chi_1) = \zeta(s)$在$w = 1 - \rho$处有极点。留数为$L(1, \chi) \Gamma(1 - \rho) x^{1 - \rho}$。由于$L(1, \chi) = \frac{\pi h(D)}{\sqrt{|D|}}$，它为$O(|D|^{\frac12 - \sigma_0})$且趋于$0$。

在新直线上，该变量为 $s = \rho + w = i\tau$。令 $\eta = \frac{\sigma_0 - 1/2}{4}$。由 @prop:anch-convexity 和 @thm:anzf-convexity 可知，$L(i\tau, \chi_1)$ 至多是某个常数乘以 $|\tau| + 2$ 的幂。诱导 $\chi_1 \chi$ 的本原特征的模至多为 $k|D|$。对每个素数 $p \mid kD$，可能多一个因子 $1 - \psi(p) p^{-i\tau}$，其绝对值至多为 $2$。这些因子的乘积至多是 $kD$ 的约数个数，而这个数目是 $O_\eta(|D|^\eta)$。所以 $L(i\tau, \chi_1 \chi)$ 是 $O\big( |D|^{\frac12 + 2\eta} \big)$ 乘以 $|\tau| + 2$ 的幂。因此新直线上的积分是 $O\big( |D|^{\frac12 + 2\eta - \sigma_0} \big)$，它趋于 $0$。

*第二种方法：利用形式。* 由练习中的结论，$T$ 等于所有约化形式 $f = (a, b, c)$ 和所有 $(u, v) \neq (0, 0)$ 对应的 $\chi_1(m) m^{-\rho} e^{-m/x}$ 与 $m = f(u, v)$ 之和的一半。这样的形式至多有 $H$ 个，且 $a \le \sqrt{|D|/3}$。

$v \neq 0$项。我们有$f(u, v) = a \big( u + \frac{bv}{2a} \big)^2 + Q$与$Q = \frac{|D| v^2}{4a}$。对于固定的$v$，数值$u + \frac{bv}{2a}$彼此之间的距离为$1$。因此，对$u$的求和至多为
$$ e^{-Q/x} \Big( 2 Q^{-\sigma_0} + \int_{-\infty}^\infty (a y^2 + Q)^{-\sigma_0} \, dy \Big) = e^{-v^2/(4a)} \, O\big( Q^{-\sigma_0} + a^{-\frac12} Q^{\frac12 - \sigma_0} \big) , $$
且积分收敛，因为 $2\sigma_0 > 1$。现在对 $v \ge 1$求和。第一部分给出 $O\big( (a/|D|)^{\sigma_0} \big) = O(|D|^{-\sigma_0/2})$。对于第二部分
$$ \sum_{v \ge 1} v^{1 - 2\sigma_0} e^{-v^2/(4a)} \le \int_0^\infty v^{1 - 2\sigma_0} e^{-v^2/(4a)} \, dv = O(a^{1 - \sigma_0}) . $$
与$a^{-\frac12} (|D|/a)^{\frac12 - \sigma_0}$一起，所有$a$的幂次都抵消，得到$O(|D|^{\frac12 - \sigma_0})$。因此，含有$v \neq 0$的项趋于$0$。

*含 $v = 0$ 的项。* 这里 $f(u, 0) = a u^2$，而 $u$ 和 $-u$ 给出相同的结果。所以这些项等于对所有形式求和 $\chi_1(a) a^{-\rho} \sum_{u \ge 1} \chi_1(u)^2 u^{-2\rho} e^{-a u^2/x}$。由于 $\frac ax \le \frac{1}{\sqrt{3|D|}}$ 趋于 $0$，且 $\sum u^{-2\sigma_0}$ 收敛，所以内层和在所有形式上一致趋于 $L(2\rho, \chi_1^2)$。这个数不是 $0$，因为 $\operatorname{Re} 2\rho > 1$。由于 $T \to 0$，我们已证明
$$ P(D) = \sum_{(a, b, c)} \chi_1(a) \, a^{-\rho} \to 0 , $$
对每个约化形式有一个项。现在我们证明$P(D)$不能趋近于$0$。

*不整除 $D$ 的素数。* 设 $p \mid a$ 和 $p \nmid D$。由 $D = b^2 - 4ac$ 得 $\chi_D(p) = 1$。对这样的素数及所有 $j \ge 1$，当 $p$ 为奇数时，同余式 $b^2 \equiv D \pmod{4 p^j}$ 有解，这是由亨泽尔引理；当 $p = 2$ 时也有解，因为 $D \equiv 1 \pmod 8$。由 $b$ 可知 $b + 2p^j$ 也是解，所以可取 $-p^j < b \le p^j$。若 $p^j < \frac12 \sqrt{|D|}$，则 $c = \frac{b^2 + |D|}{4p^j} > p^j$，且 $(p^j, b, c)$ 是约化形式。不同的 $j$ 对应不同的形式，所以 $j$ 的可能取值少于 $H$ 个。因此每个这样的 $p$ 至少为 $\big( \frac12 \sqrt{|D|} \big)^{1/H}$，而这一下界趋于无穷。使 $a$ 含有这种素因子的形式，给 $P(D)$ 贡献 $o(1)$。

*整除 $D$ 的素数。* 在其余形式中，$a$ 的所有素因子都整除 $D$。于是 $a$ 无平方因子。因为若 $p$ 为奇数且 $p^2 \mid a$，则 $p \mid b$ 和 $p^2 \mid D$，这对基本 $D$ 是不可能的。若 $4 \mid a$ 且 $D = 4g$，则 $b$ 为偶数且 $g \equiv (\frac b2)^2 \pmod 4$，但 $g \equiv 2$ 或 $3$。反过来，设 $a$ 是整除 $D$ 的不同素数之积。则 $b^2 \equiv D \pmod{4a}$ 模 $2a$ 恰有一个解：对奇素数 $p \mid a$，它给出 $p \mid b$；而素数 $2$ 的条件决定 $b$ 模 $2$，当 $a$ 为偶数时模 $4$。取 $b$ 满足 $-a < b \le a$。由于 $-b$ 也是解，所以 $b = 0$ 或 $b = a$。因此，每个这样的 $a$ 对应一个候选 $(a, b, c)$，而它约化当且仅当 $c \ge a$。当 $a < \frac12 \sqrt{|D|}$ 时成立，因为 $c \ge \frac{|D|}{4a}$。

*素数的个数。* 设$\omega$为整除$D$的素数的个数，设$D_0$为其乘积。在$|D| > 24$中，最大的那个是$p \ge 5$。数$D_0/p$有$2^{\omega - 1}$个因数，这些因数成对出现，每对的乘积为$D_0/p$。其中较小的一个至多为$\sqrt{|D|/5} < \frac12 \sqrt{|D|}$，因此可得到一个约化形式。故得$2^{\omega - 2} \le H$。

*结尾。* 未被约简的候选项有 $a \ge \frac12 \sqrt{|D|}$。它们至多有 $2^\omega \le 4H$ 个。因此我们可以将它们的项相加，误差为 $O(|D|^{-\sigma_0/2})$，并
$$ P(D) = \prod_{p \mid D} \big( 1 + \chi_1(p) \, p^{-\rho} \big) + o(1) . $$
每个因子的绝对值至少为 $1 - 2^{-1/2}$。因此，乘积的绝对值至少为 $(1 - 2^{-1/2})^{\omega}$，且 $\omega$有界。这与 $P(D) \to 0$矛盾。所以 $h(D) \to \infty$。

与@exr:ansg-grh-class-number结合，我们对$h(D) \to \infty$在两种情形下完成了证明：广义黎曼假设成立或不成立。无论哪种情形都不必已知。这是首个证明，且早于西格尔定理。
:::

::: solution exr:ansg-class-number-sum
设 $K = \frac{c'}{2}$。我们以误差 $O(X^{5/4} \log X)$证明该命题。所有关于 $D$ 的求和均针对基本判别式。

*短和.* 由@eq:ansg-class-formula可知，$h(D)$的和为$\frac1\pi \sum \sqrt{|D|} \, L(1, \chi_D) + O(1)$。误差来自$D = -3$和$D = -4$。由@thm:anch-polya-vinogradov及分部求和，$L(1, \chi_D)$中满足$n > X$的项相加得$O\big( \frac{\sqrt X \log X}{X} \big)$。对所有$D$而言，总代价为$O(X \cdot \sqrt X \cdot X^{-1/2} \log X) = O(X \log X)$。因此，对于$1 \le Y \le X$，我们需要这些和。
$$ S(Y) = \sum_{n \le X} \frac{1}{n} \, M(Y; n) , \qquad M(Y; n) = \sum_{-Y < D < 0} \chi_D(n) . $$

*判别式。* 对于 $D < 0$，基本判别式为 $-k$ 且 $k \equiv 3 \pmod 4$，$-4k$ 且 $k \equiv 1 \pmod 4$，以及 $-8k$ 且 $k$ 为奇数，其中 $k \ge 1$ 为奇数且无平方因子。

*不是平方数的 $n$。* 设 $n = 2^j m$，其中 $m$ 为奇数。对于 $D = -4k$ 和 $D = -8k$，当 $j \ge 1$ 时 $\chi_D(n) = 0$。若 $j = 0$，则 $n = m$ 不是平方数，且 $\chi_D(n)$ 等于 $\pm \big( \frac km \big)$，其符号与 $k$ 无关。对于 $D = -k$，有 $\chi_D(n) = \chi_{-k}(2)^j \big( \frac{-1}{m} \big) \big( \frac km \big)$，而 $\chi_{-k}(2)$ 取决于 $k$ 模 $8$。关于 $k$ 模 $4$ 的条件以及因子 $\chi_{-k}(2)^j$，是模 $8$ 的四个特征之和的组合，系数绝对值至多为 $1$。所以 $M(Y; n)$ 至多是 $12$ 个和之和
$$ \sum_{k < Z} \mu(k)^2 \psi(k) \, \Big( \frac km \Big) , \qquad Z \le Y , $$
特征 $\psi$ 模 $8$。由 @lem:anch-conductor-product，若 $m$ 不是平方数，则乘积 $\psi \cdot \big( \frac \cdot m \big)$ 不是主特征。若 $m$ 是平方数，则 $j$ 为奇数，因为 $n$ 不是平方数。此时只出现 $D = -k$。函数 $\chi_{-k}(2)$ 在 $k \equiv 7$ 时为 $1$，在 $k \equiv 3 \pmod 8$ 时为 $-1$。它在各类上的和为 $0$，所以 $\psi$ 从不是主特征。在所有情形中，都有一个模 $8m$ 的非主特征。记 $\mu(k)^2 = \sum_{e^2 \mid k} \mu(e)$。由 @thm:anch-polya-vinogradov，每个和都是
$$ O\Big( \sum_{e \ge 1} \min\Big( \frac{Z}{e^2} , W \Big) \Big) = O\big( \sqrt{Z W} \big) , \qquad W = \sqrt n \, \log 2n . $$
所以 $M(Y; n) = O\big( \sqrt Y \, n^{1/4} \log 2n \big)$，而所有这些 $n \le X$ 加到 $S(Y)$ 上共给出 $O\big( \sqrt Y \, X^{1/4} \log X \big)$。

*平方数。* 设 $n = m^2$。则 $M(Y; n)$ 是满足 $-Y < D < 0$ 和 $\gcd(D, m) = 1$ 的 $D$ 的个数。先设 $m$ 为奇数。一个固定的模 $4$ 奇类中包含
$$ \frac Z4 \prod_{p > 2} \Big( 1 - \frac{1}{p^2} \Big) \prod_{p \mid m} \frac{1 - 1/p}{1 - 1/p^2} + O\big( 2^{\omega(m)} \sqrt Z \big) = \frac{2}{\pi^2} \, g(m) \, Z + O\big( 2^{\omega(m)} \sqrt Z \big) $$
与 $m$ 互素的无平方因子数 $k < Z$，其中 $g(m) = \prod_{p \mid m} \frac{p}{p + 1}$ 和 $\omega(m)$ 是质因数的个数。三种类型分别有 $Z = Y$、$Z = \frac Y4$ 和两倍的 $Z = \frac Y8$，因此 $\frac{2}{\pi^2} g(m) Y$ 的因子是 $1 + \frac14 + \frac14 = \frac32$。对于偶数 $m$，只剩下第一类，并且 $1 = \frac32 \cdot \frac23$ 在 $g(m)$ 中再次以 $\frac23$ 为因子，得到 $p = 2$。所以
$$ M(Y; m^2) = \frac{3}{\pi^2} \, g(m) \, Y + O\big( 2^{\omega(m)} \sqrt Y \big) . $$

*和.* 我们除以 $m^2$ 并在 $m \le \sqrt X$ 上相加。完整的和具有欧拉乘积
$$ \sum_{m = 1}^\infty \frac{g(m)}{m^2} = \prod_p \Big( 1 + \frac{p}{p + 1} \cdot \frac{1}{p^2 - 1} \Big) . $$
由于$\frac{3}{\pi^2} = \frac12 \prod_p (1 - p^{-2})$，且由于$\big( 1 - \frac{1}{p^2} \big) \big( 1 + \frac{p}{(p + 1)(p^2 - 1)} \big) = 1 - \frac{1}{p^2} + \frac{1}{p(p + 1)} = 1 - \frac{1}{p^2(p + 1)}$，主项是$K Y$。余项花费$O(Y X^{-1/2})$。因此$S(Y) = K Y + O\big( \sqrt Y \, X^{1/4} \log X \big)$成立于$1 \le Y \le X$。用$\sqrt{|D|}$进行部分求和得到
$$ \sum_{-X < D < 0} \sqrt{|D|} \sum_{n \le X} \frac{\chi_D(n)}{n} = K X^{3/2} - \int_0^X \frac{K y}{2 \sqrt y} \, dy + O\big( X^{5/4} \log X \big) = \frac{2K}{3} X^{3/2} + O\big( X^{5/4} \log X \big) . $$
我们除以$\pi$，再除以$\frac{2K}{3\pi} = \frac{c'}{3\pi}$。

*数值。* 这里有$c' = 0.881514$和$\frac{c'}{3\pi} = 0.0935315$。对于$X = 10^6$，公式给出$93531500$，类数之和为$93532818$。
:::

::: solution exr:ansg-goldfeld
这是一个带围道积分的版本。戈德菲尔德的短文@goldfeld1974题为“西格尔定理的一个简单证明”。

*核。* 对于$y > 0$，令$k(y) = \frac{1}{2\pi i} \int \frac{y^s}{s(s + 1) \cdots (s + 4)} \, ds$在直线$\sigma = 2$上。对于$y < 1$，我们将直线向右移动，并得到$k(y) = 0$。对于$y \ge 1$，我们将其向左移动，并在$0, -1, \dots, -4$处收集留数：
$$ k(y) = \sum_{j = 0}^4 \frac{(-1)^j y^{-j}}{j! \, (4 - j)!} = \frac{1}{24} \Big( 1 - \frac1y \Big)^4 . $$

*设定。* 设 $\delta = \min(\frac\varepsilon4, \frac18)$，并设 $f(s) = \sum b_n n^{-s}$ 的系数为 $b_n \ge 0$，满足 $b_1 = 1$。设 $\beta \in [1 - \delta, 1)$，且
$$ I = \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} f(s + \beta) \, \frac{x^s}{s(s + 1) \cdots (s + 4)} \, ds = \sum_{n \le x} \frac{b_n}{24 \, n^\beta} \Big( 1 - \frac nx \Big)^4 \ge \frac{1}{384} \qquad (x \ge 2) . $$
最后一步只保留 $n = 1$。现在设 $f$ 在 $\sigma \ge 0$ 上全纯，只在 $1$ 处有一个一阶极点，留数为 $\lambda$。我们把积分线移到 $\sigma = -\beta$，此时 $s + \beta = i\tau$ 成立。在 $s = 1 - \beta$ 处的极点至多贡献 $\frac{\lambda x^{1 - \beta}}{1 - \beta}$，因为分母中的其他因子都大于 $1$。在 $s = 0$ 处的极点贡献 $\frac{f(\beta)}{24}$。点 $-1$ 位于新积分线的左侧。

*情形1。* 假设没有满足下述条件的 $L(s, \chi)$：它具有实的本原特征 $\chi$，并且在 $[1 - \delta, 1)$ 内有零点。取 $f = \zeta(s) L(s, \chi)$ 和 $\beta = 1 - \delta$。则 $f(\beta) < 0$。由 @prop:anch-convexity 和 @thm:anzf-convexity 得 $f(i\tau) = O\big( q^{3/4} (|\tau| + 2)^{3/2} \big)$。在新积分线上，分母至少为 $c_\delta (|\tau| + 1)^5$。因此新的积分是 $O_\delta(q^{3/4} x^{-7/8})$。对于 $x = Bq$，当 $B$ 足够大且依赖于 $\delta$ 时，它小于 $\frac{1}{768}$。这样就剩下 $\frac{\lambda x^\delta}{\delta} \ge \frac{1}{768}$。所以 $L(1, \chi) \ge c(\varepsilon) q^{-\delta}$，其中的常数可以算出。

*情形2.* 假设$L(\beta, \chi_1) = 0$对一个实原始$\chi_1$模$q_1$及一个$\beta \in [1 - \delta, 1)$成立。我们固定$\chi_1$和$\beta$。对于一个实原始$\chi \neq \chi_1$模$q$，令$f = F$为四个函数的乘积。由@lem:ansg-four-factors可知，它具有我们需要的性质，且$F(\beta) = 0$。特征$\chi_1 \chi$由一个模不超过$q_1 q$的原始特征诱导。在素数$p \mid q_1 q$处的额外因子，在线$\sigma = 0$上每个至多为$2$，合计为$O\big( (q_1 q)^{1/12} \big)$。因此，用$\frac{1}{12}$代替$\varepsilon$的凸性界给出$F(i\tau) = O_{q_1}\big( q^{5/4} (|\tau| + 2)^{7/3} \big)$。新的积分是$O_{q_1, \beta}(q^{5/4} x^{-7/8})$。对于$x = Bq^2$，当其具有依赖于$q_1$和$\beta$的较大$B$时，它小于$\frac{1}{768}$。故
$$ L(1, \chi_1) \, L(1, \chi) \, L(1, \chi_1 \chi) = \lambda \ge \frac{1 - \beta}{768} \, (B q^2)^{-\delta} . $$
我们除以$L(1, \chi_1) L(1, \chi_1 \chi) = O_{q_1}(\log 2q)$，再除以$q^{-2\delta} \ge q^{-\varepsilon/2}$。所以$L(1, \chi) \ge C q^{-\varepsilon}$。特征 $\chi_1$ 只需要一个更小的常数。
:::

::: solution exr:ansg-compute
在 `examples` 中运行命令 `go test -v ./T3/siegel -args -long`，可计算所有类数并核对这份列表。

| $D$ | $h(D)$ | $L(1, \chi_D)$ | $L(1, \chi_D) \log \log \lvert D \rvert$ |
|---|---|---|---|
| $-163$ | $1$ | $0.24607$ | $0.4006$ |
| $-991027$ | $63$ | $0.19881$ | $0.5219$ |
| $-462883$ | $46$ | $0.21241$ | $0.5456$ |
| $-427$ | $2$ | $0.30406$ | $0.5477$ |
| $-67$ | $1$ | $0.38381$ | $0.5512$ |
| $-222643$ | $33$ | $0.21971$ | $0.5516$ |
| $-111763$ | $24$ | $0.22553$ | $0.5533$ |
| $-958483$ | $66$ | $0.21179$ | $0.5555$ |
| $-166147$ | $29$ | $0.22351$ | $0.5558$ |
| $-546067$ | $51$ | $0.21682$ | $0.5596$ |

数 $-163$ 远小于其他所有数值。后面的数值分布在 $0.52$ 到 $0.56$ 之间，随着 $|D|$ 增大并没有下降。这与大小为 $\frac{1}{\log \log |D|}$ 的下界相符。一张直到 $10^6$ 的表不能证明这样的下界，而 $\log \log 10^6$ 只有 $2.63$。
:::

::: solution exr:ansg-lean
在第二种情形中，$C$ 和 $f(i_0)$ 中较小的那个对所有 $i$ 都是常数。

```lean
import Mathlib

theorem constant_of_two_cases {ι : Type*} (f : ι → ℝ) (hf : ∀ i, 0 < f i) (A : Prop)
    (h₁ : A → ∃ C > 0, ∀ i, C ≤ f i)
    (h₂ : ¬A → ∃ i₀, ∃ C > 0, ∀ i, i ≠ i₀ → C ≤ f i) :
    ∃ C > 0, ∀ i, C ≤ f i := by
  by_cases hA : A
  · exact h₁ hA
  · obtain ⟨i₀, C, hC, h⟩ := h₂ hA
    refine ⟨min C (f i₀), lt_min hC (hf i₀), fun i => ?_⟩
    by_cases hi : i = i₀
    · subst hi
      exact min_le_right _ _
    · exact (min_le_left _ _).trans (h i hi)
```

这一行 `by_cases hA : A` 用到了：对任意命题 $A$，$A$ 要么为真，要么为假。在 Lean 中，这就是 `Classical.em` 背后的选择公理。程序无法执行这一行，因为它必须判定 $A$。所以这个证明没有给出具体数值。
:::
