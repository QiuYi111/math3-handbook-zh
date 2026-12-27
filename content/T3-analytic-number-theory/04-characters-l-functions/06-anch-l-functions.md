---
title: 特征的L函数
---

::: definition def:anch-l-function (特征的L函数)
设$\chi$为模$q$的特征。对于$\sigma > 1$，令
$$ L(s, \chi) = \sum_{n = 1}^{\infty} \frac{\chi(n)}{n^s} . $$ {#eq:anch-l-function}
:::

这是一个狄利克雷级数（@def:ands-dirichlet-series），对于$q = 1$它等于$\zeta(s)$。

::: remark rem:anch-l-name (这个名字的来历)
狄利克雷 L 函数在 T2 中是一个概念。本章重述其定义，并证明后续各章用到的一切结论。
:::

## 最初的性质

::: proposition prop:anch-l-basic (收敛与欧拉乘积)
设$\chi$为模$q$的特征。

1. 对$\sigma > 1$，级数绝对收敛，且$L(s, \chi) = \prod_p \big( 1 - \chi(p) p^{-s} \big)^{-1} \neq 0$。
2. 设$\chi \neq \chi_0$。则级数对$\sigma > 0$收敛，且$L(s, \chi)$在那里全纯。对每个实数$x \ge 1$
$$ \Big| \sum_{n > x} \frac{\chi(n)}{n^s} \Big| \le \frac{q \, |s|}{\sigma} \, x^{-\sigma} \quad \text{and} \quad |L(s, \chi)| \le \frac{q \, |s|}{\sigma} . $$ {#eq:anch-l-tail}
3. 设原始特征 $\chi^*$ 模 $f$ 诱导 $\chi$。则对 $\sigma > 1$
$$ L(s, \chi) = L(s, \chi^*) \prod_{p \mid q} \Big( 1 - \frac{\chi^*(p)}{p^s} \Big) . $$ {#eq:anch-l-induced}
对主特征，它等于$L(s, \chi_0) = \zeta(s) \prod_{p \mid q} (1 - p^{-s})$。
:::

::: proof
第 1 部分是@thm:ands-euler-product，因为$|\chi(n)| \le 1$，且$\chi$是完全积性的。

第二部分中，$A(t) = \sum_{x < n \le t} \chi(n)$。由@eq:anch-trivial-sum知，$|A(t)| \le q$。由部分求和（@thm:ands-partial-summation）可知，对$x < n \le y$的求和为$A(y) y^{-s} + s \int_x^y A(t) t^{-s - 1} \, dt$。由于$y \to \infty$，第一项趋于$0$，且绝对值的积分至多为$q \frac{x^{-\sigma}}{\sigma}$。由此得到第一个上界，而$A(t) = \sum_{n \le t} \chi(n)$与$x = 1$结合得到第二个上界。由@thm:ands-convergence知，该和在$\sigma > 0$区域内是全纯的。

第3部分比较欧拉乘积。若$p \nmid q$，则$\chi(p) = \chi^*(p)$。若$p \mid q$，有限乘积消去因子$L(s, \chi^*)$。
:::

::: example ex:anch-l-one (在 1 处的两个值)
由@thm:ands-convergence可知，$L(1, \chi)$是$L(s, \chi)$当$s$趋近于$1$时的极限。对于$\chi_{-4}$，使用莱布尼茨级数$1 - \frac13 + \frac15 - \frac17 + \cdots = \frac\pi4 = 0.785398\ldots$。对于$\chi_5$，使用@eq:anch-chi-expansion与$g(\chi_5) = \sqrt5$。对于$0 < \theta < 1$，级数$\sum_{n \ge 1} \frac{e(n\theta)}{n}$等于$-\log(1 - e(\theta))$，其实部为$-\log(2 \sin \pi\theta)$。所以
$$ L(1, \chi_5) = - \frac{1}{\sqrt5} \sum_{a = 1}^4 \chi_5(a) \log\Big( 2 \sin \frac{\pi a}{5} \Big) = \frac{2}{\sqrt5} \log \frac{\sin(2\pi/5)}{\sin(\pi/5)} = \frac{2}{\sqrt5} \log \frac{1 + \sqrt5}{2} = 0.430409\ldots $$
最后一步是$\frac{\sin 2x}{\sin x} = 2 \cos x$和$2 \cos \frac\pi5 = \frac{1 + \sqrt5}{2}$。
:::

## 通过 Hurwitz ζ 函数进行延拓

特征在每个模$q$的剩余类$a$上是常数。因此$L(s, \chi)$是求和$\sum (a + nq)^{-s} = q^{-s} \sum (\frac aq + n)^{-s}$的有限个线性组合。

::: definition def:anch-hurwitz (Hurwitz ζ 函数)
对$0 < a \le 1$和$\sigma > 1$，**Hurwitz ζ 函数**是$\zeta(s, a) = \sum_{n = 0}^\infty \frac{1}{(n + a)^s}$。
:::

所以 $\zeta(s, 1) = \zeta(s)$ 和 $\zeta(s, \frac12) = \sum_{n \ge 0} \frac{2^s}{(2n + 1)^s} = (2^s - 1) \zeta(s)$（@fig:anch-hurwitz）。对每一个字符 $\chi$ 模 $q$ 和 $\sigma > 1$
$$ L(s, \chi) = q^{-s} \sum_{a = 1}^q \chi(a) \, \zeta\Big( s, \frac aq \Big) . $$ {#eq:anch-l-hurwitz}

第2.3节的欧拉-麦克劳林公式也适用于$\zeta(s, a)$。设$T_k(s, x) = \frac{B_{2k}}{(2k)!} \, s (s + 1) \cdots (s + 2k - 2) \, x^{1 - s - 2k}$，将实数$x > 0$代入$N$处的项@eq:anzf-em-term。

::: proposition prop:anch-continuation (续篇)
设$K \ge 0$和$N \ge 0$为整数，设$0 < a \le 1$和$x = N + a$。

1. 函数$\zeta(s, a)$可解析延拓至$\mathbb{C} \setminus \{1\}$，在$1$处有单极点，留数为$1$。对于$\sigma > -2K - 1$和$s \neq 1$
$$ \zeta(s, a) = \sum_{n = 0}^{N - 1} \frac{1}{(n + a)^s} + \frac{x^{1 - s}}{s - 1} + \frac{x^{-s}}{2} + \sum_{k = 1}^K T_k(s, x) + R , \qquad |R| \le \frac{|s + 2K + 1|}{\sigma + 2K + 1} \, |T_{K + 1}(s, x)| . $$ {#eq:anch-hurwitz-em}
2. 若$\chi \neq \chi_0$，则$L(s, \chi)$可解析延拓为整函数。若$\chi = \chi_0$，则其可延拓至$\mathbb{C} \setminus \{1\}$，在$1$处有单极点，留数为$\frac{\varphi(q)}{q}$。公式@eq:anch-l-hurwitz和@eq:anch-l-induced对所有$s \neq 1$成立。
3. $\zeta(0, a) = \frac12 - a$，以及$L(0, \chi) = - \frac1q \sum_{a = 1}^q a \chi(a)$用于$\chi \neq \chi_0$。
:::

::: proof
用@thm:anzf-zeta-em的证明来替代$u^{-s}$中的$f(u) = (u + a)^{-s}$在$[N, \infty)$上的应用。第1步和第2步得到@eq:anch-hurwitz-em与
$$ R = \frac{s (s + 1) \cdots (s + 2K + 1)}{(2K + 2)!} \int_N^\infty \frac{B_{2K + 2} - \tilde B_{2K + 2}(u)}{(u + a)^{s + 2K + 2}} \, du , $$
这是在$\sigma > -2K - 1$处全纯的。步骤3和4给出了上界，因为$(u + a)^{-\sigma - 2K - 2}$在$u$中为正、递减且凸。唯一的极点是$\frac{x^{1 - s}}{s - 1}$的极点，其留数为$1$。

第二部分由@eq:anch-l-hurwitz推出。在$s = 1$处，右边的留数为$\frac1q \sum_a \chi(a)$，它对$\chi \neq \chi_0$是$0$，对$\chi_0$是$\frac{\varphi(q)}{q}$。这些公式处处成立，依据@thm:cif-identity。

第3部分将$s = 0$、$K = 0$和$N = 0$代入@eq:anch-hurwitz-em。然后得到$R = 0$，因为$T_1(0, x) = 0$。所以$\zeta(0, a) = -a + \frac12$。将此结果代入@eq:anch-l-hurwitz，并使用$\sum_a \chi(a) = 0$。
:::

::: figure fig:anch-hurwitz {fig=t3-anch-hurwitz width=0.85}
$\zeta(\sigma, a)$实数$\sigma$从$-3$到$4$，以及$a = 1$（实线）、$\frac34$（点划线）、$\frac12$（虚线）和$\frac14$（点线）。所有曲线的极点位于$1$。在$\sigma = 0$处，它们经过$\frac12 - a$（点）。
:::

::: example ex:anch-l-zero (在0处的值)
$L(0, \chi_{-4}) = -\frac14(1 - 3) = \frac12$和$L(0, \chi_{-3}) = -\frac13(1 - 2) = \frac13$。对于偶字符$\chi \neq \chi_0$，类$a$和$q - a$合起来为$\chi(a)(a + q - a) = q \chi(a)$。因此总和是$\frac q2 \sum_a \chi(a) = 0$，且$L(0, \chi) = 0$。
:::

在@eq:anch-hurwitz-em中结合$N = 0$，对于有界$\sigma$和$|t| \ge 1$，每一项都被$|t|$的幂所控制。对于$|t| \le 1$，利用$L$的连续性。因此，对于固定的$\chi \neq \chi_0$和$a < b$，存在依赖于$\chi$、$a$和$b$的常数$C$和$A$，使得
$$ |L(\sigma + it, \chi)| \le C (|t| + 2)^A \qquad (a \le \sigma \le b) . $$ {#eq:anch-l-polynomial}

## 在直线 1 附近

在第6章和第8章中，模会发生变化，因此我们需要一个界限来显示它对$q$的依赖关系。_put
$$ \mathcal{L} = \log\big( q (|t| + 2) \big) . $$ {#eq:anch-script-l}

::: proposition prop:anch-near-one (靠近直线 1 的界限)
设 $c > 0$。对每一个 $q$，每个模 $q$的字符 $\chi \neq \chi_0$以及每个 $s = \sigma + it$满足 $\sigma \ge 1 - \frac{c}{\mathcal{L}}$，
$$ L(s, \chi) = O_c(\mathcal{L}) , \qquad L'(s, \chi) = O_c(\mathcal{L}^2) . $$ {#eq:anch-near-one}
这些常数仅依赖于$c$。
:::

::: proof
首先令 $\sigma \ge \frac12$。在 $x = q(|t| + 2) = e^{\mathcal{L}}$处截断数列。对于 $n \le x$，我们有 $n^{-\sigma} \le \frac1n n^{c/\mathcal{L}} \le \frac{e^c}{n}$。因此含有 $n \le x$的项之和至多为 $e^c (1 + \mathcal{L})$。其余部分使用 @eq:anch-l-tail。由于 $\frac{|s|}{\sigma} \le 1 + 2|t| \le 2(|t| + 2)$，其余部分至多为 $2 q (|t| + 2) x^{-\sigma} = 2 x^{1 - \sigma} \le 2e^c$。故得 $|L(s, \chi)| \le e^c (\mathcal{L} + 3)$。

现在设 $\sigma < \frac12$。则 $\mathcal{L} < 2c$，所以 $q$ 和 $|t|$ 以 $c$ 为界。另外 $\sigma \ge 1 - c$，因为 $q \ge 3$ 和 $\mathcal{L} > 1$。因此 $s$ 位于一个紧集内，且存在有限个特征 $\chi$。故 $|L(s, \chi)|$ 以 $c$ 为界。

对于导数，使用柯西估计@eq:cif-estimates在中心为$s$、半径为$\frac{1}{\mathcal{L}} < 1$的圆上。设圆上的点为$s'$，令$\mathcal{L}'$为数@eq:anch-script-l。则有$|t'| \le |t| + 1$和$\mathcal{L}' \le \mathcal{L} + \log\frac32 \le 2\mathcal{L}$。因此$\sigma' \ge 1 - \frac{c + 1}{\mathcal{L}} \ge 1 - \frac{2c + 2}{\mathcal{L}'}$。由第一部分将$2c + 2$代入$c$，得$L(s', \chi) = O_c(\mathcal{L})$。
:::

::: check chk:anch-l-functions
1. 设$\chi$是来自$\chi_{-3}$的模$6$的特征。以两种方法求$L(0, \chi)$。
2. 为什么 $L(s, \chi)$ 在 $\chi \neq \chi_0$ 上是全纯的，尽管每个 $\zeta(s, \frac aq)$ 都有一个极点？
:::
