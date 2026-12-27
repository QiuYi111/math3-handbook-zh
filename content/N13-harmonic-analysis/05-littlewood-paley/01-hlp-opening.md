---
title: 八度中的频率
---

两个三角和式有$N$项，系数相同但频率不同：
$$ f_N = \sum_{j=1}^N e_{2^j} , \qquad g_N = \sum_{j=1}^N e_j . $$ {#eq:hlp-two-sums}
兰兰和本在$L^2(\mathbb{T})$中的范数都是$\sqrt N$。他们在$L^4(\mathbb{T})$中有多大？

设 $f = \sum_j e_{k_j}$ 由不同的整数 $k_j$ 构成。函数 $f^2$ 在 $e_m$ 处的系数为 $r(m)$，其中 $r(m)$ 是满足 $k_i + k_j = m$ 的数对 $(i, j)$ 的个数。因此，$f^2$ 的帕塞瓦尔公式给出
$$ \lVert f \rVert_4^4 = \lVert f^2 \rVert_2^2 = \sum_m r(m)^2 , $$ {#eq:hlp-count}
这就是方程$k_i + k_j = k_{i'} + k_{j'}$的解的个数。

::: example ex:hlp-opening (四次方通过计数得出)
对于$f_N$，和$2^i + 2^j$决定了集合$\{i, j\}$，因为一个数只有一个二进制展开，而$2^i + 2^i = 2^{i+1}$是单一幂次。所以$r(m) = 2$对应于$\frac12 N(N - 1)$的和与$i \ne j$，以及$r(m) = 1$对应于$N$的和与$i = j$。因此
$$ \frac{\lVert f_N \rVert_4^4}{\lVert f_N \rVert_2^4} = \frac{4 \cdot \frac12 N(N - 1) + N}{N^2} = 2 - \frac1N . $$ {#eq:hlp-ratio}
对于$g_N$，数字$r(m)$对应$m = 2, \dots, 2N$是$1, 2, \dots, N, \dots, 2, 1$。它们的平方和为$\frac{2N^3 + N}{3}$，比值为$\frac13 \big( 2N + \frac1N \big)$。对于$N = 16$，两个比值分别是$1.9375$和$10.6875$。
:::

两个和的值都等于$N$在$x = 0$处。$g_N$的项仅在接近$0$附近方向相同，但在每个短区间（@fig:hlp-opening）内，$|f_N|$的平均大小接近$\sqrt N$。

$2$中的界限在@eq:hlp-ratio中不依赖于$N$。我们为带有随机符号的和找到一个类似的数值。抛一枚公平硬币$N$次，令$\varepsilon_j = 1$或$-1$。$\big( \sum \varepsilon_j \big)^4$的平均值是$\varepsilon_i \varepsilon_j \varepsilon_k \varepsilon_l$的平均值之和。这个平均值是$0$，除非索引成对一致，因此最多剩下$3N^2$项。对于指数函数来说，原因相同：乘积的积分是$0$，除非频率相互抵消，而$2$的幂只有在成对情况下才会抵消。

频率位于不同八度的指数函数几乎像是相互独立的。

::: check chk:hlp-opening
1. 求 $r(m)$ 的值，由 $f = e_1 + e_2 + e_4$ 得到，再从它计算 $\lVert f \rVert_4^4$。
2. 为何频率$1, 2, 3$的计数失败？
3. 证明 $\lVert f_N \rVert_\infty = N$。$\lVert f_N \rVert_\infty$ 是否被 $\lVert f_N \rVert_2$ 有界？
:::
