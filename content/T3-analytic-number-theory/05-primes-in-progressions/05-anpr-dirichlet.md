---
title: 狄利克雷定理
---

把模4两个剩余类中素数的$\frac{\log p}{p}$相加。由梅滕斯定理，所有素数上的和$p \le x$等于$\log x + O(1)$。

| $x$ | 类1减去$\frac12 \log x$ | 类3减去$\frac12 \log x$ |
| --- | --- | --- |
| $10^2$ | $-1.0138$ | $-0.5685$ |
| $10^3$ | $-1.0860$ | $-0.5589$ |
| $10^4$ | $-1.0991$ | $-0.5670$ |
| $10^5$ | $-1.1083$ | $-0.5669$ |
| $10^6$ | $-1.1120$ | $-0.5665$ |

两列之差保持有界。因此每个剩余类各得$\log x$的一半，在@fig:anpr-mertens中两个和接近两条平行直线。该定理说明这对每个模都成立。

::: figure fig:anpr-mertens {fig=t3-anpr-mertens width=0.85}
把$\frac{\log p}{p}$对素数$p \le x$求和，分别取剩余类1（实线）和模4的剩余类3（虚线），横轴为$x$的对数刻度。点线在$\log x$中的斜率为$\frac12$。
:::

::: theorem thm:anpr-dirichlet (带误差界的狄利克雷定理)
设$q \ge 1$和$\gcd(a, q) = 1$。则对$x \ge 2$
$$ \sum_{\substack{p \le x \\ p \equiv a \, (q)}} \frac{\log p}{p} = \frac{\log x}{\varphi(q)} + O_q(1) . $$ {#eq:anpr-dirichlet}
特别地，模$q$的剩余类$a$中有无穷多个素数。
:::

::: proof
*第1步：含$\chi$和$\log$的和。* 设$\chi \ne \chi_0$。由@prop:anch-l-basic，级数$L(s, \chi)$对$\sigma > 0$收敛；由@thm:ands-convergence，可以逐项求导。因此$\sum \frac{\chi(n) \log n}{n}$收敛，其部分和为$O_q(1)$。

*第2步：出现因子$L(1, \chi)$。* 有$\log n = \sum_{d \mid n} \Lambda(d)$（@ex:arf-mangoldt-inversion）。令$n = dm$，并用$\chi(dm) = \chi(d) \chi(m)$：
$$ \sum_{n \le x} \frac{\chi(n) \log n}{n} = \sum_{d \le x} \frac{\chi(d) \Lambda(d)}{d} \sum_{m \le x/d} \frac{\chi(m)}{m} . $$
由@eq:anch-l-tail（取$s = 1$），内层和是$L(1, \chi)$，误差至多为$\frac{q d}{x}$。由@eq:anpt-psi-bound，误差总和至多为$\frac qx \sum_{d \le x} \Lambda(d) = \frac{q\, \psi(x)}{x} \le 4q$。所以
$$ L(1, \chi) \sum_{d \le x} \frac{\chi(d) \Lambda(d)}{d} = O_q(1) . $$ {#eq:anpr-times-l}

*第3步：相除。* 由@thm:anpr-nonvanishing得$L(1, \chi) \ne 0$。这是唯一用到它的地方。相除后，对每个$\chi \ne \chi_0$
$$ \sum_{d \le x} \frac{\chi(d) \Lambda(d)}{d} = O_q(1) . $$ {#eq:anpr-chi-lambda}

*第4步：主特征。* $\frac{\Lambda(n)}{n}$对所有$n \le x$的和是$\log x + O(1)$，由梅滕斯定理（@eq:ands-mertens-first）可得。满足$\gcd(n, q) > 1$且$\Lambda(n) \ne 0$的$n$是素数$p \mid q$的幂。它们的贡献至多为$\sum_{p \mid q} \frac{\log p}{p - 1} = O_q(1)$。因此$\sum_{n \le x} \frac{\chi_0(n) \Lambda(n)}{n} = \log x + O_q(1)$。

*第5步：一个剩余类。* 正交关系@eq:anch-class-sum给出
$$ \sum_{\substack{n \le x \\ n \equiv a \, (q)}} \frac{\Lambda(n)}{n} = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \sum_{n \le x} \frac{\chi(n) \Lambda(n)}{n} = \frac{\log x}{\varphi(q)} + O_q(1) . $$
幂$p^k$（$k \ge 2$）的贡献至多为$\sum_p \frac{\log p}{p(p - 1)}$，这是有限常数。去掉它们，得到@eq:anpr-dirichlet。右边无界，所以该类中有无穷多个素数。
:::

::: example ex:anpr-four (q=4 时的一页纸证明)
令$\chi = \chi_{-4}$，于是$\chi(n) = 1, -1$对$n \equiv 1, 3 \pmod 4$，而$\chi(n) = 0$对偶数$n$。

级数$\sum \frac{\chi(m)}{m} = 1 - \frac13 + \frac15 - \cdots$是交错级数，各项大小递减。因此其和$L$至少为$1 - \frac13 = \frac23$。含$m > y$的部分，其大小至多为第一个被略去的项，即至多为$\frac1y$。

级数$\sum \frac{\chi(n) \log n}{n} = -\frac{\log 3}{3} + \frac{\log 5}{5} - \cdots$也是交错级数。各项大小递减，因为$\frac{\log t}{t}$对$t \ge e$递减。所以所有部分和都在$-\frac{\log 3}{3}$与0之间。

令$\log n = \sum_{d \mid n} \Lambda(d)$，并令$T(x) = \sum_{d \le x} \frac{\chi(d) \Lambda(d)}{d}$。与第2步一样，
$$ -\frac{\log 3}{3} \le \sum_{n \le x} \frac{\chi(n) \log n}{n} = L \, T(x) + R , \qquad |R| \le \sum_{d \le x} \frac{\Lambda(d)}{d} \cdot \frac dx = \frac{\psi(x)}{x} \le 4 . $$
所以$|L\, T(x)| \le 4 + \frac{\log 3}{3} < 4.4$，并且对所有$x \ge 1$有$|T(x)| \le \frac32 \cdot 4.4 = 6.6$。

令$U(x)$为$\frac{\Lambda(n)}{n}$在奇数$n \le x$上的和。它等于$\log x + O(1)$，因为2的幂的贡献至多为$\log 2$。类1和类3上的和分别为$\frac12 (U(x) \pm T(x))$，所以两者都是$\frac12 \log x + O(1)$。幂$p^k$（$k \ge 2$）的和有限，所以两个类中都有无穷多个素数。
:::

## 1/p 的和

::: corollary cor:anpr-mertens (剩余类上的梅滕斯第二定理)
设$q \ge 1$和$\gcd(a, q) = 1$。存在实常数$B(q, a)$，使得对$x \ge 2$
$$ \sum_{\substack{p \le x \\ p \equiv a \, (q)}} \frac1p = \frac{\log\log x}{\varphi(q)} + B(q, a) + O_q\Big( \frac{1}{\log x} \Big) . $$ {#eq:anpr-mertens}
:::

::: proof
令$S(t)$为@eq:anpr-dirichlet到$t$为止的和，写成$S(t) = \frac{\log t}{\varphi(q)} + \rho(t)$，其中$\rho(t) = O_q(1)$对$t \ge 2$。对函数$\frac{1}{\log t}$用部分求和（@thm:ands-partial-summation），
$$ \sum_{\substack{p \le x \\ p \equiv a \, (q)}} \frac1p = \frac{S(x)}{\log x} + \int_2^x \frac{S(t)}{t \log^2 t} \, dt = \frac{1}{\varphi(q)} + \frac{\rho(x)}{\log x} + \frac{\log\log x - \log\log 2}{\varphi(q)} + \int_2^x \frac{\rho(t)}{t \log^2 t} \, dt . $$
最后一个积分在$x \to \infty$时收敛，且在$x$上方的部分是$O_q\big( \frac{1}{\log x} \big)$。因此@eq:anpr-mertens成立，且具有$B(q, a) = \frac{1 - \log\log 2}{\varphi(q)} + \int_2^\infty \frac{\rho(t)}{t \log^2 t}\, dt$。
:::

对于$q = 4$，常数是$B(4, 1) = -0.286742\ldots$和$B(4, 3) = 0.048239\ldots$（@sec:anpr-computing）。所有$B(q, a)$的和是$B - \sum_{p \mid q} \frac1p$，其常数为梅滕斯常数$B = 0.261497\ldots$。

::: pitfall pit:anpr-rate
方程@eq:anpr-dirichlet并未表明各组在小于$x$的所有素数上拥有相等份额。位于$\frac x{10}$与$x$之间的素数仅对所有组的总和贡献约$\log 10$，因此误差$O_q(1)$可能掩盖这些贡献。下一节需要超过点$s = 1$的内容。
:::

::: check chk:anpr-dirichlet
1. 如果对一个$\chi$有$L(1, \chi) = 0$，那么@thm:anpr-dirichlet的证明中哪一部分失效？哪些等式仍然成立？
2. 由@cor:anpr-mertens推得$\sum_{p \le x} \frac{\chi_{-4}(p)}{p}$有极限。极限是多少？
3. 为什么$\gcd(a, q) = 1$在@thm:anpr-dirichlet中是必要的？
:::
