---
title: 秩和检验
---

现在有两个样本：$X_1, \dots, X_m$来自连续分布$F$，$Y_1, \dots, Y_n$来自连续分布$G$，全部相互独立。假设为$H_0 : F = G$。在它成立时，$N = m + n$个值构成一个独立同分布样本；由@thm:perm-ranks-uniform知，把秩$1, \dots, N$分成两组的所有分法等可能。

## 一个统计量的两种形式

::: definition def:perm-rank-sum (秩和统计量)
给合并样本的$N$个值排秩。秩和统计量$W$是$Y_1, \dots, Y_n$的秩之和。曼–惠特尼统计量是$Y$较大的配对数。
$$ U = \#\{(i, j) : X_i < Y_j\} . $$
**秩和检验**，又称 Wilcoxon–Mann–Whitney 检验，在$W$远离其均值$\frac{n(N+1)}{2}$时拒绝$H_0$。
:::

::: lean def:perm-rank-sum
:::

@fig:perm-rank-sum把两个样本的秩画在同一条线上，@fig:perm-u-grid画出$U$所计的配对。

::: proposition prop:perm-u-pairs (秩和与配对)
没有并列时，$W = U + \frac{n(n+1)}{2}$。
:::

::: proof
设$Y_{(j)}$是$Y$个值中第$j$小的值。在合并样本中，比它小的有$j - 1$个$Y$和满足$X_i < Y_{(j)}$的$X_i$，所以它的秩是$j + \#\{i : X_i < Y_{(j)}\}$。对$j$求和，得$W = \frac{n(n+1)}{2} + U$。
:::

::: lean prop:perm-u-pairs
:::

这两种形式满足不同的需要。秩和便于手算。$U$这个计数有明确含义：$\frac{U}{mn}$是满足$X < Y$的配对所占比例；由于$E \, 1\{X_i < Y_j\} = P(X < Y)$，它是$P(X < Y)$的无偏估计。在$H_0$下，该概率为$\frac12$。

::: figure fig:perm-rank-sum {fig=p2-perm-rank-sum width=0.82}
兰兰（12个值，空心）和明（15个值，实心）的等车时间画在同一数轴上，单位为10分钟，并标出它们在合并样本中的秩。明的值占了大多数高秩。
:::

::: proposition prop:perm-rank-sum-moments (秩和的均值与方差)
在$H_0$下，$E W = \frac{n(N+1)}{2}$，且$\operatorname{Var} W = \frac{mn(N+1)}{12}$。
:::

::: proof
由@thm:perm-ranks-uniform知，每个秩$R_i$在$\{1, \dots, N\}$上均匀分布，均值为$\frac{N+1}{2}$，方差为$\frac{N^2-1}{12}$。所有满足$i \ne j$的秩对$R_i, R_j$具有相同的协方差$c$。全部$N$个秩之和是常数$\frac{N(N+1)}{2}$，所以
$$ 0 = \operatorname{Var} \sum_{i=1}^N R_i = N \frac{N^2 - 1}{12} + N(N-1) c , $$
并且$c = -\frac{N+1}{12}$。现在$W$是$n$个秩之和，所以$E W = \frac{n(N+1)}{2}$，且
$$ \operatorname{Var} W = n \frac{N^2-1}{12} - n(n-1) \frac{N+1}{12} = \frac{n(N+1)}{12} \bigl((N - 1) - (n - 1)\bigr) = \frac{mn(N+1)}{12} . $$
:::

::: lean prop:perm-rank-sum-moments
:::

## 精确的零假设分布

在$H_0$下，$U$的分布是一个计数问题。在$\binom{N}{n}$种等可能的排列中，$m$个字母$x$和$n$个字母$y$的排列里，有多少种恰好有$u$对$x$排在$y$之前？看最大值。若它是$y$，它排在所有$m$个$x$之后，贡献$m$对；若它是$x$，则不计入任何对。

::: algorithm alg:perm-rank-sum-null ($U$的精确零假设分布)
1. 设$c(i, j, u)$为由$i$个字母$x$和$j$个字母$y$组成、恰好有$u$对$x$在$y$之前的排列数。设$c(i, 0, 0) = c(0, j, 0) = 1$。
2. 对$i = 1, \dots, m$和$j = 1, \dots, n$，设$c(i, j, u) = c(i, j-1, u-i) + c(i-1, j, u)$；当某项的$u$超出范围时，该项取0。
3. 对$u = 0, \dots, mn$，返回$P(U = u) = c(m, n, u) / \binom{N}{n}$。
:::

```go file=examples/P2/rank/rank.go region=rank-sum-null
// c[i][j][u] counts the orders of i x's and j y's with u pairs x < y.
// The largest value is a y, which beats all i x's, or an x, which beats none.
c := make([][][]float64, m+1)
for i := range c {
    c[i] = make([][]float64, n+1)
    for j := range c[i] {
        c[i][j] = make([]float64, i*j+1)
        if i == 0 || j == 0 {
            c[i][j][0] = 1
            continue
        }
        for u := range c[i][j] {
            if u >= i {
                c[i][j][u] += c[i][j-1][u-i]
            }
            if u < len(c[i-1][j]) {
                c[i][j][u] += c[i-1][j][u]
            }
        }
    }
}
total := 0.0
for _, v := range c[m][n] {
    total += v
}
p := c[m][n]
for u := range p {
    p[u] /= total
}
return p
```

曼和惠特尼给出了这一递推，以及样本量不超过8时的分布表 [@mann1947]。

::: example ex:perm-bus-rank-sum (等车时间)
第九章比较了兰兰（$m = 12$个值）和本（$n = 15$个值）的等车时间（@ex:boot-two-sample）。27个值中没有并列。本的秩之和为$W = 252$，180对中有$U = 132$对兰兰的等待时间更短，所以$\frac{U}{mn} = 0.733$是$P(X < Y)$的估计。在$H_0$下，$E W = 210$且$\operatorname{Var} W = \frac{12 \cdot 15 \cdot 28}{12} = 420$，标准差为20.49。@alg:perm-rank-sum-null的精确分布给出的双侧 p 值为$2 P(U \ge 132) = 0.041$。带连续性校正的正态近似给出$z = \frac{251.5 - 210}{20.49} = 2.03$，p 值为0.043。
:::

秩和检验只使用数值的次序，因此明那次6.39小时的等待只被算作最高秩，不会再增加。第9章基于均值的检验对这些数据给出的p值为0.051和0.088。

::: figure fig:perm-u-grid {fig=p2-perm-u-grid width=0.68}
$12 \times 15$是公交车等待时间的配对网格$(x_i, y_j)$，两个样本都已排好序。当$x_i < y_j$时，该单元格涂色；180个单元格中有132个被涂色。在$H_0$下，大约应有一半被涂色。
:::

## 并列值

舍入后的数据会有并列值。给并列的数值相同的平均秩（@def:perm-rank），并在$U$中把每个并列计为一半。在$H_0$下，合并后的数值仍可交换，因此把给定的平均秩分成两组时，每种分法都等可能。精确检验于是统计平均秩的各种分法，程序会直接这样做，其检验水平仍保持精确。只有方差公式发生变化：每组$t$个并列值使$\operatorname{Var} W$减少$\frac{mn(t^3 - t)}{12 N(N-1)}$。

::: pitfall pit:perm-rank-sum-shape (秩和检验不是检验中位数)
秩和检验检验的是$P(X < Y) \ne \frac12$。当$F$和$G$只相差一个平移时，这就是中位数之差。当两者的形状不同时，两个中位数相同的分布可以有$P(X < Y)$远离$\frac12$，而两个中位数不同的分布可以有$P(X < Y) = \frac12$。在把p值当作关于中位数的结论之前，先弄清楚该检验回答的是哪个问题。
:::

::: check chk:perm-rank-sum
1. 样本 $x = (3.1, 5.4)$ 和 $y = (2.0, 4.2, 6.6)$。求 $W$ 和 $U$，并检验@prop:perm-u-pairs。
2. 对于$m = n = 10$，在$H_0$条件下，求$W$的均值和标准差。
3. 由两个字母$x$和两个字母$y$组成的所有排列中，有多少个满足$U = 2$？
:::
