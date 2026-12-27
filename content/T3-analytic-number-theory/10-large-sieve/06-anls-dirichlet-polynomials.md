---
title: 狄利克雷多项式
---

$n^{-it}$是变量$t$的波，具有频率$\log n$。$\log n$之后的间隔约为$\frac1n$。这是@thm:anls-hilbert第二部分中权重的原因。

## 平均值

**狄利克雷多项式**是有限和$D(s) = \sum_{n \le N} a_n n^{-s}$，系数为复数。我们在直线$s = it$上研究它。换到另一条直线$s = \sigma + it$，会把$a_n$变成$a_n n^{-\sigma}$。

::: theorem thm:anls-mean-value (狄利克雷多项式的平均值)
对所有复数$a_1, \dots, a_N$，所有实数$T_0$和所有$T > 0$，我们有
$$ \Big| \int_{T_0}^{T_0 + T} \Big| \sum_{n \le N} a_n n^{-it} \Big|^2 dt - T \sum_{n \le N} |a_n|^2 \Big| \le 4\pi \sum_{n \le N} (n + 1) |a_n|^2 . $$ {#eq:anls-mean-value}
所以这个积分等于$\sum_{n \le N} |a_n|^2 (T + O(n))$再加上一个绝对常数。
:::

::: proof
展开乘法。含有$m = n$的项得到$T \sum |a_n|^2$。对于$m \ne n$，$a_m \overline{a_n} \, e^{-it(\log m - \log n)}$的积分是
$$ i \, \frac{a_m \overline{a_n} \, e^{-iT_1(\log m - \log n)} - a_m \overline{a_n} \, e^{-iT_0(\log m - \log n)}}{\log m - \log n} , \qquad T_1 = T_0 + T . $$
这些项的和是两个形式之差，如@thm:anls-hilbert中那样，其中$\lambda_n = \log n$，系数为$a_n n^{-iT_1}$和$a_n n^{-iT_0}$。当$m > n$时有$\log m - \log n \ge \log(1 + \frac1n) \ge \frac1{n + 1}$。因此可以取$\delta_n = \frac1{n + 1}$。由第2部分可知，每个形式至多为$2\pi \sum (n + 1)|a_n|^2$。
:::

## ζ在临界线上的均方值

第二章求出了当$\sigma > \frac12$时$|\zeta(\sigma + it)|^2$的平均值。在直线$\sigma = \frac12$上，和$\sum \frac1n$发散，且平均值不断增大。

::: theorem thm:anls-zeta-mean-square (临界线上的均方)
对于$T \ge 2$，有$\int_0^T |\zeta(\frac12 + it)|^2 \, dt = T \log T + O(T)$，其中 O 常数是绝对常数。
:::

::: proof
设 $T \ge 1$ 和 $T \le t \le 2T$。由 @lem:anzf-approximation 结合 $x = T$，
$$ \zeta(\tfrac12 + it) = D(t) + E(t) , \quad D(t) = \sum_{n \le T} n^{-1/2 - it} , \quad E(t) = \frac{T^{1/2 - it}}{-\frac12 + it} + O(T^{-1/2}) . $$
由于$|{-\frac12} + it| \ge T$，我们在整个区间上得到$E(t) = O(T^{-1/2})$。由@thm:anls-mean-value和@prop:ands-basic-sums，
$$ \int_T^{2T} |D(t)|^2 \, dt = \sum_{n \le T} \frac1n (T + O(n)) = T \log T + O(T) . $$
也 $\int_T^{2T} |E|^2 = O(1)$。由柯西-施瓦茨不等式可知交叉项为 $O((T \log 2T)^{1/2}) = O(T)$。所以
$$ \int_T^{2T} |\zeta(\tfrac12 + it)|^2 \, dt = T \log T + O(T) \quad\text{for } T \ge 1 . $$ {#eq:anls-dyadic}
现在设$T \ge 2$，并设$J$是满足$1 \le 2^{-J} T < 2$的整数。我们对$2^{-1}T, 2^{-2}T, \dots, 2^{-J}T$使用@eq:anls-dyadic。在$[2^{-J}T, T]$上的积分是
$$ \sum_{j = 1}^J \big(2^{-j} T (\log T - j \log 2) + O(2^{-j} T)\big) = T \log T + O(T) , $$
因为 $\sum_{j \le J} 2^{-j} = 1 - 2^{-J}$与$2^{-J} T < 2$，且$\sum j 2^{-j}$收敛。$[0, T]$其余部分的积分有界。
:::

| $T$ | $\int_0^T \lvert \zeta(\frac12 + it) \rvert^2 \, dt$ | $T \log T$ | $T (\log \frac T{2\pi} + 2\gamma - 1)$ |
| --- | --- | --- | --- |
| 100 | 295.6 | 460.5 | 292.2 |
| 500 | 2276.4 | 3107.3 | 2265.6 |
| 1000 | 5212.5 | 6907.8 | 5224.3 |

误差$O(T)$是可见的。最后一列是渐近公式中的下一项。我们引自[@titchmarsh1986，第7章]。@fig:anls-mean-square展示了两者。

::: figure fig:anls-mean-square {fig=t3-anls-mean-square width=0.85}
实线：从 0 到$T$对$|\zeta(\frac12 + it)|^2$的积分。虚线：主项$T \log T$。点线：主项加下一项，即$T(\log \frac T{2\pi} + 2\gamma - 1)$。实线与点线几乎重合。
:::

::: check chk:anls-dirichlet-polynomials
1. 多项式长度$N$取何值时，@thm:anls-mean-value给出$a_n = 1$的渐近公式？
2. 为何在@thm:anls-zeta-mean-square的证明中不取$x = T$在整个区间$[0, T]$上？
:::
