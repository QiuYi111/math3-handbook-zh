---
title: 当顺序重要时
---

两个定理的每一个条件都是必需的。本节给出三个例子，其中两个迭代积分不同。前两个例子中，$f$既有正号也有负号，且不可积。第三个例子中，$f \ge 0$成立，但其中一个测度不是σ-有限的。

## 一个双重级数

当$m = n$时令$a_{mn} = 1$，当$m = n + 1$时令$a_{mn} = -1$，其余情形令$a_{mn} = 0$，其中$m, n \ge 1$，如图@fig:fub-double-series所示。

::: figure fig:fub-double-series {fig=n6-fub-double-series width=0.55}
数组$a_{mn}$的一角$m, n \le 5$：对角线上为$1$，其下方为$-1$，其余为$0$。右侧的行和为$1, 0, 0, 0, 0$。底部的列和全为$0$；第$5$列还包含第$6$行中的$-1$。
:::

::: proposition prop:fub-double-series
对于这个数组，
$$ \sum_{m=1}^{\infty} \sum_{n=1}^{\infty} a_{mn} = 1, \qquad \sum_{n=1}^{\infty} \sum_{m=1}^{\infty} a_{mn} = 0 . $$
:::

::: proof
第$1$行只包含$a_{11} = 1$。第$m \ge 2$行包含$a_{m, m-1} = -1$和$a_{mm} = 1$，和为$0$。因此各行之和为$1$。第$n$列包含$a_{nn} = 1$和$a_{n+1, n} = -1$，和为$0$。
:::

这是关于$\mathbb{N} \times \mathbb{N}$上计数测度的积分，而计数测度是 σ-有限的。各项有正有负，所以 Tonelli 定理不适用。因为$\sum_{m, n} |a_{mn}| = \infty$，所以 Fubini 定理也不适用。

::: algorithm alg:fub-double-series (按行和按列求双重数组的和)
1. 给定数组$a$，一个行数和列数$M$，以及一个截断值$K$
2. 对$i = 1, \dots, M$
3. | 令$r_i = \sum_{j \le K} a_{ij}$为第$i$行之和，令$c_i = \sum_{j \le K} a_{ji}$为第$i$列之和
4. 返回 $\sum_{i \le M} r_i$ 和 $\sum_{i \le M} c_i$
:::

Go 包以精确分数形式进行计算：

```go file=examples/N6/fubini/fubini.go region=series
byRows, byCols = new(big.Rat), new(big.Rat)
for i := 1; i <= M; i++ {
    row, col := new(big.Rat), new(big.Rat)
    for j := 1; j <= K; j++ {
        row.Add(row, a(i, j)) // row i, column j
        col.Add(col, a(j, i)) // row j, column i
    }
    byRows.Add(byRows, row)
    byCols.Add(byCols, col)
}
return byRows, byCols
```

当$K = M + 1$时，每行和每列都完整，对每个$M$，结果分别是$1$和$0$。当$K = M$时，两个和都在同一个正方形上，且都是$1$：有限和可以按任意顺序相加。差异来自沿对角线流向无穷的质量，如第 6 章所述。

## 单位正方形上的一个函数

::: proposition prop:fub-bad-function
设$f(x, y) = \dfrac{x^2 - y^2}{(x^2 + y^2)^2}$在$(0, 1]^2$上。则
$$ \int_0^1 \Big( \int_0^1 f(x, y) \, dy \Big) dx = \frac{\pi}{4}, \qquad \int_0^1 \Big( \int_0^1 f(x, y) \, dx \Big) dy = -\frac{\pi}{4} , $$
且$\int |f| \, dm_2 = \infty$。
:::

::: proof
对固定的$x > 0$，$\frac{\partial}{\partial y} \frac{y}{x^2 + y^2} = f(x, y)$，所以$\int_0^1 f(x, y) \, dy = \frac{1}{1 + x^2}$，它在$x$上的积分为$\arctan 1 = \frac{\pi}{4}$。由于$f(y, x) = -f(x, y)$，另一种顺序给出$-\frac{\pi}{4}$。在$0 < y < \frac{x}{2}$的集合上，$x^2 - y^2 \ge \frac34 x^2$且$x^2 + y^2 \le \frac54 x^2$，所以$f \ge \frac{12}{25 x^2}$。于是 Tonelli 定理给出
$$ \int |f| \ge \int_0^1 \frac{x}{2} \cdot \frac{12}{25 x^2} \, dx = \frac{6}{25} \int_0^1 \frac{dx}{x} = \infty . $$
:::

@fig:fub-bad-function说明了原因。在原点附近$|f|$很大：当$y$接近$0$时，$f(x, y)$接近$\frac{1}{x^2}$；当$x$接近$0$时，它接近$-\frac{1}{y^2}$。它在对角线下方为正，在上方为负。两种顺序以不同方式抵消这些部分。

::: figure fig:fub-bad-function {fig=n6-fub-bad-function width=0.95}
左：单位正方形上$f = c$的等值线，其中$c = \pm 1, \pm 2, \pm 4, \pm 8$；对角线下方为$f > 0$，上方为$f < 0$。右：内积分$\int_0^1 f(x, y) \, dy = \frac{1}{1 + x^2}$和$\int_0^1 f(x, y) \, dx = -\frac{1}{1 + y^2}$，面积分别为$\frac{\pi}{4}$和$-\frac{\pi}{4}$。
:::

## 一个不是 σ-有限的测度

设$X = Y = [0, 1]$，配有 Borel 集。在$X$上取计数测度$\mu$，在$Y$上取勒贝格测度$m$。对角线$D = \{(x, x)\}$是闭集，所以由@prop:fub-borel-plane知它属于乘积 σ-代数。如@fig:fub-diagonal所示，每个截面都是一个点。所以$m(D_x) = 0$且$\mu(D^y) = 1$，并且
$$ \int_X m(D_x) \, d\mu(x) = 0, \qquad \int_Y \mu(D^y) \, dm(y) = 1 . $$
托内利定理对$f = \mathbf{1}_D \ge 0$不成立。失效的条件是σ-可数性：$[0, 1]$不是可数个有限集合的并。

::: figure fig:fub-diagonal {fig=n6-fub-diagonal width=0.8}
单位正方形的对角线。左：过$x$的竖直线与它交于$y$轴上的一个点，该点的勒贝格测度为$0$。右：过$y$的水平线与它交于$x$轴上的一个点，该点的计数测度为$1$。
:::

第四个例子更深。在连续统假设下，Sierpiński 构造了一个集合$E \subseteq [0, 1]^2$，它的竖直截面都可数，水平截面的补集都可数@sierpinski1920。两个因子都取勒贝格测度时，$\mathbf{1}_E$的两个迭代积分分别为$0$和$1$。这里两个测度都有限，每个截面也可测。所以由@thm:fub-complete知，$E$在平面上不是勒贝格可测的。

::: check chk:fub-counterexamples
1. 将数组在$m = n$时改为$b_{mn} = 1$，在$n = m + 1$时改为$b_{mn} = -1$。求两个迭代和。
2. 在@prop:fub-bad-function中，验证$\frac{\partial}{\partial y} \frac{y}{x^2 + y^2} = f(x, y)$。
3. 对于对角线，$\int_X m(D_x) \, d\mu$和$\int_Y \mu(D^y) \, dm$中的哪一个你会称为$D$的面积？
:::
