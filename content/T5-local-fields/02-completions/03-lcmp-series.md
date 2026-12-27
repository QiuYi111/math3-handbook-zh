---
title: 级数
---

## 收敛

在$\mathbb{R}$中，项$\frac1n$趋于0，而和$\sum \frac1n$是无穷大。在带有非阿基米德绝对值的完备域中，这种情况不会发生。T2已证明了$\mathbb{Q}_p$的情形（@lem:padl-terms）。一般证明与此相同，我们再加一条关于项的顺序的陈述。

::: proposition prop:lcmp-series (项趋于0的级数)
设$K$是完备的，带有非阿基米德绝对值，并设$a_0, a_1, a_2, \ldots \in K$。

1. 级数$\sum a_n$收敛，当且仅当$a_n \to 0$。此时$\lvert \sum a_n \rvert \leq \max_n \lvert a_n \rvert$，并且当恰有一项的绝对值最大时取等号。
2. 若级数收敛，且$n \mapsto \sigma(n)$是索引的双射，则$\sum a_{\sigma(n)}$收敛于相同的和。
:::

::: proof
1. 设$s_n = a_0 + \cdots + a_n$。若$s_n \to s$，则$a_n = s_n - s_{n - 1} \to 0$。反过来，设$a_n \to 0$和$\varepsilon > 0$，并对所有$i > N$令$\lvert a_i \rvert \leq \varepsilon$。对于$m > n \geq N$，
$$ \lvert s_m - s_n \rvert = \lvert a_{n + 1} + \cdots + a_m \rvert \leq \max_{n < i \leq m} \lvert a_i \rvert \leq \varepsilon . $$ {#eq:lcmp-cauchy}
因此部分和构成柯西序列，并且收敛。设$M = \max_n \lvert a_n \rvert$，它存在是因为$a_n \to 0$。所有部分和都满足$\lvert s_n \rvert \leq M$，极限也满足。如果恰有一项$a_j$满足$\lvert a_j \rvert = M$，那么其余各项之和的绝对值小于$M$，因为其余项的最大值小于$M$。于是由@eq:padl-isosceles得$\lvert s \rvert = M$。

2. 设$\varepsilon$和$N$如第1部分，设$s$为和。由@eq:lcmp-cauchy，$\lvert s - s_N \rvert \leq \varepsilon$。当$n$足够大时，下标$\sigma(0), \ldots, \sigma(n)$包含$0, \ldots, N$的全部。其中其余各项满足$\lvert a_i \rvert \leq \varepsilon$。因此$a_{\sigma(0)} + \cdots + a_{\sigma(n)}$与$s_N$的差至多为$\varepsilon$，与$s$的差至多为$\varepsilon$。
:::

::: lean prop:lcmp-series
:::

如果$K$不完备，各项趋于0的级数在$\hat K$中有和，而这个和可能不在$K$中。

::: example ex:lcmp-geometric (几何级数)
设 $\lvert x \rvert < 1$。则 $(1 - x)(1 + x + \cdots + x^n) = 1 - x^{n + 1} \to 1$，所以
$$ \sum_{n \geq 0} x^n = \frac{1}{1 - x} . $$ {#eq:lcmp-geometric}
在$\mathbb{Q}_3$中，取$x = -3$时，部分和是$1, -2, 7, -20, 61, \ldots$，总和是$\frac14$。@fig:lcmp-series展示了它们。我们有$\frac14 - s_n = \frac{(-3)^{n + 1}}{4}$，所以每个新项都把部分和移到半径缩小为三分之一的圆盘内。在$\mathbb{R}$中，许多小步可以累加成一个大步。这里，大小至多为$r$的步之和仍在半径为$r$的圆盘内。
:::

::: figure fig:lcmp-series {fig=t5-lcmp-series width=0.95}
$\sum (-3)^n$在$\mathbb{Z}_3$中的部分和为$s_0 = 1$、$s_1 = -2$、$s_2 = 7$、$s_3 = -20$。每根条形都是一个圆盘，被切割成下一个半径的三个圆盘。第$n$行中阴影圆盘的中心是$\frac14$，半径为$3^{-n - 1}$。从$s_n$开始的所有部分和都位于其中。
:::

::: example ex:lcmp-diverge (不趋于0的项)
在$\mathbb{Q}_3$中，项$\frac1n$有$\lvert \frac1n \rvert \geq 1$，因此$\sum \frac1n$在那里也发散。在$\mathbb{F}_3((t))$中，@sec:lcmp-laurent域内，同一公式无意义，因为$3 = 0$。级数$\sum 2^n$在$\mathbb{Q}_2$内收敛，和为$\frac{1}{1 - 2} = -1$。在$\mathbb{Q}_3$中它发散，因为对所有$n$都有$\lvert 2^n \rvert = 1$。
:::

## 双重级数与乘积

我们常常遇到带两个下标的项$b_{ij}$，并希望按行或按列相加。为此，仅仅每行和每列趋于0是不够的。

::: lemma lem:lcmp-double-series (双重级数)
设$K$是完备的，带有非阿基米德绝对值。对$i, j \geq 0$，令$b_{ij} \in K$，并假设对每个$\varepsilon > 0$，只有有限对$(i, j)$满足$\lvert b_{ij} \rvert > \varepsilon$。则对每个$i$，级数$\sum_j b_{ij}$收敛；对每个$j$，级数$\sum_i b_{ij}$收敛；这些和构成的级数也收敛，且
$$ \sum_i \Bigl( \sum_j b_{ij} \Bigr) = \sum_j \Bigl( \sum_i b_{ij} \Bigr) . $$ {#eq:lcmp-double}
两边都是把所有$b_{ij}$按任意顺序作为一个级数求和的结果。
:::

::: proof
对于固定的$i$，有$b_{ij} \to 0$成立于$j \to \infty$，因此$r_i = \sum_j b_{ij}$存在。将所有数对按顺序排列成一个序列。由假设可知各项趋于0，因此该级数的和为$s$。只需证明$\sum_i r_i = s$，因为列的证明过程相同。

令$\varepsilon > 0$，并选取$N$，使得所有满足$\lvert b_{ij} \rvert > \varepsilon$的数对都有$i, j \leq N$。令$S = \sum_{i, j \leq N} b_{ij}$，这是一个有限和。级数的其余各项的绝对值至多为$\varepsilon$，所以$\lvert s - S \rvert \leq \varepsilon$。对于$n \geq N$，和$r_0 + \cdots + r_n$与$S$之差是$n + 1$个收敛级数之和，每个级数各项的绝对值至多为$\varepsilon$。所以$\lvert r_0 + \cdots + r_n - S \rvert \leq \varepsilon$，且$\lvert r_0 + \cdots + r_n - s \rvert \leq \varepsilon$。
:::

::: lean lem:lcmp-double-series
:::

::: pitfall pit:lcmp-rows (趋于 0 的行与列)
设 $b_{ii} = 1$，$b_{i, i + 1} = -1$，且其他所有 $b_{ij} = 0$。每一行和每一列至多有两个非零项。所有行和均为 0，所以它们的总和为 0。第一列的和为 1，其他各列的和均为 0，所以它们的总和为 1。@lem:lcmp-double-series的假设不成立，因为有无穷多个项的绝对值为 1。
:::

::: corollary cor:lcmp-product (两个级数的乘积)
设 $K$ 如引理所述，并设 $a_n \to 0$ 和 $b_n \to 0$。则
$$ \Bigl( \sum_i a_i \Bigr) \Bigl( \sum_j b_j \Bigr) = \sum_{n \geq 0} \; \sum_{i + j = n} a_ib_j . $$ {#eq:lcmp-cauchy-product}
:::

::: proof
设 $M$ 是所有 $\lvert a_i \rvert$ 和 $\lvert b_j \rvert$ 的公共上界。若 $\lvert a_ib_j \rvert > \varepsilon$，则 $\lvert a_i \rvert > \frac{\varepsilon}{M}$ 且 $\lvert b_j \rvert > \frac{\varepsilon}{M}$（当 $M = 0$ 时无需证明）。这样的对只有有限多。由引理，按行求和（即左边）所得的和等于任意顺序求和所得的和。右边各项按 $i + j$ 的顺序排列。
:::

::: lean cor:lcmp-product
:::

对于实数级数，两个因子收敛不足以使最后一个公式成立。这里则足够。在 @sec:lcmp-opening 中我们用了这一点却未加说明：$c_n$ 中的和是 @fig:lcmp-opening 的内层和，也就是 @eq:lcmp-cauchy-product 的内层和。

::: check chk:lcmp-series
1. 求 $1 + 5 + 25 + \cdots$ 在 $\mathbb{Q}_5$ 中的和及其前四位数字。
2. 设 $a_n \to 0$ 在 $\mathbb{Q}_3$ 中，且 $\lvert a_0 \rvert = \lvert a_1 \rvert = 1$，当 $\lvert a_n \rvert < 1$ 时 $n \geq 2$。这个和的绝对值能是 $\frac13$ 吗？
3. 证明：在带有非阿基米德绝对值的完备域中，当 $\lvert x \rvert < 1$ 时，$\sum_{n \geq 1} nx^{n - 1} = \frac{1}{(1 - x)^2}$。
:::
