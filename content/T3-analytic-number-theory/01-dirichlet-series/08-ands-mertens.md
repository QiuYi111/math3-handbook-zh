---
title: 梅滕斯定理
---

乘积$\frac12 \cdot \frac23 \cdot \frac45 \cdot \frac67 = 0.2286$是不能被小于等于7的任何素数整除的整数部分。对于所有不超过$x$的素数，这个乘积有多小？以及求和$\frac1p$的增长速度如何？

| $x$ | $\sum_{p \le x} \frac{\log p}{p} - \log x$ | $\sum_{p \le x} \frac1p$ | $\sum_{p \le x} \frac1p - \log \log x$ | $e^\gamma \log x \prod_{p \le x} (1 - \frac1p)$ |
| --- | --- | --- | --- | --- |
| $10^2$ | $-1.23570$ | 1.80282 | 0.27564 | 0.98686 |
| $10^3$ | $-1.29824$ | 2.19808 | 0.26544 | 0.99613 |
| $10^4$ | $-1.31948$ | 2.48306 | 0.26273 | 0.99877 |
| $10^6$ | $-1.33193$ | 2.88733 | 0.26154 | 0.99996 |

$\frac1p$在100万以下的78 498个素数上求和，结果还不到3，但它的增长速度是$\log \log x$。其他各列似乎都有极限。

::: theorem thm:ands-mertens (梅滕斯定理)
对于 $x \ge 2$
$$ \sum_{n \le x} \frac{\Lambda(n)}{n} = \log x + O(1) , \qquad \sum_{p \le x} \frac{\log p}{p} = \log x + O(1) . $$ {#eq:ands-mertens-first}
存在一个常数 $B$ 使得
$$ \sum_{p \le x} \frac1p = \log \log x + B + O\Big( \frac{1}{\log x} \Big) , $$ {#eq:ands-mertens-second}
并且
$$ \prod_{p \le x} \Big( 1 - \frac1p \Big) = \frac{e^{-\gamma}}{\log x} \Big( 1 + O\Big( \frac{1}{\log x} \Big) \Big) . $$ {#eq:ands-mertens-third}
:::

这些是**梅滕斯定理**，出自1874年。误差项中的所有常数都可以算出。我们用两种方法计算$\log \lfloor x \rfloor !$，再用分部求和消去因子$\log p$。常数$e^{-\gamma}$需要用到$s = 1$附近的$\zeta(s)$。

::: proof
**第一个公式。** 由@ex:arf-mangoldt-inversion，$\log n = \sum_{d \mid n} \Lambda(d)$。对$n \le x$求和。每个$d$都能整除这些$n$中的$\lfloor \frac xd \rfloor$个，所以
$$ \log \lfloor x \rfloor ! = \sum_{d \le x} \Lambda(d) \Big\lfloor \frac xd \Big\rfloor = x \sum_{d \le x} \frac{\Lambda(d)}{d} + O(\psi(x)) . $$ {#eq:ands-factorial-lambda}
每个素数$p \le x$对$\psi(x)$中每个幂$p^k \le x$都贡献$\log p$，在全部范围内至多为$\log x$。所以由@ex:ands-theta-pi，有$\psi(x) \le \pi(x) \log x \le 4x$。由@prop:ands-basic-sums，左边为$x \log x + O(x)$。两边除以$x$。

@eq:ands-mertens-first中的两个和相差素数幂$p^k$，且具有$k \ge 2$。它们至多贡献$\sum_p \frac{\log p}{p(p - 1)}$，该级数收敛。

**倒数的和。** 设$L(x) = \sum_{p \le x} \frac{\log p}{p} = \log x + r(x)$，其中当$x \ge 2$时$\lvert r(x) \rvert \le C$。用分部求和：令$a_n = \frac{\log n}{n}$在素数处取值，在其他地方取0，并取$f(t) = \frac{1}{\log t}$和$m = 2$：
$$ \sum_{p \le x} \frac1p = \frac{L(x)}{\log x} + \int_2^x \frac{L(t)}{t \log^2 t}\, dt = 1 + \frac{r(x)}{\log x} + \int_2^x \frac{dt}{t \log t} + \int_2^x \frac{r(t)}{t \log^2 t}\, dt . $$ {#eq:ands-mertens-parts}
第一个积分是 $\log \log x - \log \log 2$。第二个积分在 $x \to \infty$时收敛，因为 $\int \frac{dt}{t \log^2 t} = -\frac{1}{\log t}$，而 $x$之后的部分至多为 $\frac{C}{\log x}$。这证明了 @eq:ands-mertens-second，其常数为 $B = 1 - \log \log 2 + \int_2^\infty \frac{r(t)}{t \log^2 t}\, dt$。

**乘积。** 设$c = \sum_p \big( -\log(1 - \frac1p) - \frac1p \big)$。$p$的项为$\sum_{k \ge 2} \frac{1}{k p^k}$，它介于0和$\frac{1}{p^2}$之间。因此级数收敛，且其中$p > x$的部分为$O(\frac1x)$。于是$\sum_{p \le x} \log(1 - \frac1p) = -\sum_{p \le x} \frac1p - c + O(\frac1x) = -\log \log x - B - c + O(\frac{1}{\log x})$。由@lem:ands-mertens-constant得$B + c = \gamma$。取指数，得@eq:ands-mertens-third。
:::

::: lemma lem:ands-mertens-constant (常数)
@eq:ands-mertens-second的常数$B$是
$$ B = \gamma + \sum_p \Big( \log \Big( 1 - \frac1p \Big) + \frac1p \Big) . $$ {#eq:ands-mertens-constant}
:::

欧拉常数来自整数，出现在$H(x) = \log x + \gamma + O(\frac1x)$中；$B$来自质数。要比较它们，注意$P(e^u) = \sum_{p \le e^u} \frac1p$的变化类似$\log u + B$，$H(u)$类似$\log u + \gamma$。我们以权重$\delta e^{-\delta u}$对这两个函数取平均值。

::: proof
设$0 < \delta < 1$，$P(x) = \sum_{p \le x} \frac1p$。对质数用部分求和，取$a_n = \frac1n$和$f(t) = t^{-\delta}$，再代入$t = e^u$，得
$$ \sum_p \frac{1}{p^{1 + \delta}} = \delta \int_1^\infty \frac{P(t)}{t^{1 + \delta}}\, dt = \delta \int_0^\infty P(e^u)\, e^{-\delta u}\, du . $$ {#eq:ands-mean-p}
边界项$P(x) x^{-\delta}$趋于0，因为$P(x) \le H(x)$。同样，取$a_n = \frac1n$对所有$n$和$f(u) = e^{-\delta u}$都成立，则
$$ -\log(1 - e^{-\delta}) = \sum_{n = 1}^\infty \frac{e^{-\delta n}}{n} = \delta \int_0^\infty H(u)\, e^{-\delta u}\, du , $$ {#eq:ands-mean-h}
当$u < 1$时，$H(u) = 0$。设$\rho(u) = P(e^u) - H(u) - (B - \gamma)$。当$u \ge 1$时，有$e^u \ge 2$，所以由@eq:ands-mertens-second和@eq:ands-harmonic得$\lvert \rho(u) \rvert \le \frac Cu$。当$0 \le u \le 1$时，函数$\rho$有界，可取其上界为同一个$C$。现在$\delta \int_0^\infty e^{-\delta u}\, du = 1$，所以两个积分之差为
$$ \sum_p \frac{1}{p^{1 + \delta}} + \log(1 - e^{-\delta}) = B - \gamma + \delta \int_0^\infty \rho(u)\, e^{-\delta u}\, du . $$ {#eq:ands-compare-means}
我们在$1$和$\frac1\delta$处截断最后一个积分。最后一项的绝对值至多为$C\delta \big( 1 + \int_1^{1/\delta} \frac{du}{u} + \delta \int_{1/\delta}^\infty e^{-\delta u}\, du \big) \le C \delta ( 2 + \log \frac1\delta )$，且当$\delta \to 0$时，它趋于0。

由@eq:ands-log-zeta，左边的和为$\log \zeta(1 + \delta) - \sum_p \sum_{k \ge 2} \frac{1}{k p^{k(1 + \delta)}}$。在双重求和中，对每个$\delta \ge 0$，$p$项都在0与$\frac{1}{p^2}$之间。由魏尔斯特拉斯判别法（@prop:nsp-m-test），该和关于$\delta$连续，并趋于它在$\delta = 0$处的值$c$。最后，$\delta\, \zeta(1 + \delta) \to 1$且$\frac{1 - e^{-\delta}}{\delta} \to 1$，所以这两个数的对数都趋于0。它们的和为$\log \zeta(1 + \delta) + \log(1 - e^{-\delta})$。所以@eq:ands-compare-means的左边趋于$-c$，右边趋于$B - \gamma$。这就是$B = \gamma - c$。
:::

@fig:ands-mertens展示$\frac1p$之和趋近其极限有多快。

::: figure fig:ands-mertens {fig=t3-ands-mertens width=0.85}
$\sum_{p \le x} \frac1p - \log \log x$在$2 \le x \le 10^6$上的图像，横轴为对数轴。它在每个质数处跃升，在质数之间下降。虚线是$B = 0.26149\ldots$
:::

当$2 \le x \le 10^7$时，我们的计算得到误差在0与$\frac{0.53}{\log x}$之间。第3章将说明，当$x$较大时，误差要小得多。

## φ 的最小值

当$n$有很多小质因数时，$\frac{\varphi(n)}{n} = \prod_{p \mid n} (1 - \frac1p)$较小。最好的数是前几个质数的乘积$N$。计算它们的$\frac{\varphi(N)}{N} \log \log N$。

| $N$ | $\frac{\varphi(N)}{N}$ | $\frac{\varphi(N)}{N} \log \log N$ |
| --- | --- | --- |
| $2 \cdot 3 \cdot 5 = 30$ | 0.26667 | 0.32643 |
| $2 \cdot 3 \cdots 17 = 510\,510$ | 0.18053 | 0.46502 |
| $2 \cdot 3 \cdots 59$ | 0.13378 | 0.52067 |

::: proposition prop:ands-phi-minimal (φ 的最小值)
$$ \liminf_{n \to \infty} \frac{\varphi(n) \log \log n}{n} = e^{-\gamma} = 0.56145\ldots $$
:::

::: proof
设$n$很大。至多有$\frac{\log n}{\log \log n}$个素数$p > \log n$整除$n$，因为它们的乘积至多为$n$。对它们求$1 - \frac1p$的乘积至少为$(1 - \frac{1}{\log n})^{\log n/\log \log n}$，而这趋于 1。整除$n$的素数$p \le \log n$是直到$\log n$的所有素数中的一部分。所以由@eq:ands-mertens-third
$$ \frac{\varphi(n)}{n} \ge (1 + o(1)) \prod_{p \le \log n} \Big( 1 - \frac1p \Big) = (1 + o(1))\, \frac{e^{-\gamma}}{\log \log n} . $$
这表明下限至少为 $e^{-\gamma}$。

对于另一个方向，设$N$为所有素数$p \le y$的乘积。则有$\frac{\varphi(N)}{N} = \frac{e^{-\gamma}}{\log y} (1 + o(1))$和$\log N = \theta(y)$。我们有$\theta(y) \le \psi(y) \le 4y$。大于$\sqrt y$和@thm:cheb-bounds的素数给出$\theta(y) \ge \big( \pi(y) - \sqrt y \big) \log \sqrt y \ge \frac y7$，对所有充分大的$y$成立。所以$\log \log N = \log y + O(1)$，且$\frac{\varphi(N) \log \log N}{N} \to e^{-\gamma}$对$y \to \infty$成立。
:::

::: pitfall pit:ands-phi
这是一个下极限，而不是对每个$n$的界。不等式$\varphi(n) \ge e^{-\gamma} \frac{n}{\log \log n}$对表中的所有数都不成立。把$e^{-\gamma}$换成$e^{-\gamma} - \varepsilon$后，它对每个$\varepsilon > 0$和所有$n \ge n_0(\varepsilon)$都成立。
:::

::: check chk:ands-mertens
1. 估算所有素数 $p \le 10^{100}$ 上 $\frac1p$ 的和。
2. 求 $\sum_{x < p \le x^2} \frac1p$ 在 $x \to \infty$ 中的极限。
3. 哪些整数没有介于$10^3$和$10^6$之间的素因子？使用@eq:ands-mertens-third。
:::
