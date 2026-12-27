---
title: 最小非二次剩余
---

对于奇素数 $p$，设 $n_p$ 为模 $p$ 的最小正二次非剩余。它是一个素数，且满足 $n_p < \sqrt p + 1$（@prop:qres-least-nonresidue）。它最多可以有多大？

## 表格

如果素数$2, 3, 5, \dots$像独立的硬币一样行为，那么$n_p$是第$k$个素数$p_k$，占所有素数$2^{-k}$的份额$p$。表格列出了小于$10^5$的9591个奇素数。

| $n_p$ | 2 | 3 | 5 | 7 | 11 | 13 | 17 | 19 | 23 | 29 | 31 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 素数$p$ | 4808 | 2408 | 1202 | 602 | 306 | 152 | 65 | 32 | 9 | 6 | 1 |
| $2^{-k} \cdot 9591$ | 4795.5 | 2397.8 | 1198.9 | 599.4 | 299.7 | 149.9 | 74.9 | 37.5 | 18.7 | 9.4 | 4.7 |

$n_p$的平均值是 3.6004。最大值是 31，只在$p = 31\,391$处出现。@fig:anls-nonresidue显示了各项的占比。

::: figure fig:anls-nonresidue {fig=t3-anls-nonresidue width=0.8}
小于$10^5$的奇素数中，具有给定最小非剩余的素数所占的份额（实心点），以及$2^{-k}$的幂（虚线上的圆点）。纵轴为对数刻度。
:::

对固定的$k$，份额$2^{-k}$是一个定理：由二次互反律，该条件可化为关于$p$模$8 p_2 \cdots p_k$的剩余类的条件。猜想对每个$\varepsilon > 0$都有$n_p = O_\varepsilon(p^\varepsilon)$。大筛法表明例外很少，这也是林尼克第一次使用大筛法。

## 为什么大筛法适用

设$p$是满足$n_p > y$的素数。那么所有素因子都不超过$y$的数都是模$p$的剩余，因此它们覆盖了*一半*的剩余类。如果这样的$p$很多，筛法却说这种数很少。可实际上这种数很多。

::: lemma lem:anls-exceptions
设$N \ge 1$和$y \ge 1$为实数。设$B$为满足$n_p > y$的奇素数$p \le N$的个数，设$\Psi$为不超过$n \le N^2$且没有大于$y$的素因子的正整数的个数。则
$$ B \le \frac{2N^2}\Psi . $$ {#eq:anls-exceptions}
:::

::: proof
设$\mathcal Z$为$\Psi$光滑整数的集合。它包含在$(0, N^2]$中。设$p$为$B$个素数之一。则$y < n_p < p$，所以$p$不整除$\mathcal Z$中任何元素。每个元素都是不超过$y$的素数的乘积，而这些都是模$p$的剩余。因此$\mathcal Z$遗漏了剩余类 0 以及$\frac{p - 1}2$个非剩余类。取$\nu(p) = \frac{p + 1}2$时，有$\frac{\nu(p)}{p - \nu(p)} = \frac{p + 1}{p - 1} > 1$。对其他素数取$\nu = 0$。我们使用@thm:anls-sieve，其中$Q = \lfloor N \rfloor$。在$L$中只保留$q$为这$B$个素数之一的情形，于是$L \ge B$。因此$\Psi \cdot B \le N^2 + N^2$。
:::

当$y$是$N$的较小幂时，该引理很强。

## 没有大素因子的数

::: lemma lem:anls-smooth
对于每一个整数$k \ge 2$，都存在一个常数$c_k > 0$，使得对所有实数$x \ge 1$，至少有$c_k x$个正整数$n \le x$的素因子都不超过$x^{1/k}$。
:::

::: proof
设$u = x^{1/k}$，并设$\mathcal P$为满足$u^{1 - 1/k} < p \le u$的素数$p$的集合。由梅滕斯第二公式（@thm:ands-mertens），当$x \to \infty$时，$\frac1p$在$\mathcal P$上的和趋于$-\log(1 - \frac1k) > \frac1k$。因此当$x$大于某个$x_k$时，它至少为$\frac1{2k}$。

从$\mathcal P$中取$k$个素数$q_1, \dots, q_k$（计顺序，允许重复）。它们的乘积至多为$u^k = x$，且大于$u^{k - 1}$。对每个正整数$m \le \frac x{q_1 \cdots q_k}$，数$n = m q_1 \cdots q_k$至多为$x$。这里$m < u$，所以$n$没有大于$u$的素因子。由于当$t \ge 1$时$\lfloor t \rfloor \ge \frac t2$，所有元组$(m, q_1, \dots, q_k)$的个数至少为
$$ \sum_{q_1, \dots, q_k \in \mathcal P} \frac x{2 q_1 \cdots q_k} = \frac x2 \Big( \sum_{p \in \mathcal P} \frac1p \Big)^k \ge \frac x{2(2k)^k} . $$
同一个$n$会出现多少次？一个$n \le u^k$至多有$\frac k{1 - 1/k} \le 2k$个来自$\mathcal P$的素因子（计重数），所以它至多来自$(2k)^k$个元组。当$x \ge x_k$时，这样的$n$至少有$\frac x{2(2k)^{2k}}$个。当$1 \le x < x_k$时，只要$c_k \le \frac1{x_k}$，$n = 1$就够了。
:::

::: theorem thm:anls-linnik (林尼克)
对每个$\varepsilon > 0$，存在常数$C(\varepsilon)$，使得对所有$N \ge 1$，至多有$C(\varepsilon)$个奇素数$p \le N$在不超过$N^\varepsilon$的范围内没有二次非剩余。
:::

::: proof
不妨设$\varepsilon \le 1$。令$k = \lceil \frac2\varepsilon \rceil \ge 2$，$x = N^2$。则$x^{1/k} \le N^\varepsilon$。由@lem:anls-smooth，不超过$N^2$的正整数中至少有$c_k N^2$个没有大于$N^\varepsilon$的素因子。因此把@lem:anls-exceptions用于$y = N^\varepsilon$得到$B \le \frac2{c_k}$。
:::

该定理将$n_p$与$N^\varepsilon$进行比较，而非与$p^\varepsilon$比较。区间$(\sqrt N, N]$修正了这一点：具有$n_p > p^\varepsilon$的$p \le N$的数量在$N \ge 3$上为$O_\varepsilon(\log\log N)$。

::: check chk:anls-nonresidues
1. 求 $n_7$、$n_{23}$ 和 $n_{71}$。
2. 对于哪些 $p$ 成立 $n_p > 3$？给出模 24 的类。
3. 在@lem:anls-exceptions的证明中，哪里用到了$\mathcal Z$遗漏约一半的剩余类，而不只是遗漏一个类？
:::
