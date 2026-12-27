---
title: 临界线右侧的平均值
---

求$\zeta(\sigma + it)$的通常大小比求其最大大小容易。表中给出$|\zeta(\sigma + it)|^2$在$1 \le t \le T$上的平均值。

| $\sigma$ | $T = 10$ | $T = 100$ | $T = 1000$ | $\zeta(2\sigma)$ |
|---|---|---|---|---|
| $2$ | $0.988$ | $1.073$ | $1.082$ | $1.0823$ |
| $1$ | $0.965$ | $1.508$ | $1.623$ | $1.6449$ |
| $\frac34$ | $0.963$ | $1.954$ | $2.384$ | $2.6124$ |
| $\frac12$ | $0.971$ | $2.974$ | $5.216$ | （无） |

前三行中，平均值趋于$\zeta(2\sigma)$，并且$\sigma$越小时趋于得越慢。最后一行中，平均值会增长。$\zeta(2\sigma) = \sum n^{-2\sigma}$来自哪里？它是平方和。不同$n$的波$n^{-it}$表现得像正交向量，勾股定理给出系数平方和。

::: proposition prop:anzf-mean-dirichlet (狄利克雷级数的均方值)
设$\sum_n |a_n| n^{-\sigma} < \infty$，且设$F(t) = \sum_n a_n n^{-\sigma - it}$。则
$$ \lim_{T \to \infty} \frac1T \int_1^T |F(t)|^2 \, dt = \sum_{n = 1}^\infty |a_n|^2 n^{-2\sigma} . $$ {#eq:anzf-mean-dirichlet}
:::

::: proof
二重级数$F(t) \overline{F(t)} = \sum_{m, n} a_m \overline{a_n} (mn)^{-\sigma} \big( \frac nm \big)^{it}$在$t$上绝对且一致收敛，因此可以逐项积分。当$m = n$时，波的平均值趋于$1$。当$m \neq n$时，$(\frac nm)^{it}$的积分绝对值至多为$\frac{2}{|\log(n/m)|}$，因此平均值趋于$0$。所有平均值的绝对值都不超过$1$。在变量$T$上由M判别法可逐项取极限。
:::

这证明了第一行，以及所有$\sigma > 1$。对$\sigma \le 1$，级数不绝对收敛。我们改为取@lem:anzf-approximation的有限和，并统计满足$m \neq n$的项。

::: lemma lem:anzf-off-diagonal (对角线外的项)
设 $\frac12 < \sigma \le 1$ 和 $X \ge 2$。则
$$ D(X) = \sum_{1 \le m < n \le X} \frac{1}{(mn)^\sigma \log(n/m)} = O\big( X^{2 - 2\sigma} \log^2 X \big) $$
其中常数是绝对常数。
:::

::: proof
*含$m < \frac n2$的项。* 这里$\log\frac nm > \log 2$。对$n \le X$，有$n^{-\sigma} = n^{1 - \sigma} \cdot \frac1n \le \frac{X^{1 - \sigma}}{n}$。所以这些项的和至多为$\frac{1}{\log 2} \big( \sum_{n \le X} n^{-\sigma} \big)^2 \le \frac{1}{\log 2} X^{2 - 2\sigma} (1 + \log X)^2$。

*含$\frac n2 \le m < n$的项。* 令$m = n - r$，其中$1 \le r \le \frac n2$。则$\log\frac nm = -\log(1 - \frac rn) \ge \frac rn$，且$m^{-\sigma} \le 2 n^{-\sigma}$。所以这些项的和至多为
$$ \sum_{n \le X} \frac{2}{n^{2\sigma}} \sum_{r \le n} \frac nr \le 2 (1 + \log X) \sum_{n \le X} \frac{n^{2 - 2\sigma}}{n} \le 2 X^{2 - 2\sigma} (1 + \log X)^2 . $$
:::

::: theorem thm:anzf-mean-square (临界线右侧的均方值)
对于每个固定的 $\sigma > \frac12$，
$$ \lim_{T \to \infty} \frac1T \int_1^T |\zeta(\sigma + it)|^2 \, dt = \zeta(2\sigma) . $$ {#eq:anzf-mean-square}
:::

::: proof
设$\frac12 < \sigma \le 1$。所有常数可以依赖于$\sigma$。我们对$T \ge 2$计算$[T, 2T]$上的积分，然后把这样的区间相加。

*一个区间。* 对$T \le t \le 2T$用@lem:anzf-approximation，取$x = T$。项$\frac{T^{1 - s}}{s - 1}$的大小至多为$\frac{T^{1 - \sigma}}{T}$。所以$\zeta(\sigma + it) = P(t) + E(t)$，其中$P(t) = \sum_{n \le T} n^{-\sigma - it}$且$E(t) = O(T^{-\sigma})$。展开$|P|^2 = P \overline{P}$并积分。含$m = n$的项给出$T \sum_{n \le T} n^{-2\sigma} = T \zeta(2\sigma) + O(T^{2 - 2\sigma})$。含$m \neq n$的项绝对值至多为$4 D(T)$，因为对$m < n$，$(\frac nm)^{it}$的每个积分绝对值至多为$\frac{2}{\log(n/m)}$。由@lem:anzf-off-diagonal和$2 - 2\sigma < 1$，
$$ \int_T^{2T} |P(t)|^2 \, dt = T \zeta(2\sigma) + O\big( T^{2 - 2\sigma} \log^2 T \big) = T \zeta(2\sigma) + o(T) . $$
此外 $\int_T^{2T} |E|^2 = O(T^{1 - 2\sigma})$。由柯西-施瓦茨不等式可知交叉项至多为 $2 \big( \int |P|^2 \int |E|^2 \big)^{1/2} = O(T^{1 - \sigma})$。因此 $\int_T^{2T} |\zeta(\sigma + it)|^2 \, dt = T \zeta(2\sigma) + o(T)$。

*所有区间。* 设$\varepsilon > 0$，并选取$U_0$，使得当$U \ge U_0$时，$[U, 2U]$的误差不超过$\varepsilon U$。把$[1, T]$分成$[\frac T2, T], [\frac T4, \frac T2], \dots$，只要左端点$U$至少为$U_0$。这些长度之和为$T + O_\varepsilon(1)$，误差之和至多为$\varepsilon T$，剩下的积分是$O_\varepsilon(1)$。因此当$T$足够大时，平均值与$\zeta(2\sigma)$之差不超过$2\varepsilon$。对$\sigma > 1$，用@prop:anzf-mean-dirichlet，取$a_n = 1$。
:::

很大的值很少见。$t \in [1, T]$中满足$|\zeta(\sigma + it)| \ge V$的部分，长度至多为$\big( \zeta(2\sigma) + o(1) \big) \frac{T}{V^2}$。对于$\sigma = \frac12$，证明在两处失效：$\sum n^{-2\sigma}$的增长像$\log T$，而$D(T)$的上界大于$T$。第10.6节用更精细的工具证明，$[1, T]$上的积分渐近于$T \log T$。

::: check chk:anzf-mean-square
1. 当$T$很大时，$|\zeta(2 + it)|^2$的平均值用$\pi$表示是什么？
2. 在证明中，为何$x = T$对所有$t \le 2T$都足够大？
3. @prop:anzf-mean-dirichlet中哪些$a_n$给出$1/|\zeta(2 + it)|^2$的平均值？
:::
