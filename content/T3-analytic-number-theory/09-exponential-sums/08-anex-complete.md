---
title: 完全和
---

对模$q$的所有剩余类求和，称为*完全和*。第 4 章的高斯和是完全和，我们知道它们的精确大小。下一个例子我们只有界。

::: definition def:anex-kloosterman (Kloosterman 和)
设$q \ge 1$、$a$和$b$为整数。**Kloosterman 和**是
$$ S(a, b; q) = \sum_{\substack{x \bmod q \\ \gcd(x, q) = 1}} e\Big( \frac{ax + b\bar x}{q} \Big) , \qquad x \bar x \equiv 1 \pmod q . $$ {#eq:anex-kloosterman-sum}
:::

对于$q = 7$，$1, \dots, 6$的逆是$1, 4, 5, 2, 3, 6$，且$S(1, 1; 7) = 2 \cos \frac{4\pi}{7} + 4 \cos \frac{2\pi}{7} = 2.0489$。

## 用四阶矩得到的界

Kloosterman 的想法是，把所有模$p$的和的四次方加起来。这里只需计算两个方程的解的个数。

::: theorem thm:anex-kloosterman (克洛斯滕迈尔)
设$p$为质数，设$a$和$b$为整数，且二者不同时被$p$整除。则
$$ |S(a, b; p)| < 2^{1/4} \, p^{3/4} . $$ {#eq:anex-kloosterman}
:::

::: proof
若$p$整除$a$和$b$中的一个，则$S(a, b; p)$是$e(\frac xp)$对$x \not\equiv 0$求和的结果，且该和为$-1$。对于$p = 2$，只有一个项。设$p$为奇数且$p \nmid ab$。将$ux$代入$x$中的位置，得到$S(a, b; p) = S(ua, \bar u b; p)$，其中$p \nmid u$。因此$S(a, b; p) = S(1, ab; p)$，而每个值$S(1, c; p)$都来自$p - 1$对$(a, b)$。

*第一步：计数。* 展开$|S|^4 = S S \bar S \bar S$，并对所有$a$和$b$模$p$求和。对$a$的求和为$p$或 0，对$b$的求和同样如此。结果是$p^2 A$，其中$A$是满足$x_i \not\equiv 0$、$x_1 + x_2 \equiv x_3 + x_4$和$\bar x_1 + \bar x_2 \equiv \bar x_3 + \bar x_4$的$(x_1, x_2, x_3, x_4)$的个数。设$s \equiv x_1 + x_2$。若$s \equiv 0$，则$x_2 \equiv -x_1$且$x_4 \equiv -x_3$，两个方程都成立。这是$(p - 1)^2$个解。若$s \not\equiv 0$，第二个方程说明$\frac{s}{x_1 x_2} \equiv \frac{s}{x_3 x_4}$，所以$x_1 x_2 \equiv x_3 x_4$。于是$x_3, x_4$是$x_1, x_2$的同一个二次多项式的零点，因此它们是$x_1, x_2$的两种顺序之一。满足$x_1 = x_2$的$p - 1$对中，每对有一个解；其余$(p - 1)(p - 3)$对中，每对有两个解。合起来$A = 3 (p - 1)(p - 2)$。

*第二步：一个求和。* 在关于$a$和$b$的求和中，配对$a = b = 0$给出$(p - 1)^4$。含一个零的$2(p - 1)$个配对各给出 1。其他配对给出$(p - 1) \sum_c S(1, c; p)^4$。所以
$$ \sum_{c = 1}^{p - 1} |S(1, c; p)|^4 = 3p^2 (p - 2) - (p - 1)^3 - 2 = 2p^3 - 3p^2 - 3p - 1 < 2p^3 . $$ {#eq:anex-fourth-moment}
每一项都小于 $2p^3$。
:::

韦伊证明了$|S(a, b; p)| \le 2\sqrt p$（对$p \nmid ab$）[@weil1948]。我们不加证明地陈述这一点。四阶矩表明指数$\frac12$是最优的。对于$p = 7$，界为$2 \sqrt 7 = 5.2915$。对于$p = 1009$，最大值为$62.92$，而$2 \sqrt p = 63.53$（@fig:anex-kloosterman）。

::: figure fig:anex-kloosterman {fig=t3-anex-kloosterman width=0.8}
$\frac{S(1, b; p)}{2 \sqrt p}$在$p = 1009$和$b = 1, \dots, 1008$时的数值以直方图表示。这些数值介于$-1$和 1 之间，直方图接近半个椭圆（虚线）。
:::

## 从完整和到简短和

::: lemma lem:anex-completion (补全)
设$q \ge 2$，设$g \colon \mathbb{Z} \to \mathbb{C}$具有周期$q$，且设$\hat g(h) = \sum_{n \bmod q} g(n) e(\frac{hn}{q})$。对于一个区间$I$，其中最多包含$N$个整数。
$$ \Big|\sum_{n \in I} g(n) \Big| \le \frac Nq \, |\hat g(0)| + (1 + \log q) \max_{h \not\equiv 0} |\hat g(h)| . $$ {#eq:anex-completion}
:::

::: proof
我们有$g(n) = \frac1q \sum_{h \bmod q} \hat g(h) e(-\frac{hn}{q})$。对$n \in I$求和。$h = 0$这一类给出第一项。对于$1 \le |h| \le \frac q2$，由@lem:anex-geometric可知，$e(-\frac{hn}{q})$关于$n \in I$的和的绝对值至多为$\frac{q}{2|h|}$。因此其他各类贡献至多$\max |\hat g(h)| \cdot \sum_{1 \le h \le q/2} \frac1h$，这个和至多为$1 + \log q$。
:::

::: example ex:anex-inverses (小数目的倒数)
设$p \nmid b$，并设当$p \nmid n$时$g(n) = e(\frac{b \bar n}{p})$，当$p \mid n$时$g(n) = 0$。则$\hat g(h) = S(h, b; p)$和$\hat g(0) = -1$。对于$N \le p$，我们得到$\sum_{n \in I, \, p \nmid n} e(\frac{b \bar n}{p}) = O(p^{3/4} \log p)$。利用韦伊界，指数为$\frac12$。
:::

对于特征$g = \chi$，该引理再次给出波利亚与维诺格拉多夫不等式（@thm:anch-polya-vinogradov）。伯吉斯找到了较短和的界[@burgess1962]。设$p$为素数，$\chi \neq \chi_0$是模$p$的特征，$\varepsilon > 0$，$r \ge 1$为整数，则$\chi(n)$在连续$N$个整数$n$上的和为$O_{\varepsilon, r}(N^{1 - \frac1r} \, p^{\frac{r + 1}{4r^2} + \varepsilon})$。我们不加证明地陈述这一点。当$N = p^{1/4 + \delta}$且$r$很大时，它优于平凡界。

::: check chk:anex-complete
1. 根据定义计算 $S(1, 1; 5)$。
2. 哪个和$\hat g(h)$出现在@lem:anex-completion中（当$g(n) = e(\frac{n^2}{q})$时），当$q$为奇素数时它的大小是多少？
:::
