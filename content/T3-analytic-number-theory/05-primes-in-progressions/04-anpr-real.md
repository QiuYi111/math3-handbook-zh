---
title: 实特征
---

实特征只取 $1$、$-1$ 和 0 这三个值。新思路是考察 $\zeta(s) L(s, \chi)$ 而不是 $L(s, \chi)$。它的系数是这些数
$$ r(n) = \sum_{d \mid n} \chi(d) . $$ {#eq:anpr-r}
对于$\chi_{-4}$，前几项是$1, 1, 0, 1, 2, 0, 0, 1, 1$。没有负值，而平方数1、4、9满足$r(n) = 1$。由@prop:sqs-r2可知，满足$a^2 + b^2 = n$的整数对$(a, b)$共有$4 r(n)$个，因此这两个事实都很清楚。它们对每个实特征（@fig:anpr-positivity）都成立。

::: figure fig:anpr-positivity {fig=t3-anpr-positivity width=0.95}
$r(n)$关于$\chi_{-4}$的取值，对$n \le 60$。带点的实心条形是平方数，并且此处$r(n) \ge 1$。
:::

::: lemma lem:anpr-positive (系数并非为负数)
设$\chi$是模$q$的实特征（不要求本原）。那么对所有$n \ge 1$有$r(n) \ge 0$，并且对所有$m \ge 1$有$r(m^2) \ge 1$。
:::

::: proof
乘法性：$\chi$是乘性函数，$r$也是乘性函数（@thm:arf-multiplicative-sum）。对素数幂$r(p^k) = 1 + \chi(p) + \cdots + \chi(p)^k$，此式成立。当$\chi(p) = 1$时它等于$k + 1$；当$\chi(p) = 0$时它等于1，这对应于素数$p \mid q$的情形。若$\chi(p) = -1$，那么当$k$为偶数时它等于1，当$k$为奇数时它等于0。因此总有$r(p^k) \ge 0$，且对偶数$k$总有$r(p^k) \ge 1$。平方数的指数都是偶数。
:::

## 下界

如果$L(1, \chi)$为0或接近0，那么数$r(n)$的平均值会很小，因为$r(n)$的平均值是$L(1, \chi)$。但平方项始终提供正贡献，其他项无法抵消它。为了比较两者，我们使用权重$e^{-n/x}$，它在$n = x$附近平滑地截断求和。

| $\chi_{-163}$ | $x = 10$ | $x = 100$ | $x = 1000$ |
| --- | --- | --- | --- |
| $\sum r(n) e^{-n/x}$ | $2.398$ | $24.107$ | $245.568$ |
| $x L(1, \chi)$ | $2.461$ | $24.607$ | $246.069$ |

两行相差至多约$\frac12$。平方项使和至少达到$\sqrt x$的量级，如@fig:anpr-lower-bound所示。

::: theorem thm:anpr-lower-bound (在点 1 处的一个下界)
设$\chi \ne \chi_0$是模$q$的实特征（不要求本原）。那么
$$ L(1, \chi) \ge \frac{c}{\sqrt q \, \log q} \qquad \text{with } c = \frac{1}{16 e^2} > \frac{1}{119} . $$ {#eq:anpr-lower-bound}
:::

::: proof
设$x > 0$，且$S(x) = \sum_{n \ge 1} r(n) e^{-n/x}$。由于$|r(n)| \le n$，级数收敛。

*第1步：下界。* 由@lem:anpr-positive可知，可以丢掉所有不是平方数的$n$，以及所有大于$x$的平方数。对于$x \ge 1$
$$ S(x) \ge \sum_{m \le \sqrt x} e^{-m^2/x} \ge \frac{\lfloor \sqrt x \rfloor}{e} \ge \frac{\sqrt x}{2e} . $$ {#eq:anpr-squares-below}

*第2步：一个公式。* 令$n = dm$。二重级数$\sum_d \sum_m \chi(d) e^{-dm/x}$绝对收敛，因此可以先对$m$求和。这是几何级数，并且
$$ S(x) = \sum_{d = 1}^\infty \frac{\chi(d)}{e^{d/x} - 1} = \sum_{d = 1}^\infty \chi(d) \Big( \frac xd + h\Big( \frac dx \Big) \Big) , \qquad h(u) = \frac{1}{e^u - 1} - \frac1u . $$
级数 $\sum \frac{\chi(d)}{d}$ 收敛于 $L(1, \chi)$。所以
$$ S(x) = x L(1, \chi) + E(x) , \qquad E(x) = \sum_{d = 1}^\infty \chi(d) \, h\Big( \frac dx \Big) . $$ {#eq:anpr-smooth}

*第3步：函数$h$递增。* 有$h'(u) = \frac{1}{u^2} - \frac{e^u}{(e^u - 1)^2} = \frac{1}{u^2} - \frac{1}{4 \sinh^2(u/2)} > 0$，因为$\sinh v > v$对所有$v > 0$成立。由$e^u = 1 + u + \frac{u^2}{2} + \cdots$得：$h(u) \to -\frac12$对$u \to 0$成立，且$h(u) \to 0$对$u \to \infty$成立。因此$-\frac12 < h(u) < 0$。

*第4步：误差。* 令$A(d) = \sum_{j \le d} \chi(j)$，并令$M = 2 \sqrt q \log q$。由@thm:anch-polya-vinogradov得$|A(d)| \le M$。令$h_d = h(d/x)$。由部分求和可得
$$ \sum_{d \le D} \chi(d) h_d = A(D) h_D - \sum_{d < D} A(d) (h_{d + 1} - h_d) . $$
所有差$h_{d + 1} - h_d$都是正的，而且$h_D < 0$。因此其绝对值至多为$M |h_D| + M (h_D - h_1) = -M h_1 \le \frac M2$。当$D \to \infty$时，这给出对所有$x > 0$有$|E(x)| \le \sqrt q \log q$。

*第5步：选择$x$。* 第1、2、4步给出对所有$x \ge 1$有$x L(1, \chi) \ge \frac{\sqrt x}{2e} - \sqrt q \log q$。取$\sqrt x = 4e \sqrt q \log q$。实特征$\chi \ne \chi_0$只对$q \ge 3$存在，因此$x > 1$。此时右边是$2 \sqrt q \log q - \sqrt q \log q = \sqrt q \log q$。除以$x = 16 e^2 q \log^2 q$，得到@eq:anpr-lower-bound。
:::

常数$c$是一个已知的数，人们称它为有效常数。对$\chi_{-163}$，界为$0.000130$，而真实值是$0.246069$。在所有满足$|D| \le 3000$的基本判别式中，$L(1, \chi_D)$的最小值是$0.246069\ldots$，在$D = -163$处取得。界$L(1, \chi) \ge c_\varepsilon q^{-\varepsilon}$对每个$\varepsilon > 0$都成立。第8章证明了它，但当$\varepsilon < \frac12$时，没人能算出该证明中的常数$c_\varepsilon$。

::: figure fig:anpr-lower-bound {fig=t3-anpr-lower-bound width=0.9}
$\chi_{-163}$的和$S(x)$（点）与直线$x L(1, \chi)$（实线）。虚线是$e^{-m^2/x}$在平方数上的和；它小于$S(x)$，量级为$\sqrt x$。若$L(1, \chi)$更小，直线会在很长一段$x$区间内落到虚线下方。
:::

::: theorem thm:anpr-nonvanishing (在点 1 处没有零点)
设$q \ge 1$，并设$\chi \ne \chi_0$是模$q$的特征。则$L(1, \chi) \ne 0$。
:::

::: proof
若$\chi$是复的，这就是@prop:anpr-complex。若$\chi$是实的，则由@thm:anpr-lower-bound得$L(1, \chi) > 0$。
:::

## 用兰道引理的第二个证明

如果只需要$L(1, \chi) \ne 0$而不需要界，有更短的方法。对$\sigma > 1$，令$F(s) = \zeta(s) L(s, \chi) = \sum r(n) n^{-s}$，其中$r(n) \ge 0$。假设$L(1, \chi) = 0$。这个零点消去$\zeta(s)$在$s = 1$处的极点，因此$F$在$\sigma > 0$上全纯。现在把兰道引理（@thm:ands-landau，@rem:ands-landau-use）用于系数为$r(n) \ge 0$的级数，它说明该级数对所有$s > 0$收敛。取$s = \frac12$。由@lem:anpr-positive得$\sum \frac{r(n)}{\sqrt n} \ge \sum \frac{r(m^2)}{m} \ge \sum \frac1m = \infty$。这产生矛盾，所以$L(1, \chi) \ne 0$。原因又是平方数，但引理不给出具体数值。

::: check chk:anpr-real
1. 由$\chi_{-4}$的质因数计算$r(45)$和$r(50)$，并用两个平方数之和检验。
2. 对@thm:anch-polya-vinogradov，常数是1而不是2。那么证明给出的是哪个$c$？
3. @thm:anpr-lower-bound的证明在哪里用到$\chi$是实特征？
:::
