---
title: 距离与重量
---

设两个词$x = x_1 \cdots x_n$和$y = y_1 \cdots y_n$长度相同，字母表为$A$。它们的汉明距离$d(x, y)$是$x$和$y$不同的位置数：
$$ d(x, y) = \bigl\lvert \{ i : x_i \ne y_i \} \bigr\rvert . $$ {#eq:chan-distance}
例如$d(10110, 00101) = 3$，因为这两个词在第1、4和5个位置上不同。距离数的是：信道要把$x$变成$y$，必须改变几个符号。

::: proposition prop:chan-metric (汉明距离是度量)
对于所有词$x, y, z \in A^n$：

1. $d(x, y) \ge 0$，且$d(x, y) = 0$当且仅当$x = y$；
2. $d(x, y) = d(y, x)$;
3. $d(x, z) \le d(x, y) + d(y, z)$.
:::

::: proof
令$D(x, y) = \{ i : x_i \ne y_i \}$，于是$d(x, y) = |D(x, y)|$。当且仅当对每个$i$都有$x_i = y_i$时，这个计数为0，这就是第1部分。第2部分成立，因为$D(x, y) = D(y, x)$。

对于第3部分，设$i \in D(x, z)$。若$x_i = y_i$且$y_i = z_i$，则$x_i = z_i$，这是不可能的。所以$i$属于$D(x, y) \cup D(y, z)$。因此$D(x, z) \subseteq D(x, y) \cup D(y, z)$，于是
$$ d(x, z) \le |D(x, y) \cup D(y, z)| \le |D(x, y)| + |D(y, z)| = d(x, y) + d(y, z) . $$
:::

::: lean prop:chan-metric
:::

具有这三个性质的距离称为度量，带有度量的集合称为度量空间。因此，$A^n$连同汉明距离构成一个有$q^n$个点的度量空间。第3部分是三角不等式。N3（Real Analysis）也把同一个度量用作例子。

D1中的超立方体$Q_n$以长度为$n$的二进制词为顶点，两个词若只在一个位置上不同，就在它们之间连一条边。

::: example ex:chan-cube (立方体中的距离)
$Q_n$中两个顶点$x$和$y$的距离是$d(x, y)$。把$D(x, y)$中的位置逐个翻转，就得到一条从$x$到$y$、有$d(x, y)$条边的路径。每经过一条边，$d(\cdot, y)$改变1，因此从$x$到$y$的每条路径都至少有$d(x, y)$条边。在@fig:chan-cube中，$000$和$111$是相对的顶点，距离为3。
:::

::: figure fig:chan-cube {fig=d5-chan-cube width=0.62}
立方体$Q_3$中，距离为1的词之间连边。重复码的两个词$000$和$111$位于相对的两个角上。它们半径为1的球（深色和浅色）没有共同的词，合起来包含全部8个词。
:::

## 向量的权重

在域上，词可以相减，于是距离就等于一个向量中非零坐标的个数。

::: definition def:chan-weight (汉明重量)
设$F$是一个域。向量$x \in F^n$的**汉明重量**$\operatorname{wt}(x)$是它非零坐标的个数：$\operatorname{wt}(x) = |\{ i : x_i \ne 0 \}|$。
:::

::: lean def:chan-weight
:::

所以$\operatorname{wt}(0110011) = 4$，并且$\operatorname{wt}(x) = d(x, 0)$。

::: proposition prop:chan-weight-distance (距离是差值的权重)
设$F$是一个域，$x, y \in F^n$。则$d(x, y) = \operatorname{wt}(x - y)$。特别地，对每个$z \in F^n$，都有$d(x + z, y + z) = d(x, y)$。
:::

::: proof
$x - y$的第$x_i - y_i$个坐标为0，当且仅当$x_i = y_i$。对于第二个结论，有$(x + z) - (y + z) = x - y$。
:::

::: lean prop:chan-weight-distance
:::

在$\mathbb{F}_2$中，减法就是加法，所以$d(x, y) = \operatorname{wt}(x + y)$。例如，$10110 + 00101 = 10011$的重量为3。在@sec:chan-opening的搜索中，正是利用了第二个结论，才能把$000000$放入码中。

## 汉明球

::: definition def:chan-ball (汉明球)
设$x \in A^n$，并设$r \ge 0$是整数。以$x$为中心、半径为$r$的**汉明球**是$B(x, r) = \{ y \in A^n : d(x, y) \le r \}$。
:::

::: lean def:chan-ball
:::

$\{0, 1\}^3$中的球$B(000, 1)$是$\{000, 100, 010, 001\}$，即@fig:chan-cube中的深色角及其相邻的顶点。球的大小与中心无关。

::: theorem thm:chan-ball-volume (汉明球的体积)
设字母表$A$有$q$个字母，$x \in A^n$且$0 \le r \le n$。与$x$的距离恰好为$i$的词有$\binom{n}{i} (q - 1)^i$个，所以
$$ |B(x, r)| = V_q(n, r) = \sum_{i=0}^{r} \binom{n}{i} (q - 1)^i . $$ {#eq:chan-ball-volume}
:::

::: proof
要选择一个与$x$的距离为$i$的词$y$，先选出$i$个位置组成集合$D(x, y)$，有$\binom{n}{i}$种选法（二项式系数）。然后在集合中每个位置$j$上，选一个不同于$x_j$的字母，一共有$(q - 1)^i$种选法。再对$i = 0, \dots, r$求和。
:::

::: lean thm:chan-ball-volume
:::

例如$V_2(7, 1) = 8$、$V_3(4, 1) = 9$和$V_2(23, 3) = 2^{11}$，所以$2^{12}$个半径为3的球恰好可以填满$\{0, 1\}^{23}$。第3章说明戈莱码能做到这一点。

程序用大整数计算$V_q(n, r)$，每一步用一次乘法和一次整除，从一项得到下一项。

::: algorithm alg:chan-ball (汉明球的体积)
1. 令$v = 0$，$t = 1$
2. 对$i = 0, 1, \dots, r$
3. | 令$v \leftarrow v + t$
4. | 令$t \leftarrow t \, (n - i)(q - 1)/(i + 1)$
5. 返回 $v$
:::

::: lean alg:chan-ball
:::

```go file=examples/D5/channel/channel.go region=ball
v := new(big.Int)
term := big.NewInt(1) // C(n, i) (q-1)^i, starting at i = 0
for i := 0; i <= min(r, n); i++ {
    v.Add(v, term)
    // C(n, i+1) (q-1)^(i+1) = C(n, i) (q-1)^i (n-i)(q-1)/(i+1), and the division is exact
    term.Mul(term, big.NewInt(int64((n-i)*(q-1))))
    term.Quo(term, big.NewInt(int64(i+1)))
}
return v
```

::: check chk:chan-distance
1. 计算$\mathbb{F}_2^7$中的$d(1101001, 0101010)$和$\operatorname{wt}(1101001 + 0101010)$。
2. 列出$\{0, 1, 2\}^2$中$B(00, 1)$的全部词，并用@eq:chan-ball-volume检验计数。
3. 在@prop:chan-metric的证明中，给出一个$D(x, z)$小于$D(x, y) \cup D(y, z)$的例子。
:::
