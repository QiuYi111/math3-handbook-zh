---
title: 低密度奇偶校验码
---

坦纳图的边数等于矩阵中非零元素的个数。现在保持各点度数不变，让长度增长。

::: definition def:expc-ldpc (LDPC码)
设$c \ge 1$和$d \ge 1$。如果一个坦纳图中每个位置的度为$c$，每个校验的度为$d$，就称它是$(c, d)$-正则的。$(c, d)$-正则图的二元码称为**低密度奇偶校验码**，简称 LDPC 码。
:::

::: lean def:expc-ldpc
:::

这个名字指的是这样一类码：它固定$c$和$d$，并让$n$不断增长。矩阵的$mn$个元素中有$cn$个 1，因此 1 的密度为$c/m$，且趋于 0。即使各个度数不同，只要它们有界，也用这个名称。

::: proposition prop:expc-ldpc-rate (从度数得到的速率)
设$G$为一个Tanner图，有$n$个位置和$m$个校验。

1. 该码的速率至少为$1 - m/n$。
2. 如果$G$是$(c, d)$-正则的，则$m = cn/d$，因此$C(G)$的速率至少为$1 - c/d$。
3. 如果$G$是$(c, d)$-正则且$c$为偶数，则$C(G)$的维数至少为$n - m + 1$。
:::

::: proof
1. 该码是具有$m$行的矩阵的零空间。其秩最多为$m$，因此维数至少为$n - m$（@thm:rank-nullity-maps）。
2. 从两边数边数（@prop:graph-bipartite-sides）：$cn = dm$。
3. 每列中$H$有$c$个1，且$c = 0$在$\mathbb{F}_2$中。因此所有行的和为0，秩至多为$m - 1$。
:::

::: lean prop:expc-ldpc-rate
:::

所以，$(3, 6)$-正则图总能达到至少$1/2$的码率。这个下界可能与实际值相差很远，因为很多行之间可能线性相关。

## 随机图

R. G. Gallager 于1962年引入了这些码，每列有$c \ge 3$个1，每行有超过$c$个1[@gallager1962]。他证明了典型最小距离与长度成正比。这些图是随机选取的，如下一个算法所示（@fig:expc-ldpc）。

::: algorithm alg:expc-random-graph (一个随机正则坦纳图)
1. 输入：$n$、$c$、$d$，使得$m = cn/d$是整数，且$c \le m$
2. 写出一个包含每个$m$个校验各恰好$d$次的列表，并打乱它的顺序
3. 将位置 1 连接到列表的前 $c$ 个校验，位置 2 连接到接下来的 $c$ 个校验，依此类推
4. 当某个位置两次出现同一个校验时：将第二个校验与该列表中随机位置上的校验交换
5. 输出：该图
:::

```go file=examples/D5/expander/expander.go region=random
ends := make([]int, n*c) // position i owns the places ic, ..., ic+c-1
for k := range ends {
    ends[k] = k % m // each check appears d times
}
rng.Shuffle(len(ends), func(a, b int) { ends[a], ends[b] = ends[b], ends[a] })
for k := 0; k < len(ends); k++ {
    first := k - k%c
    if slices.Contains(ends[first:k], ends[k]) { // a double edge: exchange and start again
        l := rng.IntN(len(ends))
        ends[k], ends[l] = ends[l], ends[k]
        k = -1
    }
}
```

::: figure fig:expc-ldpc {fig=d5-expc-ldpc width=0.8}
一个$(3, 6)$-正则坦纳图，有24个位置（上方）和12个校验（下方），来自@alg:expc-random-graph，种子为1。图中以一个位置的三条边和一个校验的六条边画成深色。
:::

该程序选取各正则图的概率并不相同，本章的任何定理都没有用到它。对于种子 1，当$n = 1000$、$c = 5$、$d = 10$时，这500个校验相互独立，所以速率恰好为$1/2$。我们称这个图为$G_{1000}$，并在下文使用它。

## 稀疏校验的代价

要检验一个码字，我们只需将每条边读一次，因此检验最多需要$cn$次加法，这些加法都在$\mathbb{F}_2$中进行。编码则是另一回事。我们通过消元将$H$化为系统形式，此时所得生成矩阵的各列一般不再稀疏。这样一来，编码一个码字最多需要$k(n - k)$次加法；在速率固定时，这是$n$的二次函数。本章中只有译码器是线性的。第12.7节将再讨论编码器。

::: check chk:expc-ldpc
1. 一个$(4, 6)$-正则图有600个位置。它有多少个校验？在$c = 4$为偶数时，@prop:expc-ldpc-rate关于其码的维数说了什么？
2. 取@ex:expc-seven中七行的所有非零和作为校验。证明该图是$(4, 4)$-正则的。在$c$为偶数时，将@prop:expc-ldpc-rate的界与码的维数进行比较。
3. 一个长度为1000的$(5, 10)$-正则码，它的校验矩阵中有多少个数字1？密度是多少？
:::
