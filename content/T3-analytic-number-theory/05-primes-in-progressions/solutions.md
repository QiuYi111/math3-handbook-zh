---
title: 答案与解法
---

## 自我检测

::: answer chk:anpr-opening
1. 这些类中的所有数都是3的倍数。3类包含质数3，不包含其他质数。6类不含任何质数。
2. $N$与6互素，因此其质因数为$\equiv 1$或$5 \pmod 6$。若全部为$\equiv 1$，则$N \equiv 1$。模12下，有1、5、7和11这几个类，且$77 = 7 \cdot 11 \equiv 5 \pmod{12}$在类5中没有质因数。
3. 这些数是 $1, 6, 11, 16, 21, 26$。只有 11 和 $16 = 2^4$是质数幂，所以 $\psi(30; 5, 1) = \log 11 + \log 2 = 3.09$。
:::

::: answer chk:anpr-reduction
1. $\frac12 \big( \chi_0(n) + \chi_{-4}(n) \big)$.
2. 证明仅使用了$|\chi(p)| \le 1$和所有素数的求和。能整除$q$的素数会使结果为0，这使得总和变小。
3. 在$\frac{L'(s, \chi)}{L(s, \chi)}$对$[1, 2]$的估计中，若$L(1, \chi) = 0$成立，则$\log L(s, \chi)$包含$-\log \frac{1}{s - 1}$，且此项可抵消主项。
:::

::: answer chk:anpr-complex
1. $L(s, \chi_0)$ 在 1 处的留数是 $\frac45$。极限是 $\frac45 \cdot (0.8648^2 + 0.2042^2) \cdot 0.4304 = 0.2719$。最后一行给出 $0.001 \cdot 272.44 = 0.2724$。
2. 例如 $q = 3, 4, 8$：每个单位都有平方 1。（完整的列表是 3, 4, 6, 8, 12, 24。）至多有一个字符 $\chi \ne \chi_0$ 在位置 1 处为零。对于 $q = 3$ 和 $q = 4$，只有一个这样的字符，该命题仅说明存在一个简单零点。
3. 在这一假设下，$P(s) \to \infty$对于$s \to 1$成立，因为存在$L(s, \chi_0)$的极点。对于有限多个素数幂$p^k \equiv 1$，@eq:anpr-product中的和保持有界。但$p^{\varphi(q)} \equiv 1$对每一个$p \nmid q$都成立，因此无论如何都存在无穷多个。
:::

::: answer chk:anpr-real
1. $r(45) = r(9) r(5) = 1 \cdot 2 = 2$，以及$45 = 3^2 + 6^2$给出8组带符号且有序的组合。$r(50) = r(2) r(25) = 1 \cdot 3 = 3$，和$50 = 1^2 + 7^2 = 5^2 + 5^2$给出$8 + 4 = 12$组。
2. 现在 $|E(x)| \le E$ 加上 $E = \frac12 \sqrt q \log q$。 用 $\sqrt x = 4eE$ 我们得到 $x L(1, \chi) \ge E$，所以 $L(1, \chi) \ge \frac{1}{16 e^2 E}$。 所以 $c = \frac{1}{8 e^2}$。
3. 第一步中，复特征$r(n)$一般不是实数，因此不能忽略某些项。其他步骤对所有$\chi \ne \chi_0$都成立。
:::

::: answer chk:anpr-dirichlet
1. 第三步，作除法。等式@eq:anpr-times-l仍然成立，但其左边为0。第一、二、四步仍然成立，第五步没有可用的输入。由@eq:anpr-ghost可以预期，关于这个$\chi$的和为$-\log x + O_q(1)$。
2. 对这两个类分别列出@eq:anpr-mertens，再相减。项$\frac12 \log\log x$相消，极限为$B(4, 1) - B(4, 3) = -0.334981\ldots$
3. 若$d = \gcd(a, q) > 1$，则$d$整除这个类中的所有数。因此该类至多包含一个素数，且和保持有界。
:::

::: answer chk:anpr-asymptotic
1. 于是$\chi^2 = \chi_0$，并且$L(\sigma, \chi_0)^3 \, |L(\sigma + it, \chi_0)|^4 \, |L(\sigma + 2it, \chi_0)| \ge 1$。这是在不计入整除$q$的质数时$\zeta(s)$的不等式，它证明了$\zeta(1 + it) \ne 0$。
2. 极限是 0。如果这个类中的$\Lambda(n) \ne 0$不为零，那么$n$是$p \mid q$的幂。所以$\psi(x; q, a) \le \sum_{p \mid q} \log x = O_q(\log x)$。
3. 二分之一：模10的四个类中的两个。
:::

::: answer chk:anpr-races
1. 只有第1类，因为$5^2$、$7^2$、$11^2$和$1$都是$\equiv 1 \pmod{12}$。我们预期它是最后一个。到$10^6$为止，它有$19\,564$个质数，而其他类有$19\,611$、$19\,667$和$19\,654$个。
2. 不对。这样的质数只会让类3的计数增加。如果类1在它之后领先，那么之前它就已经领先了。
3. 质数是 $5, 13, 17, 29$ 和 $3, 7, 11, 19, 23$。幂次 $9$ 和 $25$ 是 $\equiv 1$，权重为 $\frac12$，以及 $27 \equiv 3$，权重为 $\frac13$。因此 $\Pi(30; 4, 1) = 5$ 和 $\Pi(30; 4, 3) = 5\frac13$。
:::

::: answer chk:anpr-uses
1. $-1$和$2$的符号得到$p \equiv 5 \pmod 8$。然后$\big( \frac 3p \big) = \big( \frac p3 \big) = -1$得到$p \equiv 2 \pmod 3$。所以$p \equiv 5 \pmod{24}$，其中最小的一个是$p = 5$。
2. 二分之一。由互反律$\big( \frac{-3}{p} \big) = \big( \frac p3 \big)$，所以这些就是素数$p \equiv 1 \pmod 3$。
3. @thm:anpr-dirichlet给出每种都是无穷多个质数；如果每个质数$p$都带权重$\frac{\log p}{p}$，则各类份额相等。而不超过$x$的质数个数需要更强的定理。
:::

::: answer chk:anpr-computing
1. 筛法统计了每一类中的每一个素数，且$2 \equiv 2 \pmod 4$。这场竞赛仅考虑1类和3类。
2. $-0.20883445 + 0.39609648 + 0.13865040 - 0.26441522 = 0.06149721$，而$B - \frac15 = 0.06149721$。
3. $\log L(1, \chi_{-4}) = \log \frac\pi4 = -0.2416$，则$-\frac12 \log L(2, \chi_0) = -\frac12 \log \frac{\pi^2}{8} = -0.1050$，且$-\frac13 \log L(3, \chi_{-4}) = -\frac13 \log \frac{\pi^3}{32} = 0.0105$。和为$-0.3361$，接近$-0.3350$。对于奇数$k$，出现函数$\chi_{-4}$，对于偶数$k$，出现函数$\chi_0$。
:::

## 练习题

::: solution exr:anpr-six-k-five
设$p_1, \dots, p_k$是形式为$\equiv 5 \pmod 6$的质数，并令$N = 6 p_1 \cdots p_k - 1$。则$N \equiv 5 \pmod 6$，且$N \ge 5$。数$N$与6互素，因此它的质因数模6为$\equiv 1$或$5$。这些质因数不可能都为$\equiv 1$，否则会有$N \equiv 1$。所以$N$有一个质因数$p \equiv 5 \pmod 6$。它不会是$p_i$，因为$p_i \mid N + 1$。因此，任何有限列表都不完整。对于列表$5, 11$，我们得到$N = 329 = 7 \cdot 47$，新出现的质数是47。
:::

::: solution exr:anpr-three-square
对于$p = 2$和$p = 3$，它是平方数。对于$p > 3$，$\big( \frac 3p \big) = 1$成立当且仅当$p \equiv \pm 1 \pmod{12}$（@prop:rcp-three-five）。这是模12的四个单位中的两个。由@thm:anpr-prime-number可知，该占比趋于$\frac12$。在$10^6$以内，两个类含有$19\,564 + 19\,654 = 39\,218$个素数，另外两个类含有$39\,278$个。
:::

::: solution exr:anpr-last-digits
1. 我们需要形状为$p \equiv m \pmod{10^k}$的素数。由于$m$以1、3、7或9结尾，它与10互素，因此$\gcd(m, 10^k) = 1$。@thm:anpr-dirichlet给出了无穷多个这样的素数。对于$m = 1111$，候选数是$1111 = 11 \cdot 101$、$11\,111 = 41 \cdot 271$、$21\,111$、$31\,111$等等。其中第一个素数是$101\,111$。
2. 该占比是$\frac{1}{\varphi(10^k)} = \frac{1}{4 \cdot 10^{k - 1}}$，由@thm:anpr-prime-number可知。
:::

::: solution exr:anpr-detector-eight
这些特征是$\chi_0$、$\chi_{-4}$、$\chi_8$和$\chi_{-8}$，其值为

| $n$ | 1 | 3 | 5 | 7 |
| --- | --- | --- | --- | --- |
| $\chi_0$ | $1$ | $1$ | $1$ | $1$ |
| $\chi_{-4}$ | $1$ | $-1$ | $1$ | $-1$ |
| $\chi_8$ | $1$ | $-1$ | $-1$ | $1$ |
| $\chi_{-8}$ | $1$ | $1$ | $-1$ | $-1$ |

相加得到$4, 0, 0, 0$。因此$\frac14 (\chi_0 + \chi_{-4} + \chi_8 + \chi_{-8})$是第一个函数。对于类3，系数是3处的值，该函数为$\frac14 (\chi_0 - \chi_{-4} - \chi_8 + \chi_{-8})$。由@lem:anpr-log-l，
$$ \sum_{p \equiv 1 \, (8)} \frac{1}{p^s} = \frac14 \big( \log L(s, \chi_0) + \log L(s, \chi_{-4}) + \log L(s, \chi_8) + \log L(s, \chi_{-8}) \big) + R , \qquad |R| \le \frac12 . $$
:::

::: solution exr:anpr-cyclotomic
1. 多项式$X^q - 1$是$\Phi_d$与$d \mid q$的乘积。因此$m^q \equiv 1 \pmod p$，且$m$的阶$d$整除$q$。假设$d < q$。则$m$是$X^d - 1$和$\Phi_q$在模$p$下的根，且$X^q - 1$能被$(X^d - 1) \Phi_q(X)$整除。所以$m$是$X^q - 1$在模$p$下的二重根，其导数$q m^{q - 1}$为$\equiv 0$。这不可能，因为$p \nmid q$和$p \nmid m$。所以$d = q$。阶整除$p - 1$，且$p \equiv 1 \pmod q$。
2. 设$p_1, \dots, p_k$为素数$\equiv 1 \pmod q$。取$m = t q p_1 \cdots p_k$与$t \ge 1$足够大，使得$\Phi_q(m) > 1$成立。$\Phi_q$的常数项为$\pm 1$，因为它整除$X^q - 1$的常数项$-1$。所以$\Phi_q(m) \equiv \pm 1 \pmod m$。素因子$p$整除$\Phi_q(m)$，却不整除$m$。因此$p \nmid q$，且$p$不是其中的$p_i$。由第1部分可知$p \equiv 1 \pmod q$。所以任何有限列表都不完整。
:::

::: solution exr:anpr-s-version
1. 我们有$1 < s \le 2$。由@eq:anpr-class-series可知，$\frac{\Lambda(n)}{n^s}$在$n \equiv a$上的和为$-\frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \frac{L'(s, \chi)}{L(s, \chi)}$。对于$\chi \ne \chi_0$，由@thm:anpr-nonvanishing可知，商在$[1, 2]$上连续，因此它是$O_q(1)$。对于$\chi_0$，简单极点给出$-\frac{L'(s, \chi_0)}{L(s, \chi_0)} = \frac{1}{s - 1} + O_q(1) = \log x + O_q(1)$。满足$k \ge 2$的素数幂至多贡献$\sum_p \frac{\log p}{p(p - 1)}$。这证明了该结论。
2. 对于$p \le x$我们有$p^{-s} = p^{-1} p^{-1/\log x} \ge \frac{1}{ep}$。所有项均为正数，所以
$$ \sum_{\substack{p \le x \\ p \equiv a \, (q)}} \frac{\log p}{p} \le e \sum_{p \equiv a \, (q)} \frac{\log p}{p^s} = \frac{e \log x}{\varphi(q)} + O_q(1) . $$
它差了一个因子$e$。对所有$p$求和，看不出素数在哪里停止，所以在$x$处的平滑截断会损失一个常数因子。
:::

::: solution exr:anpr-grouping
模3时，该级数为$\sum_{k \ge 0} \big( \frac{1}{3k + 1} - \frac{1}{3k + 2} \big)$。各组均为正数，且第一组是$\frac12$。所以$L(1, \chi_{-3}) > \frac12$。

模 4 得 $\sum_{k \ge 0} \big( \frac{1}{4k + 1} - \frac{1}{4k + 3} \big)$，第一组是 $\frac23$。所以 $L(1, \chi_{-4}) > \frac23$。

对于$\chi_5$，各组为$\frac{1}{u} - \frac{1}{u + 1} - \frac{1}{u + 2} + \frac{1}{u + 3}$，其中$u = 5k + 1$。函数$\frac1u - \frac{1}{u + 1} = \frac{1}{u(u + 1)}$递减，因此$\frac1u - \frac1{u + 1} > \frac{1}{u + 2} - \frac{1}{u + 3}$。各组均为正数，且第一组是$1 - \frac12 - \frac13 + \frac14 = \frac{5}{12}$。所以$L(1, \chi_5) > \frac{5}{12} = 0.41\ldots$真值是$0.430409$。
:::

::: solution exr:anpr-landau-quotient
对于$\sigma > 1$，$F$的欧拉乘积在素数$p$处的因子是
$$ \frac{1 - p^{-2s}}{(1 - p^{-s})(1 - \chi(p) p^{-s})} = \frac{1 + p^{-s}}{1 - \chi(p) p^{-s}} . $$
对于$\chi(p) = 1$，这是$1 + 2 p^{-s} + 2 p^{-2s} + \cdots$。对于$\chi(p) = -1$，它是1；对于$\chi(p) = 0$，它是$1 + p^{-s}$。所以$F(s) = \sum c_n n^{-s}$，其中$c_n \ge 0$且$c_1 = 1$。

假设$L(1, \chi) = 0$。则$\zeta(s) L(s, \chi)$在$\sigma > 0$上是全纯的。对于$\sigma > \frac12$，我们有$\zeta(2s) \ne 0$，且$\zeta(2s)$的极点在$s = \frac12$。因此$F$在$\sigma > \frac12$上是全纯的。由Landau引理（@thm:ands-landau）可知，该级数对所有实数$s > \frac12$都收敛，且在这些点有$F(s) \ge c_1 = 1$。但当$s \to \frac12$从右侧趋近时，$\zeta(2s) \to \infty$，且$\zeta(s) L(s, \chi)$有有限极限。所以$F(s) \to 0$。这是矛盾。
:::

::: solution exr:anpr-neighbours
设$P_1$为前$k + 1$个奇素数的乘积，设$P_2$为接下来$k + 1$个素数的乘积。由中国剩余定理，存在整数$a$，满足$a \equiv 1 \pmod{P_1}$和$a \equiv -1 \pmod{P_2}$。它与$P_1 P_2$互素。由@thm:anpr-dirichlet可知，有无穷多个素数$p \equiv a \pmod{P_1 P_2}$。对每一个这样的素数，都有$P_1 \mid p - 1$和$P_2 \mid p + 1$。

对于$k = 2$，直接搜索可找到最小的素数：$p = 131$，其中$130 = 2 \cdot 5 \cdot 13$且$132 = 2^2 \cdot 3 \cdot 11$。
:::

::: solution exr:anpr-chi-sum
1. 设$S(t) = \sum_{p \le t} \frac{\chi(p) \log p}{p}$。由@eq:anpr-chi-lambda，且由于$p^k$（$k \ge 2$）的和有界，故$|S(t)| \le C$，其中常数$C$依赖于$q$。对于$2 \le x < y$，由分部求和可得
$$ \sum_{x < p \le y} \frac{\chi(p)}{p} = \frac{S(y)}{\log y} - \frac{S(x)}{\log x} + \int_x^y \frac{S(t)}{t \log^2 t} \, dt , $$
绝对值至多为$\frac{3C}{\log x}$。因此由柯西准则，该级数收敛，且$y \to \infty$给出了余项的界。
2. 乘积的对数是$\sum_{p \le x} \sum_k \frac{\chi(p)^k}{k p^k}$。由第1部分可知，它收敛，因为$k \ge 2$的项绝对收敛。设$\lambda$为极限。考虑狄利克雷级数，其系数在$n = p^k$处为$c_n = \frac{\chi(p)^k}{k}$，在其他$n$处为0。在$s = 1$处，它收敛到$\lambda$，因为绝对收敛部分的项重新排列不会改变结果。由@thm:ands-convergence可知，其和在$[1, 2]$上连续。对于$s > 1$，其和为$\log L(s, \chi)$。所以$e^\lambda = \lim_{s \to 1} L(s, \chi) = L(1, \chi)$。
:::

::: solution exr:anpr-gaps
1. 有无穷多个$p_n$。如果所有间隙都至多为$G$，那么在$x$以内，该类含有至少$\frac{x - p_1}{G}$个素数。但$\pi(x) = O\big( \frac{x}{\log x} \big)$，当$x$很大时这是矛盾。
2. 假设$p_{n + 1} - p_n \le c \log p_n$对所有$n \ge n_0$成立。那么在$x$以内，该类含有至少$\frac{x - p_{n_0}}{c \log x} - 1$个素数。所以$\pi(x; q, a) \cdot \frac{\log x}{x}$的下极限至少为$\frac1c > \frac{1}{\varphi(q)}$。这与@thm:anpr-prime-number矛盾。
:::

::: solution exr:anpr-local-root
1. 对于$p = 2$，取$X = 0$。对于奇$p$，$-1$、$2$和$-2$的符号乘积为$\big( \frac 4p \big) = 1$。因此它们不全为$-1$，三者之一有根。$f$的实根是$\pm \sqrt 2$，它们不是有理数。模8时，平方数是0、1或4。对于$X^2 \equiv 0, 1, 4$，$f$的值为$\equiv 4, 2, 4 \pmod 8$。所以$f$在模8下无根。
2. 由中国剩余定理，只需找到每个素数幂$p^k$模下的一个根。对于$p = 2$，我们有$17 \equiv 1 \pmod 8$，所以17是模$2^k$的平方数（@prop:qres-mod-2k）。对于$p = 13$，我们有$17 \equiv 2^2$；对于$p = 17$，我们有$13 \equiv 8^2$。对于其他$p$，13、17和$221 = 13 \cdot 17$的符号乘积为1，所以这三个数中有一个是模$p$的平方数。对于奇$p$，若$X^2 - n$在模$p$下有根且$p \nmid n$，则该根可提升到模$p^k$（@thm:zn-hensel）。这三个数都不是平方数，所以$g$没有有理根。
3. 对$X^2 - n$，这就是@cor:anpr-squares。设$n$和$m$是两个不是平方数的整数。把这个推论证明中的写法同时用于这两个数，并取同一组素数$\ell_1, \dots, \ell_r$。那么$\big( \frac np \big)$是以集合$I$中的$i$对应的$\varepsilon_i$之积，而$\big( \frac mp \big)$是以集合$J$中的$i$对应的因子之积。两个集合都非空。我们希望选出符号，使两个乘积都等于$-1$。如果存在某个$i \in I \cap J$，就把$\varepsilon_i = -1$取为该符号，其余符号全取为 1。如果不存在，就对某个$i \in I$和某个$j \in J$取$\varepsilon_i = \varepsilon_j = -1$。由@prop:anpr-prescribed-symbols，满足这些符号的素数有无穷多个，而模这样的$p$，乘积$(X^2 - n)(X^2 - m)$没有根。
:::

::: solution exr:anpr-error-constant
设$Y = \sqrt q \log q$。由@thm:anch-polya-vinogradov可知，和$\sum_{n \le N} \chi(n)$的绝对值至多为$2Y$。当$y \ge 1$时，分部求和给出$\big| \sum_{m > y} \frac{\chi(m)}{m} \big| \le \frac{4Y}{y}$。当$1 \le y \le Y$时，对$y < m \le Y$的求和至多为$1 + \log Y$，因此其余部分为$O(\log q)$。

1. 在$\frac{\chi(n) \log n}{n}$的和中，$n \le Y$的项相加为$O(\log^2 q)$。函数$\frac{\log t}{t}$在$t \ge e$上递减，因此由分部求和，其余项给出$O\big( Y \cdot \frac{\log Y}{Y} \big) = O(\log q)$。现在按@thm:anpr-dirichlet的证明中第2步写出这个和。它等于$L(1, \chi)\, T_\chi(x)$减去$\frac{\chi(d) \Lambda(d)}{d} \sum_{m > x/d} \frac{\chi(m)}{m}$的和。对于$d \le \frac xY$，这些项的和至多为$\frac{4Y}{x} \psi\big( \frac xY \big) \le 16$。对于$\frac xY < d \le x$，它们的和至多为$O(\log q) \sum_{x/Y < d \le x} \frac{\Lambda(d)}{d} = O(\log q)(\log Y + O(1)) = O(\log^2 q)$。
2. 除以$L(1, \chi) \ge \frac{c}{\sqrt q \log q}$。
3. 对于复数$\chi$，我们有$\chi^2 \ne \chi_0$。设$1 < \sigma \le 2$。由@eq:anpr-three-four-one取$t = 0$，再由$L(\sigma, \chi_0) \le \frac{2}{\sigma - 1}$和$L(\sigma, \chi^2) = O(\log q)$可得$|L(\sigma, \chi)| \ge c_1 (\sigma - 1)^{3/4} (\log q)^{-1/4}$。由$L'$的界也可得$|L(\sigma, \chi) - L(1, \chi)| \le C (\sigma - 1) \log^2 q$。令$\sigma - 1 = \delta (\log q)^{-9}$。则
$$ |L(1, \chi)| \ge \big( c_1 \delta^{3/4} - C \delta \big) (\log q)^{-7} , $$
而对于一个很小的固定$\delta > 0$，括号内为正。
4. 在证明的第5步中，误差是关于特征的平均值。特征$\chi_0$给出$O(\log q)$，因为$\sum_{p \mid q} \frac{\log p}{p - 1} \le \sum_{p \mid q} \log p \le \log q$。每个复特征$\chi$给出$O(\log^2 q \cdot \log^7 q)$。实特征的个数等于满足$a^2 \equiv 1$的类$a$的个数。这个数量最多为$2^{\omega(q) + 1} \le 2 \tau(q) \le 4 \sqrt q$。因此，它们至多贡献$\frac{1}{\varphi(q)} \cdot 4 \sqrt q \cdot O(\sqrt q \log^3 q) = \frac{q}{\varphi(q)} \cdot O(\log^3 q)$。如果$q$有$w$个素因子，则$\frac{q}{\varphi(q)} = \prod_{p \mid q} \frac{p}{p - 1} \le \prod_{i = 1}^{w} \frac{i + 1}{i} = w + 1 = O(\log q)$。合起来，误差为$O(\log^9 q)$。因子$\sqrt q$只属于少数几个实特征，而平均值中含有因子$\frac{1}{\varphi(q)}$。
:::

::: solution exr:anpr-first-digits
1. 首位数字为1的质数位于区间$[10^j, 2 \cdot 10^j)$中。由质数定理，这样的区间包含$\pi(2 \cdot 10^j) - \pi(10^j) \sim \frac{10^j}{j \log 10}$个质数。对$j \le k$求和主要由最后几项决定，且$D(2 \cdot 10^k) \sim \frac{10^k}{k \log 10} \big( 1 + \frac{1}{10} + \frac{1}{100} + \cdots \big) = \frac{10}{9} \cdot \frac{10^k}{k \log 10}$。由于$\pi(2 \cdot 10^k) \sim \frac{2 \cdot 10^k}{k \log 10}$，该比值趋于$\frac59$。到$10^{k + 1}$为止，$D$没有出现新的质数，但$\pi(10^{k + 1}) \sim \frac{10 \cdot 10^k}{k \log 10}$。因此，该比值趋于$\frac19$。
2. 设$u = d \cdot 10^k$，$v = (d + 1) 10^k$。由分部求和及$\pi(t) \sim \frac{t}{\log t}$
$$ \sum_{u \le p < v} \frac1p = \frac{\pi(v)}{v} - \frac{\pi(u)}{u} + \int_u^v \frac{\pi(t)}{t^2} \, dt + O\Big( \frac 1u \Big) = o\Big( \frac1k \Big) + (1 + o(1)) \int_u^v \frac{dt}{t \log t} , $$
因为$\frac{\pi(v)}{v}$和$\frac{\pi(u)}{u}$都是$\frac{1 + o(1)}{k \log 10}$。在积分中$\log t = k \log 10 + O(1)$。所以和为$\frac{\log(1 + 1/d)}{k \log 10} + o\big( \frac1k \big)$。对满足$10^K \le x < 10^{K + 1}$的$k \le K$求和。得到$\log_{10}\big( 1 + \frac1d \big) \log K + o(\log K)$，且$\log\log x = \log K + O(1)$。一个不完整的区间使总和变化$O(\frac1K)$。
:::

::: solution exr:anpr-mobius-classes
*第一种情况：$\gcd(a, q) = 1$。* 令$a_n = 1 + \mu(n)$当$n \equiv a \pmod q$时，令$a_n = 0$对其他$n$。则$0 \le a_n \le 2$和$A(x) \le 2x$。对$\sigma > 1$，级数$\sum \chi(n) \mu(n) n^{-s}$为$\frac{1}{L(s, \chi)}$。由@eq:anch-class-sum
$$ F(s) = \sum_n \frac{a_n}{n^s} = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \Big( L(s, \chi) + \frac{1}{L(s, \chi)} \Big) . $$
由@thm:anpr-line，所有函数$\frac{1}{L(s, \chi)}$在满足$\sigma \ge 1$的每个点附近全纯。在$s = 1$处，函数$\frac{1}{L(s, \chi_0)}$的值为0。函数$L(s, \chi)$在$\chi \ne \chi_0$时也全纯，且$L(s, \chi_0)$在1处有单极点，留数为$\frac{\varphi(q)}{q}$。因此，$F(s) - \frac{1/q}{s - 1}$在包含所有满足$\sigma \ge 1$的$s$的一个开集上全纯。由@thm:anpt-tauberian，$A(x) \sim \frac xq$。类中$n \le x$的个数为$\frac xq + O(1)$。两者之差为$M(x; q, a) = o(x)$。

*第二种情况：$d = \gcd(a, q) > 1$。* 写$n = dm$。则$n \equiv a \pmod q$给出$m \equiv \frac ad \pmod{\frac qd}$。若$\gcd(m, d) > 1$，则$n$不是无平方因子的，且$\mu(n) = 0$。若$\gcd(m, d) = 1$，则$\mu(n) = \mu(d) \mu(m)$。由于$\frac ad$与$\frac qd$互素，这些$m$与$\frac qd$和$d$都互素，因而与$q$互素。两个条件都只依赖于模$q$的$m$。因此，$M(x; q, a)$等于$\mu(d)$乘以至多$q$个函数$M(\frac xd; q, b)$的和，其中$\gcd(b, q) = 1$。每个函数都由第一种情况得出$o(x)$。
:::

::: solution exr:anpr-dirichlet-memoir
阅读笔记。令$a$遍历模$p$的平方剩余，$b$遍历模$p$的非平方剩余，两者都在0与$p$之间。

1. 对$p = 4k + 3$，狄利克雷求得$L(1, \chi) = \frac{\pi}{p \sqrt p} \big( \sum b - \sum a \big)$。$\sum a + \sum b = \frac{p(p - 1)}{2}$的和是奇数，所以差也是奇数，且不为0。对$p = 4k + 1$，他求得$L(1, \chi) = \frac{1}{\sqrt p} \log \frac{\prod \sin(\pi b/p)}{\prod \sin(\pi a/p)}$。现在高斯的一个定理起了作用。令$\zeta = e^{2\pi i/p}$，存在整系数多项式$Y$、$Z$，满足$2 \prod (X - \zeta^a) = Y - Z \sqrt p$、$2 \prod (X - \zeta^b) = Y + Z \sqrt p$。在$X = 1$处，两者之积为$g^2 - p h^2 = 4p$，其中$g = Y(1)$，$h = Z(1)$。所以$g = pj$，$h^2 - p j^2 = -4$。如果两个正弦乘积相等，那么$h = 0$，$p j^2 = 4$。对素数$p = 4k + 1$来说，这是不可能的。
2. 对实$s = 1 + \rho$，他把所有L函数的对数相加。这个和不为负，主函数给出$\log \frac1\rho$以及一个有界项。如果一个复函数在1处有零点，它的共轭函数也有，两者合起来至多给出$-2 \log \frac1\rho$以及一个有界项。这就是@prop:anpr-complex的论证。
3. 他把函数分为三类：主函数、实函数和复函数。对实函数，他说他的第一个证明是间接而复杂的，所以略去。他提到这与给定行列式的二次型个数有关。在这一联系中，$L(1, \chi)$是某个类数的正倍数，而类数至少为1。他1839年和1840年的论文中含有这个公式，T2给出了它的现代形式。
:::

::: solution exr:anpr-races
`examples/T3/progressions/race.go`中的函数`RunRace`就是这样一个程序。打印比赛结果的测试有一个指定结束位置的选项。在文件夹`examples`中运行：

```sh
go test -count=1 -timeout 3h -v -run TestRaces ./T3/progressions -args -upto 100000000
```

1. 不超过$10^8$的质数有$5\,761\,455$个。对每个$q$，其中有一个质数整除$q$，且不属于该比赛的任何一类。

| $q$ | 类领先的质数 | 平局 | 变化 |
| --- | --- | --- | --- |
| 3 | 第2类：$5\,761\,454$ | 0 | 1 |
| 4 | 第1类：$1\,940$，第3类：$5\,759\,230$ | 284 | 125 |
| 5 | 第1类：$111\,919$，第2类：$2\,822\,658$，第3类：$2\,799\,305$，第4类：$292$ | $27\,280$ | $5\,791$ |
| 8 | 第3类：$1\,702\,523$，第5类：$2\,117\,331$，第7类：$1\,907\,447$ | $34\,153$ | $7\,453$ |

2. 在$10^6$与$10^8$之间，第1类领先38次。所有这些区间都在$12\,306\,137$与$12\,382\,367$之间。最长的一段从$12\,361\,513$开始，到$12\,377\,311$结束，此时第3类再次领先。
3. 不，到$10^8$为止没有。模5的第1类和第4类也是平方类，但它们在某些质数处领先。所以平方类也能领先，这个结果对所有$x$什么也证明不了。
:::

::: solution exr:anpr-lean
条件$\gcd(a, q) = 1$说明$a$是模$q$的单位，而无穷自然数集在任意$n$之上都有元素。第二部分取$q = 4$和$a = 1$。Mathlib 中关于两平方和的定理为`Nat.Prime.sq_add_sq`。

```lean
import Mathlib

theorem prime_in_class {q : ℕ} [NeZero q] {a : ℕ} (ha : a.Coprime q) (n : ℕ) :
    ∃ p > n, p.Prime ∧ p ≡ a [MOD q] := by
  have hu : IsUnit (a : ZMod q) := (ZMod.isUnit_iff_coprime a q).mpr ha
  obtain ⟨p, ⟨hp, hpa⟩, hn⟩ := (Nat.infinite_setOfPred_prime_and_eq_mod hu).exists_gt n
  exact ⟨p, hn, hp, (ZMod.natCast_eq_natCast_iff p a q).mp hpa⟩

theorem prime_sum_of_squares (n : ℕ) : ∃ p > n, p.Prime ∧ ∃ x y : ℕ, x ^ 2 + y ^ 2 = p := by
  obtain ⟨p, hn, hp, h1⟩ := prime_in_class (q := 4) (a := 1) (by decide) n
  have : Fact p.Prime := ⟨hp⟩
  have h3 : p % 4 ≠ 3 := by
    have : p % 4 = 1 % 4 := h1
    omega
  exact ⟨p, hn, hp, Nat.Prime.sq_add_sq h3⟩
```
:::
