---
title: 例外零点能接近到多远
---

## 一个可计算的界

零点$\beta$靠近$1$时，$L(1, \chi)$会很小，因为函数在$\beta$和$1$之间没有增长的空间。由 5.4 节，$L(1, \chi)$不会太小。所以$\beta$不会太接近$1$。

::: proposition prop:anzr-effective (实零点的可计算界)
存在一个可计算的常数$c_1 > 0$，对于每一个模$q$的实特征$\chi \neq \chi_0$，每个$L(s, \chi)$的实零点$\beta$都满足
$$ \beta \le 1 - \frac{c_1}{\sqrt q \, \log^3 q} . $$ {#eq:anzr-effective}
对于$q \ge 8$可以取$c_1 = \frac{1}{355}$。
:::

::: proof
*导数。* 我们证明，对$q \ge 8$和每个模$q$的特征$\chi \neq \chi_0$，
$$ |L'(\sigma, \chi)| \le 3 \log^2 q \qquad \Big( \sigma \ge 1 - \frac{1}{\log q} \Big) . $$ {#eq:anzr-derivative-l}
我们有 $-L'(\sigma, \chi) = \sum_n \chi(n) \, n^{-\sigma} \log n$。对于 $n \le q$，$n^{-\sigma} \le \frac1n n^{1/\log q} \le \frac en$。如同证明 @eq:anzr-pole一样，$\frac{\log n}{n}$ 对 $n \le q$ 的和至多为 $\frac12 \log^2 q + \frac1e$。对于 $n > q$，函数 $n^{-\sigma} \log n$ 是递减的，因为 $\sigma \log q \ge \log q - 1 > 1$。$\chi(n)$ 在区间上的和在绝对值上至多为 $q$，由 @eq:anch-trivial-sum 得出。因此，通过部分求和，带有 $n > q$ 的项最多贡献 $q \cdot q^{-\sigma} \log q \le e \log q$。综上，其总和至多为 $e \big( \frac12 \log^2 q + \frac1e + \log q \big)$。除以 $\log^2 q$。商的最大值出现在 $q = 8$ 处，此时其值为 $2.90$。

*中值定理。* 设$q \ge 8$。若$\beta < 1 - \frac{1}{\log q}$，结论成立。否则，存在$\xi$介于$\beta$和$1$之间，使$L(1, \chi) = L(1, \chi) - L(\beta, \chi) = (1 - \beta) L'(\xi, \chi)$成立。由@thm:anpr-lower-bound得$L(1, \chi) \ge \frac{1}{16 e^2 \sqrt q \, \log q}$。两边除以$3 \log^2 q$。由于$48 e^2 < 355$，结论得证。满足$q < 8$的特征只有限多个，且每个都满足$L(1, \chi) \neq 0$。所以更小的$c_1$对所有$q$都适用。
:::

对于$q = 163$，其上界是$1 - \beta \ge 1.67 \cdot 10^{-6}$。当$q$较大时，该上界远低于区域的宽度$\frac{c}{\log 2q}$。第8.5节证明了一个更优的上界$1 - \beta \ge C(\varepsilon) q^{-\varepsilon}$，对每一个$\varepsilon > 0$都成立，但其常数并非有效：证明无法计算该常数。

## 存在例外零点的世界

如果$L(s, \chi_1)$模$q$有一个接近$1$的零$\beta_1$？第八章证明了形式为$a$且满足$\gcd(a, q) = 1$的素数的公式。其前两项是
$$ \frac{x}{\varphi(q)} \Big( 1 - \chi_1(a) \frac{x^{\beta_1 - 1}}{\beta_1} \Big) . $$ {#eq:anzr-two-terms}
只要$x^{\beta_1 - 1}$接近$1$，含$\chi_1(a) = 1$的类几乎分不到素数，而含$\chi_1(a) = -1$的类分到的素数则是其份额的两倍。对于$1 - \beta_1 = 10^{-6}$和$x = 10^{100}$，数$x^{\beta_1 - 1}$为$0.99977$。这些素数只有在$x = e^{1/(1 - \beta_1)}$之后才会变得均等，而$434\,295$有

小模数显示了这种性质的一种弱形式。表格按$\chi_{-163}(p)$的符号对$p \le x$进行计数。

| $x$ | $100$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
|---|---|---|---|---|---|
| $\chi_{-163}(p) = -1$ | $17$ | $96$ | $631$ | $4804$ | $39199$ |
| $\chi_{-163}(p) = 1$ | $8$ | $71$ | $597$ | $4787$ | $39298$ |

所有小于 $41$ 的素数都具有符号 $-1$，因此乘积 $\prod_p (1 - \chi(p) p^{-1})^{-1}$ 从较小的因子开始，且 $L(1, \chi_{-163}) = 0.2461$ 较小。但这种影响很快结束（另见 @exr:anzr-small-l-one）。

::: check chk:anzr-siegel-zero
1. 设 $q = 10^6$。比较 @prop:anzr-effective 与 $\frac{1}{\log q}$ 的界限。
2. $L'(\xi, \chi)$在最后的证明中为正的原因是什么？
:::
