---
title: 平均值
---

若$h = f * g$，则$\sum_{n \le x} h(n)$等于$f(a) g(b)$对所有满足$ab \le x$的格点$(a, b)$求和。T1 对$f = g = \mathbf{1}$计算过这类点，并在$\sqrt x$处划分过一次（@prop:arf-hyperbola）。现在我们需要两个函数，以及一个可以自行选择的划分位置。

::: lemma lem:ands-hyperbola (双曲线法)
设$f$和$g$为算术函数，其和分别为$F(x) = \sum_{n \le x} f(n)$和$G(x) = \sum_{n \le x} g(n)$。设$y, z \ge 1$为实数，且$x = yz$。则
$$ \sum_{n \le x} (f * g)(n) = \sum_{a \le y} f(a)\, G\Big( \frac xa \Big) + \sum_{b \le z} g(b)\, F\Big( \frac xb \Big) - F(y)\, G(z) . $$ {#eq:ands-hyperbola}
:::

::: proof
左边是$f(a) g(b)$对所有满足$ab \le x$的正整数对求和的结果。这样的正整数对必满足$a \le y$或$b \le z$，否则会有$ab > yz = x$。满足$a \le y$的数对给出第一个和，因为$b$最大只到$\frac xa$。满足$b \le z$的数对给出第二个和。若一个数对同时满足$a \le y$和$b \le z$，它满足$ab \le x$，并且被计算了两次。这些数对的和为$F(y) G(z)$。
:::

@fig:ands-hyperbola展示了$x = 30$时的两条带状区域。

::: figure fig:ands-hyperbola {fig=t3-ands-hyperbola width=0.8}
具有$ab \le 30$的格点。该引理的第一个求和，这里为$y = 5$，取垂直条带$a \le 5$中的点。第二个求和取水平条带$b \le 6$中的点。矩形（深色区域）内的点同时属于两者。
:::

计算机只需在约$y + z$个点上计算和$F$与$G$。若取$y = z = 10^3$，就能用2000项求出$D(10^6) = 13\,970\,034$。当我们对其中一个和有关更多了解时，可以自由选择划分位置，这会很有用，如第3章和第9章所示。

## 函数的平均值

若当$x \to \infty$时$\frac1x \sum_{n \le x} f(n)$有极限，则该极限称为**算术函数$f$的平均值**。对$\mu(n)^2$来说，这个平均值就是整数中平方自由数所占的比例。四分之一的整数能被4整除，九分之一的整数能被9整除，依此类推。若这些条件相互独立，结果应为$\prod_p (1 - \frac{1}{p^2}) = \frac{1}{\zeta(2)} = 0.6079$。下一个定理将证明这一点。

::: theorem thm:ands-mean-value (卷积的平均值)
设$f = \mathbf{1} * g$，其中$\sum_{n = 1}^\infty \frac{\lvert g(n) \rvert}{n} < \infty$。则$f$的平均值为$\sum_{n = 1}^\infty \frac{g(n)}{n}$。
:::

::: proof
我们有$f(n) = \sum_{d \mid n} g(d)$，在$x$以内有$\lfloor \frac xd \rfloor$个$d$的倍数。所以
$$ \sum_{n \le x} f(n) = \sum_{d \le x} g(d) \Big\lfloor \frac xd \Big\rfloor = x \sum_{d \le x} \frac{g(d)}{d} + O\Big( \sum_{d \le x} \lvert g(d) \rvert \Big) . $$ {#eq:ands-mean-sum}
两边除以$x$。第一项趋于$\sum \frac{g(d)}{d}$。对于误差项，把和式在$\sqrt x$处截断。当$d \le \sqrt x$时，有$\frac1x \le \frac{1}{\sqrt x} \cdot \frac1d$；当$\sqrt x < d \le x$时，有$\frac1x \le \frac1d$。因此误差至多为$\frac{1}{\sqrt x} \sum_d \frac{\lvert g(d) \rvert}{d} + \sum_{d > \sqrt x} \frac{\lvert g(d) \rvert}{d}$，且两部分都趋于0。
:::

用函数表示就是$\sum f(n) n^{-s} = \zeta(s)\, G(s)$，其中$G$是$g$的级数，其平均值为$G(1)$。对$f(n) = \mu(n)^2$而言，由@sec:ands-euler-product中的表可得$G(s) = \frac{1}{\zeta(2s)}$。

::: corollary cor:ands-squarefree (无平方因子数)
对于$x \ge 1$我们有$\sum_{n \le x} \mu(n)^2 = \frac{6}{\pi^2}\, x + O(\sqrt x)$。
:::

::: proof
由$\frac{1}{\zeta(2s)} = \sum \mu(d) d^{-2s}$可知$g(d^2) = \mu(d)$，且若$g(n) = 0$中$n$不是平方数，则$\mu^2 = \mathbf{1} * g$。因此
$$ \sum_{n \le x} \mu(n)^2 = \sum_{d \le \sqrt x} \mu(d) \Big\lfloor \frac{x}{d^2} \Big\rfloor = x \sum_{d \le \sqrt x} \frac{\mu(d)}{d^2} + O(\sqrt x) . $$ {#eq:ands-squarefree-count}
所有$d$的和为$\frac{6}{\pi^2}$，由@prop:ands-first-series可知。缺失部分至多为$\frac1x + \int_{\sqrt x}^\infty \frac{du}{u^2} = \frac1x + \frac{1}{\sqrt x}$。乘以$x$后得$O(\sqrt x)$。
:::

| $x$ | 平方自由数$n \le x$ | $\frac{6}{\pi^2} x$ | 误差 |
| --- | --- | --- | --- |
| $10^2$ | 61 | 60.79 | 0.21 |
| $10^4$ | 6 083 | 6 079.27 | 3.73 |
| $10^6$ | 607 926 | 607 927.10 | $-1.10$ |

## 除数问题

对$\tau = \mathbf{1} * \mathbf{1}$，该定理不适用，因为$\sum \frac1n$发散，$\tau$没有平均值。若只用和$\sum_{a \le x} \lfloor \frac xa \rfloor$，则每个$a$都会带来误差$O(1)$，总误差为$O(x)$。在$\sqrt x$处截断后，这样的误差只有$2 \sqrt x$个。

::: theorem thm:ands-divisor (狄利克雷除数定理)
对于 $x \ge 1$
$$ D(x) = \sum_{n \le x} \tau(n) = x \log x + (2\gamma - 1)\, x + O(\sqrt x) . $$ {#eq:ands-divisor}
:::

::: proof
取@lem:ands-hyperbola中的$f = g = \mathbf{1}$和$y = z = \sqrt x$。则有$F(u) = G(u) = \lfloor u \rfloor$，且$D(x) = 2 \sum_{a \le \sqrt x} \lfloor \frac xa \rfloor - \lfloor \sqrt x \rfloor^2$。去掉整数部分后，第一个和中的每个$a$对应的项至多改变1。又因为$\lfloor \sqrt x \rfloor = \sqrt x + O(1)$的平方是$x + O(\sqrt x)$。再使用$\sqrt x$处的@eq:ands-harmonic，
$$ D(x) = 2x \Big( \log \sqrt x + \gamma + O\Big( \frac{1}{\sqrt x} \Big) \Big) - x + O(\sqrt x) = x \log x + (2\gamma - 1)\, x + O(\sqrt x) . $$
:::

| $x$ | $D(x)$ | 主项 | 误差 | 误差除以 $\sqrt x$ |
| --- | --- | --- | --- | --- |
| $10^2$ | 482 | 475.96 | 6.04 | 0.604 |
| $10^4$ | 93 668 | 93 647.72 | 20.28 | 0.203 |
| $10^6$ | 13 970 034 | 13 969 941.89 | 92.11 | 0.092 |

最后一列在变小，所以指数$\frac12$可能太大了。在$O(x^\theta)$中，哪些指数$\theta$是可能的？这就是**狄利克雷除数问题**。对任何$\theta < \frac14$，误差都不是$O(x^\theta)$；并且每个$\theta > \frac14$都可能出现，这是一个尚未解决的猜想[@titchmarsh1986，第12章]。在第9章中，我们用指数和证明了$O(x^{1/3} \log x)$。

## 圆内格点问题

有多少对整数$(a, b)$满足$a^2 + b^2 \le x$？这个数量是$\sum_{0 \le n \le x} r_2(n)$，其中$r_2(n)$是满足$a^2 + b^2 = n$的数对个数。这里求和从$n = 0$开始，而$r_2(0) = 1$计入了原点。

当$x = 10^4$时有31 417对，而$\pi x = 31\,415.93$。当$x = 10^6$时有3 141 549对，$\pi x$比它多$43.65$。

::: proposition prop:ands-circle (圆内格点)
对于$x \ge 1$我们有$\sum_{0 \le n \le x} r_2(n) = \pi x + O(\sqrt x)$。该估计也适用于从$n = 1$开始的和。
:::

想法在@fig:ands-circle中。在圆盘内的每一个格点周围放一个边长为1的正方形。这些正方形的总面积就是我们想要的数值。它们的并集几乎就是半径为$\sqrt x$的圆盘。@exr:ands-circle请你完成证明。

::: figure fig:ands-circle {fig=t3-ands-circle width=0.6}
围绕69个格点的单位正方形$a^2 + b^2 \le 20$。它们覆盖半径为$\sqrt{20} - \frac{\sqrt2}{2}$的内圆，且位于半径为$\sqrt{20} + \frac{\sqrt2}{2}$的外圆之内。中间圆的半径为$\sqrt{20}$。
:::

**高斯圆问题**问的是这个误差项中最好的指数。猜想仍是$\frac14$。这两个问题关系密切。

::: example ex:ands-two-squares (用双曲线法求圆内格点数)
由@prop:sqs-r2，当$n \ge 1$时$r_2(n) = 4 \sum_{d \mid n} \chi(d)$。这里，对$d = 4k + 1$有$\chi(d)$为$1$，对$d = 4k + 3$它等于$-1$，而对偶数$d$它等于0。所以$r_2 = 4\, (\mathbf{1} * \chi)$，且$\chi$的和只取0和1这两个值。在引理中取$f = \mathbf{1}$、$g = \chi$和$y = z = \sqrt x$，第一个和与乘积都是$O(\sqrt x)$。所以
$$ \sum_{1 \le n \le x} \frac{r_2(n)}{4} = \sum_{b \le \sqrt x} \chi(b) \Big\lfloor \frac xb \Big\rfloor + O(\sqrt x) = x \sum_{b \le \sqrt x} \frac{\chi(b)}{b} + O(\sqrt x) . $$
级数$1 - \frac13 + \frac15 - \cdots$的和为$\frac\pi4$（@prop:leibniz-pi），在$\sqrt x$之后缺失的部分最多为$\frac{1}{\sqrt x}$。因此我们再次得到$\frac{\pi x}{4} + O(\sqrt x)$。
:::

::: check chk:ands-mean-values
1. 用@lem:ands-hyperbola，取$y = 2$和$z = 5$，求$D(10)$。
2. 设$g(1) = 1$，$g(2) = -1$，其余情形$g(n) = 0$。哪个$f$等于$\mathbf{1} * g$？它的平均值是多少？
3. 函数$\log n$没有平均值。函数$\Lambda(n)$有平均值吗？切比雪夫界告诉我们什么？
:::
