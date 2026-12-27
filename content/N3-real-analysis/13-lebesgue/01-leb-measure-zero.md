---
title: 测度为零的集合
---

有限点集可以用总长度任意小的区间覆盖。某些无限点集也可以做到这一点，只要让区间足够短且迅速变短。本节为这类集合赋予一个名称，并证明正长度的区间不属于此类集合。

## 总长度较小的覆盖

我们用 $|I| = d - c$ 表示区间 $I$ 的长度，其端点为 $c < d$。

::: definition def:leb-measure-zero (零测集)
一个集合$A \subseteq \mathbb{R}$具有**零测度**，如果对于每一个$\varepsilon > 0$，都存在一组开区间$I_1, I_2, \dots$，使得
$$ A \subseteq \bigcup_{k \ge 1} I_k \qquad \text{and} \qquad \sum_{k \ge 1} |I_k| < \varepsilon . $$
:::

::: lean def:leb-measure-zero
:::

区间列表可以是有限的，也可以是无限的。测度为零的集合的子集仍具有测度为零，因为相同的区间可以覆盖它。单个点$c$的测度为零：区间$(c - \varepsilon/3, c + \varepsilon/3)$可以覆盖它。闭区间或半开区间会给出相同的概念（@exr:leb-interval-kinds）。

::: proposition prop:leb-countable-union (可数并集)
如果每个集合$A_1, A_2, \dots$的测度为零，那么它们的并集$A = \bigcup_n A_n$的测度也为零。特别地，每一个可数集的测度都为零。
:::

::: proof
设 $\varepsilon > 0$。对每个 $n$，选取开区间 $I_{n, 1}, I_{n, 2}, \dots$，使其覆盖 $A_n$，且总长度小于 $\varepsilon / 2^{n}$。这些区间共同构成一个可数族，因为 $\mathbb{N} \times \mathbb{N}$是可数的。它们覆盖 $A$，且所有区间的长度之和小于 $\sum_n \varepsilon / 2^n = \varepsilon$。可数集是可数个点的并集，每个点的测度为零。
:::

::: lean prop:leb-countable-union
:::

有理数测度为零，尽管它们在$\mathbb{R}$中是稠密的。这是@fig:leb-opening的覆盖。不可数集也可以有测度为零。

::: example ex:leb-cantor-null (康托集)
康托集$C$是集合$C_n$的交集，其中$C_n$是$2^n$个长度为$3^{-n}$的闭区间的并（@def:cpt-cantor-set）。所以$C \subseteq C_n$，且$C_n$的总长度为$(2/3)^n$。把$2^n$个区间各扩大为一个长度为其两倍的开区间。这样覆盖了$C$，总长度为$2 (2/3)^n$，当$n$较大时小于$\varepsilon$。所以$C$的测度为零，但它是不可数的（@thm:cpt-cantor-set）。
:::

## 区间不具有零测度。

上面的封面使用可数多个区间。对于区间$[a, b]$，紧致性将每个开区间覆盖化为有限个开区间的覆盖，而有限覆盖无法被缩短。

::: theorem thm:leb-interval-not-null (区间的覆盖)
设 $a < b$。若开区间 $I_1, I_2, \dots$ 覆盖 $[a, b]$，则 $\sum_k |I_k| \ge b - a$。特别地，$[a, b]$ 不具有测度零。
:::

::: proof
由海涅–博雷尔定理（@thm:cpt-heine-borel），区间$[a, b]$是紧致的，因此$I_k$中有限多个区间即可覆盖它。只需对这些区间证明不等式。我们对$m$归纳，证明：覆盖$[a, b]$的$m$个开区间，总长度至少为$b - a$。当$m = 1$时，区间$(c, d)$包含$[a, b]$，所以$d - c > b - a$。

设$m \ge 2$。覆盖中某个区间$(c, d)$包含$a$，因此$c < a < d$。若$d > b$，该区间的长度大于$b - a$。否则$a < d \le b$，而$[d, b]$中的点不在$(c, d)$内。于是其余$m - 1$个区间覆盖$[d, b]$。由归纳法，它们的长度之和至少为$b - d$。总长度至少为$(d - c) + (b - d) > b - a$。

如果$[a, b]$的测度为零，就存在总长度小于$b - a$的覆盖。该不等式排除了这种情况。
:::

::: lean thm:leb-interval-not-null
:::

测度为零的集合不含任何正长度的区间，因此没有内点。逆命题不成立：$[0, 1]$中的无理数集没有内点，但它的测度并不为零。如果它测度为零，那么它与$[0, 1]$中有理数的并集也测度为零，而这个并集是$[0, 1]$。

该证明需要紧性。$[0, 1]$中的有理数可以用可数个总长度很小的区间覆盖；但用有限个区间就做不到：有限个闭区间的并是闭集，所以若它包含$[0, 1]$中的有理数，就必包含$[0, 1]$。

::: check chk:leb-measure-zero
1. 用有限个区间覆盖集合$\{1, \frac12, \frac13, \dots\}$，使这些区间的总长度小于$\varepsilon$。
2. 证明$\mathbb{Z}$和集合 {$\sqrt{q}$: $q > 0$为有理数} 的测度为零。
3. 证明：集合$A$的测度为零，当且仅当对每个$n$，$A \cap [-n, n]$的测度都为零。
:::
