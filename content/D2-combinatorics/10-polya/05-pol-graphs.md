---
title: 在同构意义下的图
---

D1 统计了顶点集为$[n]$的图：这样的图有$2^{\binom{n}{2}}$个，每个对应一组对。两个图只差顶点名称不同就是同构的，求在同构意义下有多少个图是更难的问题。波利亚定理用合适的群解决了它。

## 把图看作着色

设$X_n$是$[n]$中各顶点之间的$\binom{n}{2}$个对$\{u, v\}$组成的集合。在$[n]$上的一个图是对$X_n$用两种颜色进行的着色：一个对要么是边，要么不是。排列$\sigma$把对$[n]$按$\{u, v\} \mapsto \{\sigma(u), \sigma(v)\}$移动，这些$X_n$上的排列构成一个置换群$S_n^{(2)}$，叫做对群。两个图同构，当且仅当某个重新标记$\sigma$把一个图的边变成另一个图的边。所以在同构意义下，图就是$X_n$的着色在$S_n^{(2)}$下的轨道。

当$n \ge 3$时，$[n]$的两个不同排列对各个对的移动方式不同，所以对群有$n!$个元素，它的循环指数是$S_n$的平均。对上的循环$\sigma$只取决于顶点的循环$\sigma$。

::: proposition prop:pol-pairs-cycle-index (对群的循环指数) {lean="none: the cycles on pairs, long"}
设$\sigma \in S_n$属于循环类型$m$。则$\sigma$对各个对的移动如下。

1. $\sigma$的一个奇数长度$j$的循环，在其内部的对上给出$(j - 1)/2$个长度为$j$的循环。
2. 一个偶数长度$j$的循环，在它内部的对上给出$j/2 - 1$个长度为$j$的循环，以及一个长度为$j/2$的循环。
3. 两个长度分别为$j$和$l$的循环，在两端分别取自这两个循环的对上，给出$\gcd(j, l)$个长度为$\operatorname{lcm}(j, l)$的循环。

特别是 $\sigma$ 有
$$ c(m) = \sum_{j} m_j \Bigl\lfloor \frac{j}{2} \Bigr\rfloor + \sum_{j} j \binom{m_j}{2} + \sum_{j < l} m_j m_l \gcd(j, l) $$ {#eq:pol-pair-cycles}
在配对上的循环。
:::

::: proof
设$A = (a_0 \, a_1 \cdots a_{j-1})$是$\sigma$的一个循环，下标按模$j$计算。$A$内的一个对是$\{a_i, a_{i+t}\}$，其中$1 \le t \le j - 1$，而$\sigma$把它映到$\{a_{i+1}, a_{i+1+t}\}$。所以$\sigma$在循环上保持距离$\min(t, j - t)$。距离为$t < j/2$的$j$个对构成一个长度为$j$的循环，这样的距离共有$\lfloor (j - 1)/2 \rfloor$个。当$j$为偶数时，距离为$j/2$的$j/2$个对构成一个长度为$j/2$的循环，因为$\sigma^{j/2}$会交换每个对的两端。

设$B$是另一个循环，长度为$l$。对$\{a, b\}$，其中$a \in A$、 $b \in B$，当且仅当$\sigma^s(a) = a$且$\sigma^s(b) = b$时，它在$\sigma^s$作用下回到自身，因为$\sigma^s(a)$仍在$A$中。也就是当$j \mid s$且$l \mid s$时，所以这个对的循环长度是$\operatorname{lcm}(j, l)$。$j l$个这样的对组成$j l / \operatorname{lcm}(j, l) = \gcd(j, l)$个循环。数一数循环两两配成的对：$\binom{m_j}{2}$对两个长度为$j$的循环，每对各给出$j$个循环，以及$m_j m_l$个长度$j < l$不同的循环对。奇数和偶数$j$合起来，在每个循环内部给出$\lfloor j/2 \rfloor$个循环。
:::

当$n = 4$时，$S_4$在@eq:pol-s3-s4中的五种循环类型对 6 个对的移动如下。恒等变换给出$p_1^6$。一个对换$(1\,2)$固定$\{1, 2\}$和$\{3, 4\}$，并把其余四个对两两交换，形成两个 2-循环。两个不相交的对换作用相同。一个 3-循环给出两个 3-循环，一个 4-循环给出一个 4-循环和一个 2-循环。因此
$$ Z(S_4^{(2)}) = \tfrac{1}{24} \bigl( p_1^6 + 9 p_1^2 p_2^2 + 8 p_3^2 + 6 p_2 p_4 \bigr) . $$ {#eq:pol-pairs-4}

## 计数

::: theorem thm:pol-graph-count (在同构意义下的图) {lean="none: rests on Pólya and the pair group"}
在同构意义下，有$n$个顶点的图的个数是
$$ g_n = \sum_m \frac{2^{c(m)}}{z_m} , $$ {#eq:pol-graph-count}
对$S_n$的循环类型$m$求和，其中$c(m)$来自@eq:pol-pair-cycles，$z_m$来自@lem:pol-cycle-type-count。在同构意义下有$j$条边的图，由$S_n^{(2)}$的循环指数中$y^j$的系数计数，其中$p_k = 1 + y^k$。
:::

::: proof
由@lem:pol-cycle-type-count可知，有$n!/z_m$个排列的循环类型为$m$，由@prop:pol-pairs-cycle-index可知每个排列在配对上有$c(m)$个循环。把@eq:pol-colour-count（其中$k = 2$）应用于对群，再用@thm:pol-polya，两种颜色“无边”和“有边”的权重分别为$1$和$y$。
:::

对于$n = 4$，@eq:pol-pairs-4在$p_k = 2$中得到$(64 + 144 + 32 + 24)/24 = 11$。借助$p_k = 1 + y^k$可得
$$ 1 + y + 2 y^2 + 3 y^3 + 2 y^4 + y^5 + y^6 . $$
@fig:pol-graphs-4画出了这11个图。各边数的计数左右对称，因为一个有$j$条边的图，它的补图有$6 - j$条边。

::: figure fig:pol-graphs-4 {fig=d2-pol-graphs-4 width=1.0}
4个顶点的11种图（同构视为同一种），按边数从0到6分列。各列的数量$1, 1, 2, 3, 2, 1, 1$是这个计数式的系数。有3条边的图有三种：一个三角形加一个孤立顶点、一条路径和一个星形图；它们用颜色标出了。
:::

在@eq:pol-graph-count中，求和遍历的是$n$的所有整数分拆，分拆的数量远少于$n!$个排列。@alg:pol-graph-count就是完整的算法。

::: algorithm alg:pol-graph-count (同构意义下的图)
1. 输入：一个数$n \ge 1$
2. $s \gets 0$
3. 对每个循环类型$m$，满足$\sum_j j \, m_j = n$：
4. | 设$c \gets$为@eq:pol-pair-cycles中循环的个数
5. | $s \gets s + 2^{c} / z_m$
6. 返回 $s$
:::

函数`GraphCount`位于`examples/D2/polya`，用精确有理数执行这个循环。循环类型来自`Partitions`，而`PairType`通过@prop:pol-pairs-cycle-index求出各顶点对上的循环：

```go file=examples/D2/polya/count.go region=graphcount
sum := new(big.Rat)
for _, m := range Partitions(n) {
    c := 0
    for _, x := range PairType(m) {
        c += x
    }
    pow := new(big.Int).Lsh(big.NewInt(1), uint(c))
    sum.Add(sum, new(big.Rat).SetFrac(pow, Z(m)))
}
```

这个测试把$n \le 10$的值与OEIS中的序列A000088比较，并与暴力枚举得到的$n \le 6$比较。暴力枚举把每个$2^{\binom{n}{2}}$种图在所有重标号中取最小的位模式，然后统计本身就是最小位模式的图有多少个。

## 增长与连通图

$g_n$的前几个值是
$$ 1, 2, 4, 11, 34, 156, 1044, 12346, 274668, 12005168 \qquad (n = 1, \dots, 10) . $$
@eq:pol-graph-count中恒等项是$2^{\binom{n}{2}}/n!$，它占了总和的大部分。当$n = 10$时，这一项约为$9{,}695{,}870$，总和是$12{,}005{,}168$，比值随$n$增大而趋于1@harary1973。所以$n$个顶点的图中，大多数除了恒等外没有别的对称；它们的$n!$种标号也全都不同。

一个图就是它所有连通分量组成的多重集，而两个图同构，恰好当它们的连通分量多重集在同构意义下相同。所以图是连通图的$\operatorname{MSET}$，以顶点数为大小，于是@thm:smb-multiset给出
$$ 1 + \sum_{n \ge 1} g_n x^n = \prod_{n \ge 1} \frac{1}{(1 - x^n)^{c_n}} , $$
其中$c_n$计数同构意义下的连通图。和第7章中处理有根树一样，这里由$g_1, \dots, g_n$和先前的$c_j$求出每个$c_n$。这些值是$1, 1, 2, 6, 21, 112, 853, 11117, 261080, 11716571$。@fig:pol-graph-counts把这两个计数分别与D1中的标号计数作比较。

::: figure fig:pol-graph-counts {fig=d2-pol-graph-counts width=0.85}
$n$个顶点的图在同构意义下的个数$g_n$，以及连通图的个数$c_n$，其中$n = 1, \dots, 10$，用对数坐标画出。虚线是$2^{\binom{n}{2}}/n!$，即恒等项。随着$n$增大，三条曲线越来越接近。
:::

::: check chk:pol-graphs
1. 求排列$(1\,2\,3)(4\,5)$在各数对$[5]$上产生的循环。
2. 用@eq:pol-pairs-4计算4个顶点、3条边的图的个数。
3. 由$g_1, \dots, g_4$求出$c_4$，并列出4个顶点的6个连通图。
:::
