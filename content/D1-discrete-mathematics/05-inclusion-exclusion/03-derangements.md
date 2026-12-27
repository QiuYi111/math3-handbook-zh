---
title: 错位排列
---

在一次聚会上，$n$位客人把帽子放在门口。结束时，帽子按随机顺序归还。在$n!$种归还顺序中，有多少种没有人拿回自己的帽子？这个问题由 P. R. de Montmort 和 N. Bernoulli 在 18 世纪初提出并解答，是包含-排除原理的第一个重大成功。

## 无不动点的排列

给客人和他们的帽子编号为$1, \dots, n$。帽子的归还方式就是$[n]$的一个置换$\sigma$：客人$i$拿到帽子$\sigma(i)$。当$\sigma(i) = i$时，客人$i$拿到自己的帽子。

::: definition def:derangement (错位排列)
设$\sigma$是有限集$A$的一个排列。$\sigma$的不动点是满足$\sigma(a) = a$的元素$a \in A$。$A$的一个**错排**是没有不动点的$A$的排列。我们用$D_n$表示$[n]$的错排个数。
:::

::: lean def:derangement
:::

当$n \ge 1$时，$[n]$的恒等排列不是错排，因为每个元素都是不动点。$[4]$的排列$\sigma$满足$\sigma(1), \sigma(2), \sigma(3), \sigma(4) = 2, 1, 4, 3$，是一个错排，我们像第 2 章那样把它写成单词 2143。单词 2134 不是错排，因为$\sigma(3) = 3$。$\varnothing$的唯一排列是空函数，它没有不动点，所以$D_0 = 1$。另外，$D_1 = 0$、$D_2 = 1$（单词 21）和$D_3 = 2$（单词 231 和 312）。@fig:ie-hats列出了$[4]$的错排。

::: figure fig:ie-hats {fig=d1-derangements-hats width=0.85}
$[4]$的九个错排。每一幅图中，一条线把上方的客人$i$连到下方他拿到的帽子$\sigma(i)$，没有一条线竖直向下。各图下方的单词按字典序排列。
:::

## 计数

::: theorem thm:derangement-count (错排的计数)
对于每一个$n \ge 0$，
$$ D_n = n! \sum_{k=0}^{n} \frac{(-1)^k}{k!} = n! \left( 1 - \frac{1}{1!} + \frac{1}{2!} - \frac{1}{3!} + \dots + \frac{(-1)^n}{n!} \right) . $$ {#eq:ie-derangements}
:::

::: proof
设$U$为$[n]$的排列的集合，对$i \in [n]$设$A_i$为满足$\sigma(i) = i$的排列的集合。错排是不属于任何$A_i$的排列。对$J \subseteq [n]$，排列属于$A_J$当且仅当它保持$J$的每个元素不动。这样的排列等同于其余$n - \lvert J \rvert$个元素的排列，因为它必须把$[n] \setminus J$映到自身。所以由@thm:count-permutations，$\lvert A_J \rvert = (n - \lvert J \rvert)!$，这仅依赖于$\lvert J \rvert$。由@cor:ie-symmetric，
$$ D_n = \sum_{k=0}^{n} (-1)^k \binom{n}{k} (n - k)! = \sum_{k=0}^{n} (-1)^k \frac{n!}{k!} . $$
:::

::: lean thm:derangement-count
:::

对于$n = 4$，公式给出$24 - 24 + 12 - 4 + 1 = 9$，与@fig:ie-hats一致。前几项数值如下所示。

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $D_n$ | 1 | 0 | 1 | 2 | 9 | 44 | 265 | 1854 | 14833 |

该公式也提供了一种快速从一个值过渡到下一个值的方法。

::: proposition prop:ie-derangement-step (第一个递推关系)
对于$n \ge 1$，$D_n = n D_{n-1} + (-1)^n$。
:::

::: proof
由@eq:ie-derangements，$D_n$是$(-1)^k n!/k!$对$k = 0, \dots, n$的求和。满足$k \le n - 1$的项是$D_{n-1}$中各$n$倍，因为$n!/k! = n \cdot (n-1)!/k!$。最后一项是$(-1)^n n!/n! = (-1)^n$。
:::

::: lean prop:ie-derangement-step
:::

所以 $D_5 = 5 \cdot 9 - 1 = 44$ 和 $D_6 = 6 \cdot 44 + 1 = 265$。@exr:ie-derangement-recurrence 通过计数证明了第二个递推关系，而不使用公式，第七章则用生成函数再次得到该公式。

::: example ex:ie-fixed-points (恰好 $k$ 个不动点)
$[n]$有多少个排列恰好有$k$个不动点？从$\binom{n}{k}$种方式中选择不动点集合$K$。该排列随后必须移动$[n] \setminus K$的每个元素，并且它把这个集合映到自身，所以它是$n - k$元集合的错排。由乘法原理，这样的排列有$\binom{n}{k} D_{n-k}$个。对$n = 4$，$k = 0, 1, 2, 3, 4$对应的个数依次是$9$、$4 \cdot 2 = 8$、$6 \cdot 1 = 6$、$4 \cdot 0 = 0$和$1$。它们加起来等于$24 = 4!$，这是必然的，并且没有排列恰好有$n - 1$个不动点。
:::

`examples/D1/sieve`的测试由@prop:ie-derangement-step计算$D_n$，并与$n \le 9$的所有排列数比较。同一个包中的示例打印

```text
[0 1 2 9 44 265 1854 14833 133496 1334961]
```

对于$D_1, \dots, D_{10}$。

::: check chk:ie-derangements
1. 用单词列出$[3]$的错排。
2. 从表中计算$D_7$，并用@prop:ie-derangement-step计算。
3. $[5]$有多少个排列恰好有两个不动点？
:::

## 比例 $1/e$ {#sec:ie-derangement-limit link=N1}

本部分用到数$e$和 N1 中的指数函数，本章后面的内容都不依赖它。用@eq:ie-derangements除以$n!$：
$$ \frac{D_n}{n!} = \sum_{k=0}^{n} \frac{(-1)^k}{k!} . $$
右边是$\exp(-1) = 1/e$的级数的一个部分和（N1 中的@prop:elem-exp-one和@thm:exp-add）。如果帽子以随机顺序归还，且所有顺序等可能，那么$D_n / n!$就是没人拿回自己帽子的概率，它趋于$1/e \approx 0.3679$。

::: proposition prop:ie-derangement-limit (错排与 $1/e$)
对于每一个$n \ge 1$，
$$ \left\lvert \frac{D_n}{n!} - \frac{1}{e} \right\rvert \le \frac{1}{(n+1)!} , $$
$D_n$是最接近$n!/e$的整数。
:::

::: proof
级数$\sum_k (-1)^k / k!$是交错级数，其各项$1/k!$递减趋于 0。由交错级数判别法（N1 的@thm:alternating-series-test），其和$1/e$与前$k = n$项的部分和之差至多是下一项$1/(n+1)!$。乘以$n!$得到$\lvert D_n - n!/e \rvert \le 1/(n+1)$，当$n \ge 2$时它小于$1/2$。对于$n = 1$，有$D_1 = 0$和$1/e < 1/2$。所以没有其他整数像$D_n$那样接近$n!/e$。
:::

::: lean prop:ie-derangement-limit
:::

@fig:ie-ratio展示了比例稳定下来的速度。即使只有 6 位客人，没人拿到自己帽子的概率也已经是$265/720 = 0.3681$；有 100 位客人时，这个概率相同，精确到一百多位小数。答案几乎不依赖于客人的数量，多数人第一次遇到时都会感到惊讶。

::: figure fig:ie-ratio {fig=d1-derangement-ratio width=0.8}
$D_n / n!$对$n = 1, \dots, 10$的图，以及$1/e$处的虚线。这些比例在虚线上下交替，距离至多为$1/(n+1)!$。
:::
