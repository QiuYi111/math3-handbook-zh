---
title: 集合上的滤子与理想
---

分析中许多命题说，某事对“几乎所有的点”成立。当一个序列的项在所有但有限多个索引处接近$L$时，该序列收敛到$L$。滤子使“几乎全部”变得精确：它是一组被视为“较大”的集合。本节中，$S$是非空集合。

::: definition def:club-filter (滤子)
$S$上的一个**滤子**是满足下面四条性质的族$F \subseteq \mathcal{P}(S)$。

1. $S \in F$.
2. $\emptyset \notin F$.
3. 如果$A \in F$和$A \subseteq B \subseteq S$，那么$B \in F$。
4. 如果$A \in F$和$B \in F$，那么$A \cap B \in F$。
:::

::: lean def:club-filter
:::

把$A \in F$读作“$A$是大的”。于是全集是大的，空集不是；大集合的超集是大的；两个大集合的交集也是大的。由归纳法可知，$F$中有限多个成员的交集属于$F$，因此非空。有些书省略性质2，并把具有性质2的滤子称为*真*滤子。Mathlib 也这样做，如第9.8节所示。

::: definition def:club-principal (主滤子)
设$A$是$S$的非空子集。$A$的**主滤子**是族$\langle A \rangle = \{B \subseteq S : A \subseteq B\}$。如果一个滤子是某个$A$的$\langle A \rangle$，就称它是*主的*；否则称它是*非主的*。
:::

::: lean def:club-principal
:::

族$\langle A \rangle$具有这四个性质。它包含$S$。它不包含$\emptyset$，因为$A \ne \emptyset$。$A$的超集的超集仍包含$A$；并且如果$B \supseteq A$且$C \supseteq A$，则$B \cap C \supseteq A$。$S$上的最小滤子是$\langle S \rangle = \{S\}$。如果$A \subseteq B$，则$\langle B \rangle \subseteq \langle A \rangle$：集合越小，滤子越大。

在有限集上，每个滤子都是主滤子。设$F$是有限集$S$上的滤子，$A$是$F$中所有成员的交集。成员只有有限多个，所以由性质4得$A \in F$，且$A$非空。$F$中每个成员都包含$A$，而$A$的每个超集由性质3都在$F$中。因此$F = \langle A \rangle$。有$n$个点的集合恰好有$2^n - 1$个滤子，每个非空子集对应一个。@fig:club-filter-lattice展示了三点集合上的七个滤子。

::: figure fig:club-filter-lattice {fig=f3-club-filter-lattice width=0.7}
$S = \{a, b, c\}$上的滤子。每个是某个非空$A \subseteq S$的主滤子$\langle A \rangle$。一条线从一个滤子指向更大的滤子。最小的滤子是$\langle S \rangle = \{S\}$。顶部三个彩色的滤子是第9.2节中的超滤子。
:::

无穷集具有非主滤子。

::: definition def:club-frechet (弗雷歇滤子)
设$S$是无限集。$S$上的**弗雷歇滤子**是$S$的余有限子集族：即满足$S \setminus A$为有限集的集合$A \subseteq S$。
:::

::: lean def:club-frechet
:::

弗雷歇滤子是一个滤子。集合$S \setminus S = \emptyset$是有限的，而$S \setminus \emptyset = S$不是。如果$A \subseteq B$，则$S \setminus B \subseteq S \setminus A$。且$S \setminus (A \cap B) = (S \setminus A) \cup (S \setminus B)$是两个有限集合的并集。弗雷歇滤子是非主滤子。假设它为$\langle A \rangle$。对于每个$x \in S$，集合$S \setminus \{x\}$是余有限的，因此$A \subseteq S \setminus \{x\}$。那么$A$没有元素，这是不可能的。

在$\omega$上，弗雷歇滤子给出 F1 和分析中的极限。实数序列$(x_n)$收敛到$L$，当且仅当对每个$\varepsilon > 0$，集合$\{n : |x_n - L| < \varepsilon\}$属于弗雷歇滤子。这就是“除有限多个$n$外”这一说法的另一种形式。

*由族生成的滤子。* 若$S$的子集族$\mathcal{B}$，对$\mathcal{B}$中任意有限多个成员（$k \ge 1$）的交$B_1 \cap \dots \cap B_k$都非空，则称它有*有限交性质*。这时，与$S$一起包含这类交的集合$C \subseteq S$构成一个滤子，称为*由*$\mathcal{B}$*生成的滤子*。由性质3和4，每个包含$\mathcal{B}$的滤子都包含它。例如，$\{a, b, c\}$上的族$\{\{a, b\}, \{b, c\}\}$生成$\langle \{b\} \rangle$。在不可数集$S$上，集合$S \setminus \{x\}$构成的族生成弗雷歇滤子。有可数补集的集合构成更大的滤子，因为两个可数集的并是可数的。

滤子收集大集合。理想收集小集合。

::: definition def:club-ideal (理想)
$S$上的**理想**是满足以下条件的一个族$I \subseteq \mathcal{P}(S)$：$\emptyset \in I$且$S \notin I$；$I$的任一成员的每个子集都属于$I$，$I$的任意两个成员的并集属于$I$。
:::

::: lean def:club-ideal
:::

这两个概念是对偶的。若$F$是$S$上的滤子，则$\{S \setminus A : A \in F\}$是理想，称为$F$的*对偶理想*。理想的四个性质由滤子的性质经德摩根律得到。同一个映射把理想变成滤子，称为它的*对偶滤子*。无限集的有限子集构成弗雷歇滤子的对偶理想。$\langle A \rangle$的对偶理想是$S \setminus A$的子集族。

*有限集上的所有滤子。* 计算机可以通过搜索所有族来找出小集合上的滤子。我们把$S = \{0, 1, \dots, n - 1\}$的子集编码为小于$2^n$的数：当$x \in A$时，$A$的编码的第$x$位为1。于是$A \subseteq B$是检验`a&b == a`，而$A \cap B$的编码是`a&b`。

::: algorithm alg:club-filters (有限集合上的滤子)
1. 一个数 $n \le 4$
2. 对$S = \{0, \dots, n - 1\}$的子集族$F$的每一个：
3. | 若 $S \in F$ 且 $\emptyset \notin F$:
4. | | 若对所有的 $A \in F$ 和 $B \subseteq S$，$A \subseteq B$ 蕴含 $B \in F$，且 $B \in F$ 蕴含 $A \cap B \in F$：
5. | | | 输出 $F$
:::

包`examples/F3/filter`把族编码成一个64位字：当编码为$a$的子集是成员时，第$a$位为1。第3、4行是检验

```go file=examples/F3/filter/filter.go region=filter
full := uint(1)<<n - 1 // the code of the whole set S
if !f.Has(full) || f.Has(0) {
    return false
}
for a := uint(0); a <= full; a++ {
    if !f.Has(a) {
        continue
    }
    for b := uint(0); b <= full; b++ {
        if a&b == a && !f.Has(b) { // a is a subset of b
            return false
        }
        if f.Has(b) && !f.Has(a&b) { // the intersection is missing
            return false
        }
    }
}
return true
```

并遍历所有$2^{2^n}$族：

```go file=examples/F3/filter/filter.go region=filters
var out []Family
m := uint(1) << n // the number of subsets of S
for f := uint64(0); f < uint64(1)<<m; f++ {
    if IsFilter(n, Family(f)) {
        out = append(out, Family(f))
    }
}
return out
```

对$n = 0, 1, 2, 3, 4$，它找到$0, 1, 3, 7$和$15$个滤子，即$2^n - 1$个。检验确认每个都是其成员交集的主滤子，正如上面的论证所证明。当$n = 4$时，搜索检查$65536$个族。当$n = 5$时，大约有$4.3 \times 10^9$个族，上面的论证比任何搜索都快。

::: check chk:club-filters
1. $\omega$的以下子集族中，哪些是滤子？(a) 同时包含$0$和$1$的集合。(b) 无限集。(c) 包含每个偶数的集合。(d) 包含除有限多个以外的所有偶数的集合。
2. 写出由$\{\{a, b\}, \{b, c\}\}$生成的在$\{a, b, c\}$上的滤子，作为一组集合的列表。
3. $\omega_1$的可数子集构成的理想，其对偶滤子是什么？
:::
