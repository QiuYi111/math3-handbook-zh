---
title: 阿克拉-巴齐定理
---

第二章中“中位数的中位数”（@alg:srt-select）大约调用$n/5$个键，最多调用约$7n/10$个键。其代价满足$T(n) = T(n/5) + T(7n/10) + n$，忽略舍入误差。两部分大小不同，因此无法应用主定理。递归树的各级不再具有相同规模的节点，且叶节点位于不同的深度。M. Akra 和 L. Bazzi 于1998年发现了一种适用于此类递推关系的公式[@akra1998]。

## 递推关系式

对实变量$x \ge 1$的函数，定理最为简单，此时大小$b_i x$无需取整。

::: definition def:dac-akra-bazzi-recurrence (阿克拉-巴齐递推关系)
设$k \ge 1$，设$a_1, \dots, a_k > 0$和$0 < b_1, \dots, b_k < 1$为常数，且设$x_0 \ge 1/b_i$对每个$i$成立。设$g$是将$[1, \infty)$映射到$[0, \infty)$的函数，且在每个区间$[1, x]$上具有黎曼积分。定义在$[1, \infty)$上的函数$T$满足阿克拉-巴齐递推关系，当$T$在$[1, x_0]$上位于两个正常数之间时成立。
$$
T(x) = \sum_{i=1}^{k} a_i T(b_i x) + g(x) \qquad \text{for } x > x_0 .
$$
:::

::: lean def:dac-akra-bazzi-recurrence
:::

条件$x_0 \ge 1/b_i$使$b_i x \ge 1$对$x > x_0$成立，因此递推仅使用$T$在$[1, \infty)$上的值。函数$g$不能变化过快，具体含义如下。

::: definition def:dac-polynomial-growth (多项式增长)
一个从$[1, \infty)$到$[0, \infty)$的函数$g$具有多项式增长，如果对每个$b$满足$0 < b < 1$，存在常数$c_1, c_2 > 0$和$x_1 \ge 1/b$，使得
$$
c_1 g(x) \le g(u) \le c_2 g(x) \qquad \text{whenever } x \ge x_1 \text{ and } bx \le u \le x .
$$
:::

::: lean def:dac-polynomial-growth
:::

每个函数$x^c (\log x)^d$具有$c \ge 0$和$d \ge 0$，其增长为多项式，正常数也是如此。函数$2^x$则不然，因为$2^{x/2}/2^x = 2^{-x/2}$趋于0。

## 指数

函数 $\varphi(p) = \sum_i a_i b_i^p$ 是连续且严格递减的，因为每个 $b_i < 1$。当 $p \to -\infty$ 时，它趋近于 $\infty$；当 $p \to \infty$ 时，它趋近于 0。因此，存在唯一的实数 $p$ 满足 $\varphi(p) = 1$。@fig:dac-akra-bazzi 展示了三个递推关系的 $\varphi$。

::: figure fig:dac-akra-bazzi {fig=d12-dac-akra-bazzi width=0.75}
三个递推关系的函数$\varphi(p) = \sum_i a_i b_i^p$以及直线$\varphi = 1$。每条曲线均呈下降趋势，并在递推关系的指数处与该直线相交：$p \approx 0.840$对应$T(n/5) + T(7n/10)$，$p = 1$对应$T(n/3) + T(2n/3)$，$p = \log_2 3$对应$3T(n/2)$。
:::

对于其中一部分，$a b^p = 1$给出$p = \log_{1/b} a$，即主定理中叶节点的指数。一般而言，$x^p$是递归树中叶节点的加权计数，而下面的积分则累加了所有层级的运算工作$g$。

::: theorem thm:dac-akra-bazzi (阿克拉-巴齐定理) {lean="none: Mathlib has the Akra-Bazzi theorem only for recurrences on the natural numbers, with a sum in place of the integral"}
设$T$满足阿克拉-巴齐递推关系（@def:dac-akra-bazzi-recurrence），其函数$g$具有多项式增长（@def:dac-polynomial-growth），且设$p$为满足$\sum_i a_i b_i^p = 1$的实数。则
$$
T(x) = \Theta\Bigl( x^p \Bigl( 1 + \int_1^x \frac{g(u)}{u^{p+1}} \, du \Bigr) \Bigr) .
$$
:::

此命题是**阿克拉-巴齐定理**[@akra1998]。此处的多项式增长形式见于[@cormen2022]第4.7节。

::: proof
写出$I(x) = \int_1^x g(u) u^{-p-1} \, du$和$F(x) = x^p (1 + I(x))$。第一步对递推式中$F$的缺陷进行估计。令$x > x_0$。则有$b_i x \ge 1$和$I(b_i x) = I(x) - J_i(x)$，其中$J_i(x) = \int_{b_i x}^x g(u) u^{-p-1} \, du$。借助$\sum_i a_i b_i^p = 1$，
$$
\sum_{i=1}^{k} a_i F(b_i x) = x^p \sum_{i=1}^{k} a_i b_i^p \bigl( 1 + I(x) - J_i(x) \bigr) = F(x) - E(x) ,
$$
其中$E(x) = x^p \sum_i a_i b_i^p J_i(x)$。设$b = \min_i b_i$，并在@def:dac-polynomial-growth中取$c_1, c_2$和$x_1$作为此$b$的常数。我们可以假设$x_0 \ge x_1$。更大的$x_0$仍满足假设，因为$g$在有界区间上有界，从而递推保证$T$在$[1, x_1]$上始终介于两个正常数之间。对于$u$∈$[b_i x, x]$，有$c_1 g(x) \le g(u) \le c_2 g(x)$，且$u^{-p-1}$介于$x^{-p-1}$与$(b_i x)^{-p-1}$之间。该区间的长度为$(1 - b_i)x$。所以$J_i(x)$介于两个正常数倍的$g(x)/x^p$之间，并且存在常数$0 < d_1 \le d_2$，使得
$$
d_1 g(x) \le E(x) \le d_2 g(x) \qquad \text{for } x > x_0 .
$$

现在将$[1, \infty)$划分为区间$[1, x_0]$、$(x_0, x_0/\beta]$、$(x_0/\beta, x_0/\beta^2]$等等，其中$\beta = \max_i b_i$成立。对于$x$所在的这些区间（除第一个外），每个$b_i x \le \beta x$都位于更早的区间内。因此，我们可以对这些区间进行归纳，证明$c F(x) \le T(x) \le C F(x)$对所有$x \ge 1$成立。在$[1, x_0]$上，$T$介于两个正常数之间，而$F$也是如此，因为$1 \le 1 + I(x) \le 1 + I(x_0)$。所以当$c > 0$足够小且$C$足够大时，这些界限在$[1, x_0]$上成立。我们还取$c \le 1/d_2$和$C \ge 1/d_1$。对于$x > x_0$，归纳法给出
$$
T(x) \le C \sum_{i=1}^{k} a_i F(b_i x) + g(x) = C F(x) - C E(x) + g(x) \le C F(x) - (C d_1 - 1) g(x) \le C F(x) ,
$$
同样地 $T(x) \ge c F(x) + (1 - c d_2) g(x) \ge c F(x)$。
:::

## 向下取整、向上取整与微小变化

一个算法在整数大小上递归调用，例如$\lfloor n/5 \rfloor$和$\lceil 7n/10 \rceil + 6$。该定理仍适用于定义在整数上的函数$T$。
$$
T(n) = \sum_{i=1}^{k} a_i T(b_i n + h_i(n)) + g(n) ,
$$
其中$b_i n + h_i(n)$是小于$n$的整数，且变化$h_i(n)$很小。允许取整和向上取整，即$|h_i(n)| \le 1$[@cormen2022，第4.7节]。Lean库证明了该定理，其中变化$h_i(n)$的增长速度比$n/(\log n)^2$慢，因此也适用于常数倍大小的变化。它用求和代替积分，正如本章末的Lean部分所示。证明沿用上面的思路，但对变化处理得更仔细。实际应用时，我们先不取整地求解递推式，再把结果用于取整后的情形。

::: check chk:dac-akra-bazzi
1. 求 $p$ 对 $T(x) = 4T(x/2) + x$ 的导数，以及对 $T(x) = T(x/2) + T(x/2) + 1$ 的导数。
2. $g(x) = x^2 \log x$是否有多项式增长？$g(x) = x^{\log x}$呢？
3. 对于$T(x) = T(x/2) + T(x/3) + T(x/6) + x$，$p$比1大还是比1小？
:::
