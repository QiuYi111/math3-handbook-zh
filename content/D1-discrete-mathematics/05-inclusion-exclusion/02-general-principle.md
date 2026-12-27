---
title: 一般原则
---

四个或更多集合时，第一部分的图示不再有用，但符号的规律依然存在。本节给出任意多个集合的规律，并用一个想法证明它：固定一个元素，计算公式对它计数的次数。

## 定理表述

设$U$为有限集，即全集，设$A_1, \dots, A_n$是$U$的子集。我们把$A_i$看作具有性质$i$的元素组成的集合，而这些性质是我们想避免的。对于下标集$J \subseteq [n]$，令
$$ A_J = \bigcap_{i \in J} A_i , \qquad A_\varnothing = U , $$
为具有$J$中所有性质的元素组成的集合。所以$A_{\{2, 5\}} = A_2 \cap A_5$，而空的性质集合不施加任何条件，因此$A_\varnothing$是$U$的全部。

::: theorem thm:inclusion-exclusion (包含与排除)
设$A_1, \dots, A_n$是有限集$U$的子集。在$U$中，不属于$A_i$中任何一个的元素个数是
$$ \Bigl\lvert U \setminus \bigcup_{i=1}^{n} A_i \Bigr\rvert = \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \, \lvert A_J \rvert . $$ {#eq:ie-general}
等价地，$\lvert A_1 \cup \dots \cup A_n \rvert = \sum_{\varnothing \ne J \subseteq [n]} (-1)^{\lvert J \rvert - 1} \lvert A_J \rvert$。
:::

::: lean thm:inclusion-exclusion
:::

两种形式说的是同一件事：当$J = \varnothing$时，@eq:ie-general的项是$\lvert U \rvert$，其余各项是并集大小的相反数。这个定理称为**包含-排除原理**。对于$n = 2$和$n = 3$，它分别给出@eq:ie-two-none和@eq:ie-three。该和共有$2^n$项，每一项对应$[n]$的一个子集。

## 证明：对每个元素计数

::: proof
对$x \in U$，设$M(x) = \{ i \in [n] : x \in A_i \}$是$x$所属性质的集合。则$x \in A_J$当且仅当$J \subseteq M(x)$。用两种方式计算满足$x \in A_J$的配对$(J, x)$，每个配对权重为$(-1)^{\lvert J \rvert}$，如@thm:double-counting所示。先对$J$求和，得到@eq:ie-general的右边。先对$x$求和，得到
$$ \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \lvert A_J \rvert = \sum_{x \in U} \; \sum_{J \subseteq M(x)} (-1)^{\lvert J \rvert} . $$
固定 $x$，并令 $m = \lvert M(x) \rvert$。集合 $M(x)$ 有 $\binom{m}{j}$ 个大小为 $j$ 的子集，因此内层求和为
$$ \sum_{j=0}^{m} (-1)^j \binom{m}{j} = (1 - 1)^m $$
由二项式定理，$m = 0$时它为 1，$m \ge 1$时它为 0。所以，不满足任何性质的每个$x$贡献 1，其余每个$x$贡献 0，总和就是不具有任何性质的元素个数。
:::

@fig:ie-count展示了一个具有三种性质的元素的计数。它的各项贡献$+1, -3, +3, -1$相互抵消。

::: figure fig:ie-count {fig=d1-inclusion-exclusion-count width=0.8}
一个元素$x$恰好具有性质 1、2 和 3。对于八个集合$J \subseteq \{1, 2, 3\}$，它都属于$A_J$，这些集合按大小列出。加上符号$(-1)^{\lvert J \rvert}$后，各列给出$1 - 3 + 3 - 1 = 0$，所以$x$对不具有任何性质的元素的计数没有贡献。
:::

这里的相消不需要二项式定理。若$m \ge 1$，固定一个指标$i_0 \in M(x)$，把每个$J \subseteq M(x)$与$J \triangle \{i_0\}$配成一对：若$J$不含$i_0$，就把它添上；若已经含有，就把它去掉。一对中的两个集合大小相差 1，所以符号相反，整个和就逐对相消。

## 对称情况

在许多问题中，$A_J$的大小只取决于$J$中性质的个数。于是$2^n$项合并成$n + 1$项。

::: corollary cor:ie-symmetric (对称情况)
若对每个$J \subseteq [n]$都有$a_0, a_1, \dots, a_n$满足$\lvert A_J \rvert = a_{\lvert J \rvert}$，那么不具有任何这些性质的元素个数是
$$ \sum_{j=0}^{n} (-1)^j \binom{n}{j} a_j . $$
:::

::: proof
按$j = \lvert J \rvert$对@eq:ie-general中的项分组。大小为$j$的集合$J$有$\binom{n}{j}$个，每个对应一项$(-1)^j a_j$。
:::

::: lean cor:ie-symmetric
:::

::: example ex:ie-digits (包含 1、2 和 3 的字符串)
有多少个五位十进制数串至少包含数字 1、2、3 各一次？设$U$为所有$10^5$个数串的集合，并设$A_i$为不含数字$i$的数串集合，其中$i = 1, 2, 3$。属于$A_J$的数串只使用其余$10 - \lvert J \rvert$个数字，因此$\lvert A_J \rvert = (10 - \lvert J \rvert)^5$，它只取决于$\lvert J \rvert$。由@cor:ie-symmetric，答案是
$$ 10^5 - 3 \cdot 9^5 + 3 \cdot 8^5 - 7^5 = 100\,000 - 177\,147 + 98\,304 - 16\,807 = 4350 . $$
:::

使用该原理时，问三个问题。全集$U$是什么？我们要避免哪些性质，使答案就是不具有这些性质的元素组成的集合？对每个$J$，能否算出$A_J$，即具有$J$中所有性质的元素个数？最后一个问题决定该原理是否有用。这个办法把一个困难的计数（不具有任何性质的元素个数）换成许多容易的计数（具有某些指定性质的元素个数）。

::: pitfall pit:ie-none-or-some (没有，至少一个，恰好一个)
@eq:ie-general给出不具有任何性质的元素个数。至少具有一个性质的元素是其补集，即$\lvert U \rvert$减去这个数。恰好具有一个性质的元素需要另一种和式，由@exr:ie-exactly-k给出。计算前先确定题目问的是哪一种。
:::

## 一个程序

下面的函数遍历$[N]$中的数，并处理那些不被$d_1, \dots, d_r$中任何数整除的数，对每个这样的数累加@eq:ie-general。如果对每个满足$i \in J$的$d_i$都有这个数能被它整除，这个数就属于$A_J$，也就是说，这个数能被这些$d_i$的最小公倍数整除。循环遍历$2^r$个子集$J$，这些子集用整数`mask`的各位来编码，并累加$(-1)^{\lvert J \rvert} \lfloor N / \operatorname{lcm} \rfloor$。

```go file=examples/D1/sieve/sieve.go region=none
count := 0
for mask := 0; mask < 1<<len(d); mask++ {
    l, sign := 1, 1
    for i, x := range d {
        if mask>>i&1 == 1 {
            l = l / gcd(l, x) * x // the least common multiple of the chosen numbers
            sign = -sign
        }
    }
    count += sign * (n / l) // n / l multiples of l in 1..n
}
return count
```

`examples/D1/sieve`的测试对几种列表和几个$N$将函数结果与直接计数进行比较。对于$N = 100$和列表 2、3、5，它返回 26，如@ex:ie-none-of-three所示；对于$N = 1000$，它返回 266。

::: check chk:ie-general
1. 写出$n = 4$个集合的@eq:ie-general。它有多少项？
2. 长度为 4、字母表为$\{a, b, c\}$的单词中，三个字母都用上的单词有多少个？
3. 一个元素恰好属于集合$A_1, \dots, A_8$中的 5 个。它在@eq:ie-general的多少项中被计数？它的各项贡献之和是多少？
:::
