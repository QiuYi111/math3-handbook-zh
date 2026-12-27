---
title: 贝尔数
---

开头的四位朋友共有15种坐法。这个数字表示一个4元集的所有划分方式，无论分成多少个块。

::: definition def:bell-number (贝尔数)
对于整数$n \ge 0$，**贝尔数**$B_n$是$[n]$的划分的个数。由加法原理，
$$ B_n = \sum_{k=0}^{n} S(n, k) . $$
:::

::: lean def:bell-number
:::

@fig:ptn-stirling-triangle的行和为
$$ B_0, B_1, \dots, B_{10} = 1, 1, 2, 5, 15, 52, 203, 877, 4140, 21147, 115975 . $$
$B_3 = 5$的值是F1第六章（@ex:rel-partitions-small）中的计数。由@thm:equivalence-partition可知，$B_n$也是一个$n$元集上的等价关系的个数。

::: example ex:ptn-rhymes (押韵模式)
一首诗有四行。押韵模式说明哪些行彼此押韵，用$abab$或$aabb$表示。押韵是各行之上的等价关系，所以押韵模式是$[4]$的一个划分：$abab$对应$13|24$，$aabb$对应$12|34$。四行诗有$B_4 = 15$种押韵模式，十四行诗有$B_{14} = 190\,899\,322$种。
:::

## 一个递推关系

贝尔数也有自己的递推关系，其权重是二项式系数。

::: proposition prop:ptn-bell-recurrence ($B_n$的递推关系)
对于每一个$n \ge 0$，
$$ B_{n+1} = \sum_{k=0}^{n} \binom{n}{k} B_k . $$ {#eq:ptn-bell-rule}
:::

::: proof
按包含$n + 1$的块$T$将$[n + 1]$的划分排序。设$T \setminus \{n + 1\}$有$n - k$个元素。在$[n]$中选取这些元素有$\binom{n}{n-k} = \binom{n}{k}$种方法。其余各块是$[n]$中剩余$k$个元素的一个划分，这样的划分有$B_k$种。因此，对每个$k$，乘法原理给出$\binom{n}{k} B_k$个划分，加法原理再将它们相加。
:::

::: lean prop:ptn-bell-recurrence
:::

例如，$B_5 = \binom{4}{0} \cdot 1 + \binom{4}{1} \cdot 1 + \binom{4}{2} \cdot 2 + \binom{4}{3} \cdot 5 + \binom{4}{4} \cdot 15 = 1 + 4 + 12 + 20 + 15 = 52$。第七章从贝尔数的指数生成函数得出了同样的规则（@exr:gf-bell-egf）。

## 贝尔三角形

每得到一个新数，递推都需要用到帕斯卡三角形的一行。C. S. 皮尔士于1880年发现了一种只需要加法的三角形，它通常称为贝尔三角形。它的行由两条规则构成：

1. 第0行是单独的数1，之后每一行都以上一行的最后一个数开头；
2. 一行中每个后续的数等于它左边的数加上左上方的数。

记第$n$行第$k$项为$A(n, k)$，其中$0 \le k \le n$。规则为：$A(0, 0) = 1$，以及当$n \ge 1$时$A(n, 0) = A(n - 1, n - 1)$；当$1 \le k \le n$时$A(n, k) = A(n, k - 1) + A(n - 1, k - 1)$。@fig:ptn-bell-triangle显示了第0行到第6行。

::: figure fig:ptn-bell-triangle {fig=d1-bell-triangle width=0.8}
贝尔三角形，第0行到第6行。每一行以上一行的最后一个数开头，之后的每个数等于它左边的数加上左上方的数，如$37 = 27 + 10$所示。阴影部分的第一列是贝尔数$B_0, \dots, B_6$，第$n$行的最后一个数是$B_{n+1}$。
:::

::: proposition prop:ptn-bell-triangle (贝尔三角形)
对于$0 \le k \le n$，
$$ A(n, k) = \sum_{j=0}^{k} \binom{k}{j} B_{n-k+j} . $$
特别地，$A(n, 0) = B_n$和$A(n, n) = B_{n+1}$。
:::

::: proof
我们对$n$用归纳法。当$n = 0$时，两边都是1。设$n \ge 1$，并假设第$n - 1$行的公式成立。则由@eq:ptn-bell-rule得$A(n, 0) = A(n - 1, n - 1) = \sum_j \binom{n-1}{j} B_j = B_n$，这正是$k = 0$的公式。

现在设 $1 \le k \le n$，并假设 $A(n, k - 1)$ 的公式。根据三角形法则和这两个公式，
$$ A(n, k) = \sum_{j} \binom{k-1}{j} B_{n-k+1+j} + \sum_{j} \binom{k-1}{j} B_{n-k+j} = \sum_{j} \Bigl( \binom{k-1}{j-1} + \binom{k-1}{j} \Bigr) B_{n-k+j} , $$
其中第一个和式对下标作了平移，从$j$移到$j - 1$。帕斯卡法则@eq:bin-pascal-rule将括号化为$\binom{k}{j}$。这就证明了$k$的公式。对于$k = n$，它给出$A(n, n) = \sum_j \binom{n}{j} B_j = B_{n+1}$，同样由@eq:ptn-bell-rule得到。
:::

::: lean prop:ptn-bell-triangle
:::

计算$B_0, \dots, B_n$时，该三角形约需$n^2/2$次加法，并且每次只保留一行。贝尔数增长很快：$B_{25}$还能放进64位，但$B_{26}$不行。`examples/D1/stirling`中的Go版本使用`math/big`的大整数：

```go file=examples/D1/stirling/stirling.go region=triangle
B := []*big.Int{big.NewInt(1)}
row := []*big.Int{big.NewInt(1)}
for len(B) <= n {
    next := []*big.Int{row[len(row)-1]}
    for _, a := range row {
        next = append(next, new(big.Int).Add(next[len(next)-1], a))
    }
    B = append(B, next[0])
    row = next
}
return B
```

包中的测试将三角形的数与小$n = 100$时的斯特林数行和核对，示例则打印出大于$2^{64}$的第一个贝尔数：

```text
26 4638590332229999353 49631246523618756274
846749014511809332450147
```
第一行给出$n = 26$、$B_{25}$和$B_{26}$，第二行给出$B_{30}$。

::: check chk:ptn-bell
1. 由@fig:ptn-bell-triangle中的第6行计算贝尔三角形的第7行，并读出$B_7$和$B_8$。
2. 一个包含5个元素的集合有多少个等价关系？
3. $[4]$的15个划分中，有多少个使1和4在同一个块里？
:::
