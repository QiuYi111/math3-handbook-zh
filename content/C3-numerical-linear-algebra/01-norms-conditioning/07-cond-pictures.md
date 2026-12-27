---
title: 图片中的病态矩阵
---

再次出现的两类病态矩阵是希尔伯特矩阵和范德蒙德矩阵。它们都源自幂函数$1, x, x^2, \dots$，当次数增大时，这些幂函数在区间上变得越来越相似。

## 希尔伯特矩阵

希尔伯特矩阵$H_n$的元素为$1/(i + j + 1)$，其中$i, j = 0, \dots, n - 1$（@def:bap-hilbert）。它是$[0, 1]$上单项式的 Gram 矩阵，C1 在多项式最小二乘的正规方程中遇到过它。它的逆矩阵元素都是整数。例如
$$ H_2 = \begin{bmatrix} 1 & \frac12 \\ \frac12 & \frac13 \end{bmatrix} , \qquad H_2^{-1} = \begin{bmatrix} 4 & -6 \\ -6 & 12 \end{bmatrix} , $$ {#eq:cond-hilbert-two}
所以$\lVert H_2 \rVert_\infty = \frac32$、$\lVert H_2^{-1} \rVert_\infty = 18$和$\kappa_\infty(H_2) = 27$。@exr:cond-lean-hilbert在Lean中验证了这些事实。

要避免舍入误差地观察更大$n$的增长情况，我们使用有理数运算对$H_n$进行求逆。对$[H_n \mid I]$施行高斯-约旦消元法无需选主元以保证精度，因为该运算精确，任何非零主元均可使用。

::: algorithm alg:cond-hilbert-exact (高斯-约旦消元法求精确逆矩阵)
1. 构造有理数元素构成的$n \times 2n$矩阵$[A \mid I]$
2. 对于$k = 1, \dots, n$
3. | 找到一行$p \ge k$，其在第$k$列中有非零元素，并交换第$p$行和第$k$行
4. | 将行 $k$ 除以其在列 $k$ 中的元素
5. | 对每个$i \ne k$，从第$i$行减去$a_{ik}$乘第$k$行
6. 返回右半部分，即$A^{-1}$
:::

包 `norms` 中的函数 `InverseRat` 使用 Go 标准库的类型 `big.Rat` 实现，而 `HilbertKappaInf` 返回精确的 $\kappa_\infty(H_n)$。

```go file=examples/C3/norms/norms.go region=hilbert-exact
n := len(A)
a := make([][]*big.Rat, n) // the rows of [A | I]
for i := range a {
    a[i] = make([]*big.Rat, 2*n)
    for j := 0; j < n; j++ {
        a[i][j] = new(big.Rat).Set(A[i][j])
        a[i][n+j] = new(big.Rat)
    }
    a[i][n+i].SetInt64(1)
}
t := new(big.Rat)
for k := 0; k < n; k++ {
    p := k
    for p < n && a[p][k].Sign() == 0 { // any nonzero pivot will do: the arithmetic is exact
        p++
    }
    if p == n {
        return nil
    }
    a[k], a[p] = a[p], a[k]
    inv := new(big.Rat).Inv(a[k][k])
    for j := k; j < 2*n; j++ {
        a[k][j].Mul(a[k][j], inv)
    }
    for i := 0; i < n; i++ {
        if i == k || a[i][k].Sign() == 0 {
            continue
        }
        f := new(big.Rat).Set(a[i][k])
        for j := k; j < 2*n; j++ {
            a[i][j].Sub(a[i][j], t.Mul(f, a[k][j]))
        }
    }
}
X := make([][]*big.Rat, n)
for i := range X {
    X[i] = a[i][n:]
}
```

测试`TestHilbertExact`检验$H_n X = I$是否精确成立，并检验当$n \le 12$时$X$的元素都是整数。它还检验以下精确值：
$$ \kappa_\infty(H_n) = 27,\ 748,\ 28375,\ 943656,\ 29070279 \quad (n = 2, \dots, 6) , $$
以及$\kappa_\infty(H_{12}) = 288081178160274733/7 \approx 4.12 \cdot 10^{16}$。@fig:cond-hilbert画出了精确值，以及用带部分主元的 LU 分解求逆后按双精度算出的值。两者约有$16 - \log_{10} \kappa$位数字一致，正如规则@eq:cond-rule-of-thumb所预测：相对误差在$n = 4$时为$9.2 \cdot 10^{-14}$，在$n = 10$时为$1.0 \cdot 10^{-4}$，在$n = 12$时为$6.9 \cdot 10^{-2}$。

::: figure fig:cond-hilbert {fig=c3-cond-hilbert width=0.8}
希尔伯特矩阵在$n = 1, \dots, 13$时的条件数$\kappa_\infty(H_n)$，以 10 的幂为尺度。精确值（点）由@alg:cond-hilbert-exact用有理数运算算出。双精度算出的值（圆圈）在$\kappa_\infty(H_n) u$较小时与精确值相符，从$n = 12$起低于精确值，$\kappa_\infty(H_n)$超过了$1/u$（虚线）。
:::

这些点接近一条直线，因此增长是指数型的。从$n = 6$起，比值$\kappa_\infty(H_n) / \kappa_\infty(H_{n-1})$保持在 30 到 35 之间，接近$(1 + \sqrt2)^4 \approx 33.97$；当$n = 12$时，它为$33.4$。同样快的增长也适用于$\kappa_2$：条件数$\kappa_2(H_n)$的增长像$(1 + \sqrt2)^{4n}$，只差一个随$n$缓慢变化的因子 [@higham2002，第 28.1 节]。因此$n$每增加 1，大约损失一位半十进制数字。当$n = 12$时，上界$\kappa_\infty(H_n) u$大于 1，双精度下$H_{12} x = b$的解可能一位正确数字都没有。

## 范德蒙德矩阵

节点 $x_0, \dots, x_{n-1}$ 的范德蒙德矩阵的元素为 $x_i^j$ (@def:itp-vandermonde)。用该矩阵求解线性方程组可得到以单项式基表示的插值多项式的系数。该矩阵的条件数依赖于节点的选择。@fig:cond-vandermonde 比较了三种不同 $n$ 节点的选择：在 $[0, 1]$ 上等间距的点、在 $[-1, 1]$ 上等间距的点，以及 Chebyshev 多项式 $T_n$ 的零点 $\cos((2i + 1)\pi/(2n))$。这些零点与 C1 (@def:itp-chebyshev-points) 的 Chebyshev 点是近亲。

::: figure fig:cond-vandermonde {fig=c3-cond-vandermonde width=0.8}
范德蒙德矩阵在$n$个节点$n = 2, \dots, 20$时的条件数$\kappa_\infty(V)$，以 10 的幂为尺度：节点在$[0, 1]$中（上），节点在$[-1, 1]$中（中），切比雪夫零点（下）。等距节点用有理数运算算出。$[0, 1]$的值在$n = 20$时超过$1/u$（虚线）。
:::

三条曲线都呈指数增长。从$n = 10$到$n = 20$，每步平均增长因子分别为$8.0$、$3.1$和$2.5$。在$n = 10$时，数值分别为$4.8 \cdot 10^7$、$2.1 \cdot 10^4$和$6.7 \cdot 10^3$。$[-1, 1]$中的节点优于$[0, 1]$中的节点，因为单项式在对称区间上不那么相似。切比雪夫节点是三者中最好的，但即使对它们，增长也是指数型的。Gautschi 用节点给出了$V^{-1}$的范数的上界 [@gautschi1974]，Beckermann 证明了，对任意实数节点，增长至少是$n$的指数型 [@beckermann2000]。

所以问题出在单项式基上，而不是节点上。插值多项式本身在切比雪夫点处是良态的，正如 C1 用勒贝格常数说明的那样。只有它在基$1, x, x^2, \dots$中的系数才难以计算。解决办法是换用更好的基：带重心公式的拉格朗日形式，或切比雪夫多项式。在这两种情况下，需要求逆的矩阵是良态的，或者根本不用求逆。

## 积分的霍尔德不等式 {#sec:cond-link-n6 link=N6}

本节把本章与 N6 的积分联系起来。证明@thm:cond-holder只用到了 Young 不等式@eq:cond-young和一个求和。把求和换成积分，同样的证明就给出函数的 Hölder 不等式：对测度空间上的可测函数$f$和$g$，以及共轭指数$1 < p, q < \infty$，
$$ \int |f g| \le \Big( \int |f|^p \Big)^{1/p} \Big( \int |g|^q \Big)^{1/q} . $$ {#eq:cond-holder-integral}
当右边两个积分有限且为正时，将$f$和$g$单位化，使它们的积分都为 1，在每个点对$a = |f|$和$b = |g|$应用@eq:cond-young，然后积分。如同对向量那样，这个不等式给出 Minkowski 不等式，也给出空间$L^p$的范数$\lVert f \rVert_p = (\int |f|^p)^{1/p}$。@def:cond-dual-norm的对偶范数也同样推广：对$1 < p < \infty$，$L^p$上的每个连续线性泛函都是$f \mapsto \int f g$，其中函数$g$属于$L^q$，其范数为$\lVert g \rVert_q$。我们的向量就是有$n$个点、每个点质量为 1 的测度空间的情形，因此本章的$p$-范数是 N6 所构造的函数空间的有限模型。

::: check chk:cond-pictures
1. 使用@eq:cond-hilbert-two来解$H_2 x = (1, 0)$和$H_2 x = (1, 1)$。
2. 在双精度下解$H_8 x = b$时，若$\kappa_\infty(H_8) \approx 3.4 \cdot 10^{10}$，可以预期有多少个正确的数字？
3. 求节点 $0$ 和 $1$ 的范德蒙德矩阵及其 $\kappa_\infty$。
:::
