---
title: $\mathbb{Q}$上的高度和$E(\mathbb{Q})$上的高度
---

高度衡量写出一个数需要多少位。对有理数，高度取分子与分母中较大的那个数。

::: definition def:mord-height (有理数的高度)
把有理数$x \neq 0$写成最简形式$p/q$，其中$q > 0$，并规定$0 = 0/1$。它的高度是
$$ H(x) = \max(|p|, q) , $$
它的对数高度是$h(x) = \log H(x)$。
:::

所以$H(3) = 3$，$H(-\tfrac{22}{7}) = 22$，$H(\tfrac{999}{1000}) = 1000$：高度不管$x$作为实数有多大。由于$H(x) \geq 1$，$h(x) \geq 0$。

::: proposition prop:mord-finite-height (高度有界的有理数只有有限多个)
对每个实数$M \geq 1$，满足$H(x) \leq M$的有理数$x$至多有$(2M + 1)M$个。特别地，对每个实数$B$，集合$\{x \in \mathbb{Q} : h(x) \leq B\}$是有限的。
:::

::: proof
若$x = p/q$化为最简形式后满足$H(x) \leq M$，则$p$是$[-M, M]$中的$2\lfloor M \rfloor + 1$个整数之一，$q$是$[1, M]$中的$\lfloor M \rfloor$个整数之一。不同的$x$给出不同的数对$(p, q)$。对第二个结论，取$M = e^B$。
:::

这个界很粗，实际数目更少。高度至多为 1 的有理数有三个，即$-1$、$0$和$1$。高度至多为 2 的有七个，高度至多为 10 的有 127 个（@fig:mord-rationals）。

::: figure fig:mord-rationals {fig=t4-mord-rationals width=0.95}
区间$[-10, 10]$上高度至多为 10 的 127 个有理数，较粗的刻度对应较小的值。它们密集在分母较小的小分数附近，向$\pm 10$方向逐渐稀疏。每个有限高度只对应有限多个数。
:::

## 一个点的朴素高度

$E(\mathbb{Q})$中除$O$外的点具有有理的$x$坐标。这个坐标的高度就是$E(\mathbb{Q})$上的第一个高度。

::: definition def:mord-naive-height (朴素高度)
设$E$是定义在$\mathbb{Q}$上的椭圆曲线，由韦尔斯特拉斯方程给出。点$P \in E(\mathbb{Q})$的**朴素高度**为
$$ h(P) = h(x(P)) = \log H(x(P)) \quad \text{for } P \neq O , \qquad h(O) = 0 . $$
:::

它取决于方程，而不只取决于曲线的同构类。@sec:mord-height-lemmas说明可容许的变量替换只会使它改变一个有界量。每个点都满足$h(P) \geq 0$。

证明计划中的第一个性质（@sec:mord-statement）可由@prop:mord-finite-height推出。每个$x$至多对应两个点$(x, y)$，因为求$y$时解一个二次方程。因此，对每个$B$，满足$h(P) \leq B$的点集是有限的，至多有$2(2e^B + 1)e^B + 1$个元素。

::: example ex:mord-37a-heights (导子 37 的曲线上倍数的高度)
在$y^2 + y = x^3 - x$上取$P = (0, 0)$。对$n \leq 12$，倍数$nP$的$x$坐标和朴素高度如下，对数四舍五入到四位小数。

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $x(nP)$ | 0 | 1 | $-1$ | 2 | $\tfrac14$ | 6 | $-\tfrac59$ | $\tfrac{21}{25}$ | $-\tfrac{20}{49}$ | $\tfrac{161}{16}$ | $\tfrac{116}{529}$ | $\tfrac{1357}{841}$ |
| $H$ | 1 | 1 | 1 | 2 | 4 | 6 | 9 | 25 | 49 | 161 | 529 | 1357 |
| $h(nP)$ | 0 | 0 | 0 | 0.6931 | 1.3863 | 1.7918 | 2.1972 | 3.2189 | 3.8918 | 5.0814 | 6.2710 | 7.2130 |

所以$h(5P) = \log 4$，这正是下面程序包所检验的值。
:::

高度大约按$n^2$的倍数增长：$h(13P) = 8.2271$和$h(20P) = 20.3433$，与$0.0511 \cdot 20^2 = 20.44$相比较（@fig:mord-height-growth）。原因是$x(2P)$是$x(P)$的四次多项式与三次多项式之商。在$x(P)$的分子和分母中，它们变成两个二元四次型，所以倍点会把$h$乘以大约 4。

::: figure fig:mord-height-growth {fig=t4-mord-height-growth width=0.85}
对$P = (0, 0)$（$y^2 + y = x^3 - x$上的点），当$1 \le n \le 20$时，朴素高度$h(nP)$与抛物线$0.0511\,n^2$（@sec:mord-canonical）的对比。这些点在抛物线两侧散布，差距有界。
:::

## 计算朴素高度

程序包`examples/T4/height`用精确整数计算高度。它从第2章的程序包`ellcurve`取得点和它们的和，自己不做曲线运算。

::: algorithm alg:mord-naive (一个点的朴素高度)
输入：定义在$\mathbb{Q}$上的椭圆曲线$E$，以及点$P \in E(\mathbb{Q})$。
1. 如果 $P = O$：返回 0
2. 把$x(P) = p/q$写成最简形式，其中$q > 0$
3. 返回 $\log \max(|p|, q)$
:::

取一个大整数的对数时，使用其前60位比特和它的比特长度，因为浮点数无法存储数千位的整数。

```go file=examples/T4/height/height.go region=naive
// Height is h(r) = log max(|p|, q) for r = p/q in lowest terms, q > 0.
func Height(r *big.Rat) float64 {
    p, q := new(big.Int).Abs(r.Num()), r.Denom() // big.Rat keeps p/q reduced
    if p.Cmp(q) > 0 {
        return LogAbs(p)
    }
    return LogAbs(q)
}

// Naive is the naive height h(P) = h(x(P)), with h(O) = 0.
func Naive(P ellcurve.Point[*big.Rat]) float64 {
    if P.Inf {
        return 0
    }
    return Height(P.X)
}
```

::: check chk:mord-heights
1. $H(\tfrac52)$和$H(-\tfrac{10}{4})$是什么？
2. 哪些有理数的高度为 1？
3. 哪些倍数$nP$在@ex:mord-37a-heights中具有朴素高度 0？为什么这不与上述计划的第一条性质矛盾？
:::
