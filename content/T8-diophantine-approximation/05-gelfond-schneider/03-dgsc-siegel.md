---
title: 西格尔引理
---

一个由$M$个线性方程、$N > M$个未知数构成的、系数为整数的方程组，存在一个非零的整数解。这个解至少有多大？线性代数的公式给出系数矩阵的$M \times M$阶行列式。如果$N$远大于$M$，则存在更优的解。为了找到这些解，我们并不求解方程组，而是进行计数。

## 计数

取方程$3x - 2y = 0$，以及满足$0 \leq x, y \leq 6$的$49$个数对。值$3x - 2y$是介于$-12$与$18$之间的整数，因此最多有$31$个取值。必有两个数对取相同的值。它们的差是一个解，且两个坐标的绝对值都不超过$6$。@fig:dgsc-siegel展示了这一点。这就是抽屉原理：从有限集到较小集合的映射不是单射。

::: figure fig:dgsc-siegel {fig=t8-dgsc-siegel width=0.9}
左图：$49$个数对$(x, y)$，满足$0 \leq x, y \leq 6$。右图：从$-12$到$18$的$31$个整数，它们可以是$3x - 2y$的取值。开圆圈$-11$和$17$不是取值。数对$(0, 0)$和$(2, 3)$有相同的值，所以$(2, 3)$是一个解。
:::

对$x \in \mathbb{R}^N$，令$\lvert x\rvert_\infty = \max_j\lvert x_j\rvert$。

::: lemma lem:dgsc-siegel (西格尔引理) {lean="none: Mathlib has it for the sup norm as Int.Matrix.exists_ne_zero_int_vec_norm_le"}
设$1 \leq M < N$，并设$A \geq 1$为整数。设$a_{ij}$为整数，且对$1 \leq i \leq M$和$1 \leq j \leq N$有$\lvert a_{ij}\rvert \leq A$。则存在$x \in \mathbb{Z}^N$，$x \neq 0$，使得
$$ \sum_{j=1}^Na_{ij}x_j = 0 \quad (1 \leq i \leq M), \qquad \lvert x\rvert_\infty \leq (NA)^{M/(N-M)} . $$ {#eq:dgsc-siegel}
:::

::: proof
设$X = (NA)^{M/(N-M)}$，并设$B$为满足$B \leq X$的最大整数。由$NA \geq 1$，有$B \geq 1$。满足$0 \leq x_j \leq B$的向量$x \in \mathbb{Z}^N$共有$(B+1)^N$个。

固定一行$i$。设$p_i$为其正系数之和，设$-n_i$为其负系数之和。在盒中该行的值介于$-n_iB$与$p_iB$之间。有$p_i + n_i \leq NA$。所以该行至多取$NAB + 1$个值，盒子的像至多有$(NAB+1)^M$个元素。由于$NA \geq 1$，
$$ (NAB+1)^M \leq (NA)^M(B+1)^M . $$
现在$B + 1 > X$，所以$(B+1)^{N-M} > (NA)^M$。因此$(NAB+1)^M < (B+1)^N$。盒中两个不同向量有相同的像。它们的差$x$不为零，满足该方程组，且各坐标的绝对值至多为$B$。
:::

这是**西格尔引理**。西格尔于1929年[@siegel1929]中使用了它。允许系数为零，且所有系数都为零的系统有$A = 1$。

::: example ex:dgsc-two-equations (两个方程，六个未知数)
考虑下列系统
$$ \begin{aligned} 3x_1 - 7x_2 + 2x_3 + 9x_4 - 4x_5 + x_6 &= 0 , \\ 5x_1 + x_2 - 8x_3 + 2x_4 + 6x_5 - 3x_6 &= 0 . \end{aligned} $$
这里$M = 2$，$N = 6$，$A = 9$，因此界是$54^{2/4} = 7.348\ldots$。满足$B = 7$的盒子有$8^6 = 262144$个点。第一行的正系数之和与负系数之和分别为$15$和$-11$，因此它在盒子上的取值属于$26 \cdot 7 + 1 = 183$个整数。第二行对应的数是$25 \cdot 7 + 1 = 176$。像至多有$183 \cdot 176 = 32208$个点。因此平均约有八个向量有相同的像。

该引理保证存在一个解 $\lvert x\rvert_\infty \leq 7$。最小的解要小得多：$x = (-1, -1, 0, 0, 1, 0)$及其相反数是唯一满足 $\lvert x\rvert_\infty = 1$的解。我们验证了 $-3 + 7 - 4 = 0$和 $-5 - 1 + 6 = 0$。
:::

证明没有给出快速方法，因为盒子很大。`examples/T8/siegel`中的程序处理所有解构成的格。它计算一组基，把基向量变短，然后尝试所有可能比目前最好向量更短的组合：

```go file=examples/T8/siegel/dgsc_smallest.go region=search
// Smallest returns a nonzero integer solution x of the system ax = 0 for which
// the largest |x_j| is as small as possible. There must be more unknowns than
// independent equations, and the coefficients must be small.
func Smallest(a [][]int64) []int64 {
    basis := kernel(a)
    shorten(basis)
    width := widths(basis) // x = sum c_i basis[i] has |c_i| <= width[i] max|x_j|
    best := basis[0]
    for _, b := range basis {
        if size(b) < size(best) {
            best = b
        }
    }
    var try func(i int, x []int64)
    try = func(i int, x []int64) {
        if i == len(basis) {
            if s := size(x); s > 0 && s < size(best) {
                best = x
            }
            return
        }
        limit := floor(new(big.Rat).Mul(width[i], big.NewRat(size(best)-1, 1)))
        for c := -limit; c <= limit; c++ {
            try(i+1, addMul(x, c, basis[i]))
        }
    }
    try(0, make([]int64, len(best)))
    return best
}
```

## 指数

解的大小取决于指数 $M/(N - M)$ 而不是 $A$。在 @fig:dgsc-siegel-table 中，所有行的系数都被 $9$ 所限制。当多一个未知数时，该界限增长如 $(NA)^M$。当未知数是方程数的两倍时，指数为 $1$。这种情况出现在 @sec:dgsc-gelfond 中。第七章给出了引理的精确形式，其中对系数的依赖关系是最优的。

::: figure fig:dgsc-siegel-table {fig=t8-dgsc-siegel-table width=0.85}
五个形状系统的指数$M/(N - M)$，以及$A = 9$的界限$(NA)^{M/(N-M)}$。
:::

## 数域中的系数

在格尔丰德定理的证明中，这些系数是代数整数。我们将每一个系数表示为一个整基中的元素，于是一个关于$K$的方程变为关于$d$个$\mathbb{Z}$的方程。

::: corollary cor:dgsc-siegel-number-field (在数域中的西格尔引理) {lean="none: Mathlib has a version with another constant, NumberField.house.exists_ne_zero_int_vec_house_le"}
设$K \subset \mathbb{C}$是一个数域，其次数为$d$，有一组整基$\omega_1, \dots, \omega_d$。存在一个常数$c_K \geq 1$，它只依赖于$K$和这组基，并有如下性质。设实数$A \geq 1$，且设$a_{ij} \in \mathcal{O}_K$，其中对$1 \leq i \leq M$和$1 \leq j \leq N$有$\operatorname{house}(a_{ij}) \leq A$。考虑方程$\sum_ja_{ij}x_j = 0$，其中$1 \leq i \leq M$。

1. 若$dM < N$，则它们有解$x \in \mathbb{Z}^N$，$x \neq 0$，且满足$\lvert x\rvert_\infty \leq (c_KNA)^{dM/(N-dM)}$。
2. 若$M < N$，则它们有一个解$x \in \mathcal{O}_K^N$，$x \neq 0$，且满足
$$ \operatorname{house}(x_j) \leq c_K(c_KNA)^{M/(N-M)} \qquad (1 \leq j \leq N) . $$ {#eq:dgsc-siegel-field}
:::

::: proof
*常数。* 设$S$为元素为$\sigma_k(\omega_l)$的矩阵。由@prop:nrmd-square知，$\det(S)^2$是$K$的判别式，且不为零。因此$S$可逆。设$c_0 \geq 1$为至少等于矩阵$S^{-1}$每行绝对值之和的数。设$W$为数$\operatorname{house}(\omega_l)$中的最大值。它不小于$1$。我们取$c_K = dWc_0$。

设$y = y_1\omega_1 + \dots + y_d\omega_d$，其中$y_l \in \mathbb{Z}$。$\sigma_k(y)$组成的向量是$y_l$组成的向量的$S$倍。所以
$$ \lvert y_l\rvert \leq c_0\operatorname{house}(y) \qquad\text{and}\qquad \operatorname{house}(y) \leq dW\max_l\lvert y_l\rvert . $$ {#eq:dgsc-coordinates}

*第一部分.* 把$a_{ij} = \sum_la_{ijl}\omega_l$写成整系数的形式$a_{ijl}$。这些整数的绝对值至多为$c_0A$。对整数$x_j$，方程$\sum_ja_{ij}x_j = 0$等价于$d$个方程$\sum_ja_{ijl}x_j = 0$。现在对$dM$个方程、共$N$个未知数的情况应用@lem:dgsc-siegel，把$c_0A$中最大的整数作为界。

*第二部分.* 把$x_j = \sum_kx_{jk}\omega_k$写成$x_{jk}$，未知数为整数。方程为$\sum_{j,k}(a_{ij}\omega_k)x_{jk} = 0$。系数的范数（house，即自身及所有共轭数的最大绝对值）至多为$AW$。和前面一样，我们得到$dM$个关于$\mathbb{Z}$的方程，共有$dN$个未知数，系数大小至多为$c_0AW$。@lem:dgsc-siegel给出一个解，满足
$$ \lvert x_{jk}\rvert \leq (dNc_0AW)^{dM/(dN-dM)} = (c_KNA)^{M/(N-M)} . $$
它不为零，所以某个$x_j$不为零。由@eq:dgsc-coordinates得$\operatorname{house}(x_j) \leq dW(c_KNA)^{M/(N-M)}$，再由$dW \leq c_K$。
:::

在第二部分中，次数$d$不出现在指数上。在第一部分中，它出现在指数上，而且未知数是有理整数。

::: check chk:dgsc-siegel
1. @lem:dgsc-siegel对包含三个未知数的一个方程与$A = 100$给出什么结果？
2. 为何证明使用方框$0 \leq x_j \leq B$而非$-B \leq x_j \leq B$？
3. 由$K = \mathbb{Q}(\sqrt2)$的证明，以$1, \sqrt2$为基底，计算$c_K$。
:::
