---
title: 无限增长，递增数列
---

有些数列没有极限，因为它们会超过任何界，就像在 1.1 中不断按平方键一样。它们仍然有去向，我们可以指出这个去向。接着我们按增长速度比较增长数列，并证明解决计算器游戏问题的定理：有上界的递增数列必有极限。

## 趋向无穷

::: definition def:sql-infinity (趋向无穷)
数列 $a_n$ **趋于无穷**，如果对每一个水平 $M$，都存在整数 $N$，使得
$$ a_n > M \quad \text{for every } n \ge N. $$
我们写作 $a_n \to \infty$ 或 $\lim_{n \to \infty} a_n = \infty$。同样，若对每一个 $M$，从某个下标起各项都小于 $M$，则记 $a_n \to -\infty$。
:::

趋于无穷的数列仍然是发散的：$\infty$ 不是数，@sec:sql-tends 的定义也不适用于它。游戏和以前一样，只是用“水平”代替“区间”。一名玩家任意指定一个水平 $M$，另一名玩家必须给出一个 $N$，使得从该项起所有项都高于它。

::: example ex:sql-sqrt-infinity (根、幂与对数无限增长)
对 $a_n = \sqrt n$ 和水平 $M > 0$，$\sqrt n > M$ 当且仅当 $n > M^2$。所以当 $M$ 为整数时，$N = M^2 + 1$ 可行，如 @fig:sql-infinity。对 $a_n = \log_2 n$，$\log_2 n > M$ 当且仅当 $n > 2^M$，所以对数也趋于无穷，尽管要过十亿项才达到 $M = 30$。对 $b > 1$，S20 的@thm:gsq-size说明 $b^n \to \infty$。
:::

::: figure fig:sql-infinity {fig=s24-sql-infinity width=0.9}
各项 $\sqrt{n}$ 和水平 $M = 5$。从 $N = 26$ 起每一项都高于这个水平。水平 $M = 10$ 需要 $N = 101$。
:::

::: proposition prop:sql-reciprocal (大与小)
设 $a_n > 0$ 对任意 $n$ 成立。则 $a_n \to \infty$ 当且仅当 $\frac{1}{a_n} \to 0$。
:::

::: proof
对于$M > 0$和$\varepsilon = \frac1M$，不等式$a_n > M$和$\frac{1}{a_n} < \varepsilon$说的是同一件事。因此，适用于其中一个的$N$也适用于另一个。
:::

::: pitfall pit:sql-unbounded (无界并不等同于趋于无穷。)
数列$0, 2, 0, 4, 0, 6, \dots$中，当$n$为偶数时$a_n = n$，当$n$为奇数时$a_n = 0$，它没有上界。但它不趋于无穷，因为它不断回到0。定义要求从某个下标开始的所有项都高于该水平，而不只是部分项。
:::

## 成长阶梯

序列 $\log_2 n$、$n^2$、$2^n$ 和 $n!$ 都趋于无穷，但速度不同。在 $n = 20$ 处，它们的值约为 4.3、400、一千万和 $2.4 \cdot 10^{18}$。当 $\frac{a_n}{b_n} \to 0$ 时，我们说 $b_n$ 比 $a_n$ 增长得更快。要证明这类说法，我们使用相邻两项的商。

::: proposition prop:sql-ratio (数列的比值判别法)
设对每个$n$都有$a_n > 0$，并假设$\frac{a_{n+1}}{a_n} \to \rho$且$\rho < 1$。那么$a_n \to 0$。
:::

::: proof
设$q = \frac{1 + \rho}{2}$，使$\rho < q < 1$。取容差$q - \rho$，存在$m$，使得对每个$n \ge m$都有$\frac{a_{n+1}}{a_n} < q$。于是$a_{m+1} < q\,a_m$，$a_{m+2} < q^2 a_m$，由归纳法得$0 < a_n < a_m q^{n-m}$对$n > m$成立。右边是常数乘以$q^n$，它趋于0。由夹逼@thm:sql-squeeze得$a_n \to 0$。
:::

这个判别法把数列与等比数列比较。当$\rho = 1$时它什么也不说：$\frac1n$和$1$的比值都趋于1，而只有前者趋于0。

::: proposition prop:sql-ladder (成长阶梯)
设$k \ge 1$为一个整数且$b > 1$。则
$$ \frac{\log_2 n}{n} \to 0, \qquad \frac{n^k}{b^n} \to 0, \qquad \frac{b^n}{n!} \to 0, \qquad \frac{n!}{n^n} \to 0. $$
所以每个$\log_2 n$、$n^k$、$b^n$、$n!$和$n^n$都比前一个增长得更快。
:::

::: proof
对于$a_n = \frac{n^k}{b^n}$，比值是$\frac{a_{n+1}}{a_n} = \frac{1}{b}\left(1 + \frac1n\right)^k$。由这些规则，$\left(1 + \frac1n\right)^k \to 1$，所以比值趋于$\frac1b < 1$，而@prop:sql-ratio适用。

对于$a_n = \frac{b^n}{n!}$，比值为$\frac{b}{n + 1}$，它趋近于$0 < 1$。

对于$a_n = \frac{n!}{n^n}$，比值是
$$ \frac{(n + 1)!}{(n + 1)^{n+1}} \cdot \frac{n^n}{n!} = \frac{n^n}{(n + 1)^n} = \frac{1}{\left(1 + \frac1n\right)^n} \le \frac12, $$
因为由@prop:dbl-bernoulli有$\left(1 + \frac1n\right)^n \ge 1 + n \cdot \frac1n = 2$。所以$a_{n+1} \le \frac12 a_n$，而$0 < a_n \le \left(\frac12\right)^{n-1} a_1$趋于0。

对于对数，取满足$2^k \le n < 2^{k+1}$的整数$k$。那么$k \le \log_2 n < k + 1$，所以
$$ 0 \le \frac{\log_2 n}{n} < \frac{k + 1}{2^k} = 2 \cdot \frac{k + 1}{2^{k+1}}. $$
由取$b = 2$的第二个极限，只要$k$足够大，右边就小于任意给定的$\varepsilon$，比如$k \ge K$。每个$n \ge 2^K$都有$k \ge K$，所以对这些$n$有$\frac{\log_2 n}{n} < \varepsilon$。
:::

@fig:sql-growth展示$n \le 20$的阶梯。这个次序只从某个下标开始成立：对从2到58的每个$n$，$n^{10}$都大于$2^n$，而$2^n$到$n = 59$才永久超过它。这又是@pit:sql-table的陷阱。那个陷阱中的数列$\frac{1000^n}{n!}$由比值$\frac{1000}{n + 1}$趋于0，但它的比值到$n = 1000$才低于1。

::: figure fig:sql-growth {fig=s24-sql-growth width=0.9}
对数刻度上的增长阶梯，取$n = 1, \dots, 20$。像$2^n$这样的等比数列在这个刻度上是一条直线。$n$的幂在它下面弯向下，而$n!$在它上面弯向上。
:::

## 有上界的递增数列

许多数列的极限没有公式。对它们，我们需要一种不指出极限也能证明极限存在的方法。下面这个定理最有用。如果对每个$n$都有$a_n \le a_{n+1}$，就称数列是*递增*的，如S20中那样；如果存在数$B$，对每个$n$都有$a_n \le B$，就称数列*有上界*。

::: theorem thm:sql-monotone (递增且有界)
有上界的递增数列有极限。有下界的递减数列有极限。
:::

::: proof
设$a_n$递增，且对每个$n$都有$a_n \le B$。像@fig:sql-bisection中那样，用不断对半分的方法构造闭区间。从$[l_0, u_0] = [a_1, B]$开始。每个区间有两个性质：某一项至少等于它的左端点，且没有项大于它的右端点。第一个区间有这个性质，这由$a_1$和$B$保证。

给定$[l_k, u_k]$，设$m$是它的中点。如果某一项至少为$m$，取$[l_{k+1}, u_{k+1}] = [m, u_k]$；否则取$[l_k, m]$。两种情况下新区间都保持这两个性质。每个区间都在前一个区间内，第$k$个区间的宽度是$\frac{B - a_1}{2^k}$，它趋于0。由实数的完备性，@rem:rexp-complete，恰好有一个数$L$属于所有这些区间。

我们证明$a_n \to L$。设$\varepsilon > 0$，选$k$使$\frac{B - a_1}{2^k} < \varepsilon$。某一项$a_M$至少为$l_k$。由于数列递增，对每个$n \ge M$都有$a_n \ge a_M \ge l_k$，而由第二个性质$a_n \le u_k$。所以$a_n$和$L$都在$[l_k, u_k]$中，且对$n \ge M$有$|a_n - L| \le u_k - l_k < \varepsilon$。

如果$a_n$递减且有下界，那么$-a_n$递增且有上界。它有极限，而由@thm:sql-rules的第2部分，$a_n$也有极限。
:::

::: figure fig:sql-bisection {fig=s24-sql-bisection width=0.9}
对$a_n = 2 - \frac1n$取上界$B = 3$的证明。没有项达到2，所以保留的区间是$[1, 3]$、$[1, 2]$、$[1.5, 2]$、$[1.75, 2]$和$[1.875, 2]$。它们逼近极限2。
:::

该定理像S18一样，直接假定实数完备。在有理数中它不成立：赫伦法则的各项是分数，它们从$x_1$起递减，且始终大于1，但没有分数是它们的极限。

## 计算器游戏

::: proposition prop:sql-cos (余弦按钮)
设$x_0$为任意实数，$x_{n+1} = \cos x_n$。那么这个数列趋于唯一满足$\cos L = L$的数$L$，且$L = 0.739\,085\ldots$
:::

::: proof
对于在$[0, 1]$中的$a$和$b$，@prop:sql-inside的证明给出
$$ |\cos a - \cos b| = 2\left|\sin\frac{a + b}{2}\right|\left|\sin\frac{a - b}{2}\right| \le \sin 1 \cdot |a - b|, $$
因为$\frac{a + b}{2}$位于$[0, 1]$中，正弦在这里递增且至多为$\sin 1 = 0.841\ldots$。另外，余弦在$[0, 1]$上递减，并把它映到$[\cos 1, 1] = [0.540\ldots, 1]$。

先设$x_0 = 1$。那么所有项都在$[0, 1]$中。由于$x_2 = 0.857\ldots < x_0$，由余弦得$x_3 > x_1$，再一次得$x_4 < x_2$。由归纳法，偶数下标的项递减，奇数下标的项递增。由@thm:sql-monotone，它们有极限$A$和$B$。由@prop:sql-inside，$B = \cos A$且$A = \cos B$。于是由$\sin 1 < 1$得$|A - B| \le \sin 1 \cdot |A - B|$，所以$A = B$。称它为$L$。那么$\cos L = L$，所有项都趋于$L$。

现在设$x_0$为任意数。那么$x_1$在$[-1, 1]$中，$x_2 = \cos x_1$在$[\cos 1, 1]$中。从$n = 2$起，所有项都在$[0, 1]$中，且
$$ |x_{n+1} - L| = |\cos x_n - \cos L| \le \sin 1 \cdot |x_n - L|. $$
所以$|x_n - L| \le (\sin 1)^{n-2}\,|x_2 - L|$，它趋于0。如果还有$\cos L' = L'$，起点$x_0 = L'$给出常数数列$L'$，它必须趋于$L$，所以$L' = L$。
:::

这个证明也说明了计算器的速度。在$L$附近，每按一次误差约缩小为$\sin L = 0.67$倍，所以按十次只多出约两位数字。赫伦法则中数字位数每次翻倍，快得多。

::: check chk:sql-growth
1. 对于$a_n = n^2 - 10n$，找出$N$，使得对每个$n \ge N$都有$a_n > 1000$。
2. 用比值判别法证明$\frac{n^3}{3^n} \to 0$。
3. $n^{100}$和$1.01^n$哪个增长得更快？在$n = 100$时哪个更大？
4. 数列$a_1 = 1$，其中$a_{n+1} = \sqrt{2 + a_n}$，递增且始终小于2。@thm:sql-monotone对它说什么？极限是什么？
:::
