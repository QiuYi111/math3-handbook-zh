---
title: 二项式系数的两个含义
---

符号 $\binom{n}{k}$ 我们已经遇到过两次。F1 第 7 章用规则定义它： $\binom{n}{0} = 1$，$\binom{0}{k+1} = 0$，以及帕斯卡法则
$$ \binom{n+1}{k+1} = \binom{n}{k} + \binom{n}{k+1} . $$ {#eq:bin-pascal-rule}
第 2 章用它来计数，即 $n$ 元集的 $k$元子集个数，并求出了该计数的公式 $n!/(k!\,(n-k)!)$。同一个符号有两个定义时，只有它们给出相同的数值才可靠。本节证明它们确实相同，而这一证明是本章其余部分的范例。

## 规则与计数一致

::: theorem thm:choose-counts-subsets (二项式系数用于计数子集)
设 $A$ 是有 $n$ 个元素的有限集，并设 $k \ge 0$。集合 $A$ 的 $k$元子集个数等于帕斯卡法则中的二项式系数 $\binom{n}{k}$。
:::

::: proof
用 $s(A, k)$ 表示 $A$ 的 $k$元子集个数。由 @prop:cnt-same-size，双射 $A \to B$ 把 $A$ 的 $k$元子集一一对应到 $B$ 的 $k$元子集。所以 $s(A, k)$ 只依赖于 $n = \lvert A \rvert$，我们可以把它记为 $s(n, k)$。下面证明 $s$ 满足该规则的三条方程；于是可对 $n$ 归纳，得到对一切 $n$ 与 $k$ 都有 $s(n, k) = \binom{n}{k}$。

每个集合恰有一个 0 元子集，即空集，所以 $s(n, 0) = 1$。空集没有 $k + 1$元子集，所以 $s(0, k + 1) = 0$。

对于帕斯卡法则，设 $A$ 有 $n + 1$ 个元素，并固定其中一个，$a$。把 $A$ 的 $(k+1)$ 元子集 $S$ 分成两类。若 $a \notin S$，则 $S$ 是 $A \setminus \{a\}$ 的 $(k+1)$ 元子集，这是一个有 $n$ 个元素的集合；这样的 $S$ 有 $s(n, k+1)$ 个。若 $a \in S$，则 $S \setminus \{a\}$ 是 $A \setminus \{a\}$ 的 $k$ 元子集，且映射 $S \mapsto S \setminus \{a\}$ 是到 $A \setminus \{a\}$ 的 $k$ 元子集上的双射，其逆映射为 $T \mapsto T \cup \{a\}$。这样的 $S$ 有 $s(n, k)$ 个。这两类不相交，并覆盖所有 $(k+1)$ 元子集，因此由加法法则得到 $s(n+1, k+1) = s(n, k) + s(n, k+1)$。
:::

::: lean thm:choose-counts-subsets
:::

F1 第七章对集合$\{1, \dots, n\}$证明了相同的结论，其中固定元素为$n + 1$。上面的证明对任意有限集都成立，我们采用的就是这种形式。证明的思路是固定一个元素，再考虑子集是否包含它。这是研究二项式恒等式的第一个工具。@fig:subset-layers展示了它在$n + 1 = 3$和$a = 3$中的应用。三个2元子集中，一个在灰色面上且不含3，两个在彩色面上且含3。因此$\binom{3}{2} = \binom{2}{2} + \binom{2}{1}$。

于是立刻得到三个结论。首先，由第二章的@thm:count-combinations可得
$$ \binom{n}{k} = \frac{n^{\underline{k}}}{k!} = \frac{n!}{k!\,(n-k)!} \qquad (0 \le k \le n) , $$ {#eq:bin-factorial-formula}
第一，这是F1第七章阶乘公式的第二种证明，用的是计数，而不是归纳法。第二，当$k > n$时，$n$元集没有$k$元子集，因此$\binom{n}{k} = 0$。第三，$n$元集的子集可按大小分为$0, 1, \dots, n$类，因此由和法则和@thm:count-subsets可得第$n$行的和。

::: corollary cor:bin-row-sum (一行的和)
对于每一个$n \ge 0$，
$$ \sum_{k=0}^{n} \binom{n}{k} = 2^n . $$
:::

::: lean cor:bin-row-sum
:::

所以第4行的和为16，与开头的结果一致。在本章的求和中，索引“遍历所有$k$”指遍历所有整数，并且当$k < 0$或$k > n$时，令$\binom{n}{k} = 0$。按这一约定，帕斯卡法则@eq:bin-pascal-rule对所有整数$k$成立，许多求和就不必写出上下限了。

## 一个数的三种读法

$\binom{n}{k}$的每一种含义，都对应一种证明方法。

1. 从计数看，$\binom{n}{k}$是$n$元集中$k$元子集的个数，也是含$k$步E和$n - k$步N的格路条数（@prop:sel-lattice-paths）。如果等式两边数的是同一批对象，就得到一个恒等式。
2. 从法则看，$\binom{n}{k}$是帕斯卡三角形中的一个数。利用@eq:bin-pascal-rule，对$n$作归纳，可得一个恒等式。
3. 从系数看，由二项式定理，$\binom{n}{k}$是$(1 + x)^n$展开式中$x^k$的系数。比较系数，或给$x$代入一个值，可得一个恒等式。

这三种读法是等价的，所以用哪种方法证明，取决于个人喜好和直觉。计数证明常常能说明恒等式为什么成立；代数证明通常更短，不需要什么巧思。好习惯是两种方法都试着找一找。

::: example ex:bin-two-proofs (一个恒等式，两种证明)
我们对$n \ge 1$证明$\binom{n}{2} + \binom{n+1}{2} = n^2$。代数法：$\frac{n(n-1)}{2} + \frac{(n+1)n}{2} = \frac{n(2n)}{2} = n^2$。计数法：$n^2$数的是$[n] \times [n]$中的数对$(i, j)$。其中满足$i < j$的，是$[n]$的2元子集，共有$\binom{n}{2}$个。满足$i \ge j$的，与$[n + 1]$的2元子集$\{j, i + 1\}$一一对应，因为$j < i + 1$，且这个映射是双射；所以这样的数对有$\binom{n+1}{2}$个。
:::

一个程序按照规则逐行构建，仅进行加法运算，如同F1第7章所述：

```go file=examples/D1/binomial/binomial.go region=pascal
rows := make([][]uint64, n+1)
for m := 0; m <= n; m++ {
    row := make([]uint64, m+1)
    row[0], row[m] = 1, 1
    for k := 1; k < m; k++ {
        row[k] = rows[m-1][k-1] + rows[m-1][k] // Pascal's rule
    }
    rows[m] = row
}
return rows
```

`examples/D1/binomial`的测试将第60行以前的每一项与用大整数计算的阶乘公式逐一比较。它还检验每行的对称性、行和$2^n$，以及接下来两节的恒等式。

::: check chk:bin-meanings
1. 使用@thm:choose-counts-subsets来说明为何$\binom{5}{2} = \binom{4}{1} + \binom{4}{2}$成立，条件是$A = \{1, \dots, 5\}$和$a = 5$。
2. $\{1, \dots, 10\}$有多少个子集至多含2个元素？
3. 用三种方式读$\binom{6}{2}$：作为子集的个数，作为路径的条数，作为系数。
:::
