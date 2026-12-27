---
title: 选主元
---

在@fig:dls-opening的方程组中，主元$10^{-20}$不为零，因此精确算术下的消元可以进行。在浮点运算中，乘子$l_{21} = 10^{20}$极大，$U$的元素$1 - 10^{20}$舍入为$-10^{20}$：$A$的元素$1$丢失了。计算得到的因子是$\begin{pmatrix} 10^{-20} & 1 \\ 1 & 0 \end{pmatrix}$的精确因子，而该矩阵与$A$相去甚远。因此问题不在小主元本身，而在于它造成的大元素。

## 部分选主元

部分选主元在第$k$步之前，把行$k$与$\lvert a_{rk}^{(k)} \rvert$最大的行$r \ge k$交换。这样每个乘子都满足$\lvert l_{ik} \rvert \le 1$。这些交换合并成一个置换矩阵$P$，分解为$PA = LU$。Go 程序把$P$存为行号的列表，并通过交换数组的行来完成交换。

```go file=examples/C1/linsys/linsys.go region=lu-partial
for k := 0; k < n; k++ {
    r := k
    if pivot { // the row with the largest |a_ik| in column k
        for i := k + 1; i < n; i++ {
            if math.Abs(a[i][k]) > math.Abs(a[r][k]) {
                r = i
            }
        }
    }
    if a[r][k] == 0 {
        return nil, ErrSingular
    }
    a[k], a[r] = a[r], a[k]
    p[k], p[r] = p[r], p[k]
    for i := k + 1; i < n; i++ {
        l := a[i][k] / a[k][k] // the multiplier l_ik
        a[i][k] = l
        for j := k + 1; j < n; j++ {
            a[i][j] -= l * a[k][j]
        }
    }
}
```

Go 包的测试程序会输出上述方程组的两个解。

```text
no pivoting:      [0 1]
partial pivoting: [1 1]
growth of W_10:   512
```

例：对$A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$使用部分选主元，程序会交换行，得到$PA = LU$，其中$L = \begin{pmatrix} 1 & 0 \\ 1/3 & 1 \end{pmatrix}$，$U = \begin{pmatrix} 3 & 4 \\ 0 & 2/3 \end{pmatrix}$。

每个可逆矩阵用部分选主元都能分解为$PA = LU$：第$k$步时，剩余块的第一列不可能全为零，否则$A$会奇异。代价是$\frac{1}{2} n^{2}$次比较，与$\frac{2}{3} n^{3}$次浮点运算相比很小。

## 增长因子

乘子小，并不能阻止元素变大。元素的大小进入@sec:dls-backward的误差界，所以给它起个名字。

::: definition def:dls-growth-factor (主元增长因子)
在$A$上消元的**主元增长因子**是
$$ \rho_n = \frac{\max_{i, j, k} \lvert a_{ij}^{(k)} \rvert}{\max_{i, j} \lvert a_{ij} \rvert} , $$
其中$A^{(1)} = A, A^{(2)}, \dots, A^{(n)} = U$是消元过程中的矩阵。
:::

::: lean def:dls-growth-factor
:::

Go 函数`Growth`运行相同的循环，并记录最大的元素：

```go file=examples/C1/linsys/linsys.go region=growth
for j := k + 1; j < n; j++ {
    a[i][j] -= l * a[k][j]
    big = math.Max(big, math.Abs(a[i][j])) // the largest entry so far
}
```

例：对于没有选主元的@fig:dls-opening系统，有$\rho_2 = 10^{20}$。采用部分选主元时，矩阵变为$A$和$U = \begin{pmatrix} 1 & 1 \\ 0 & 1 - 10^{-20} \end{pmatrix}$，因此$\rho_2 = 1$。

::: proposition prop:dls-growth-bound (部分主元下的增长)
带部分主元的消去法对可逆矩阵$n \times n$有$\rho_n \le 2^{n - 1}$。该上界由矩阵$W_n$达到，该矩阵对角线和最后一列包含$1$，下方对角线为$-1$，其余位置为$0$。
:::

::: proof
这就是 A2 中的@prop:nla-growth，证明很短。一步把$a_{ij}$换成$a_{ij} - l_{ik} a_{kj}$，其中$\lvert l_{ik} \rvert \le 1$，所以最大元素至多加倍，共进行$n - 1$步。对$W_n$，所有候选主元的大小都是 1，所以不交换行，第$k$步把最后一列中第$k$行以下的元素加倍。$U$的最后一列是$(1, 2, 4, \dots, 2^{n - 1})^{\mathsf T}$。
:::

::: lean prop:dls-growth-bound
:::

对$n = 60$，界$2^{59} \approx 5.8 \cdot 10^{17}$乘以$u$大于 1，所以什么也没保证。但部分选主元是每个库都用的方法。@fig:dls-growth说明了原因：随机矩阵的增长很小，并随$n$缓慢增长。增长大的矩阵确实存在，有些也出现在实际中，但很罕见[@trefethenbau1997，第 22 讲]。

::: figure fig:dls-growth {fig=c1-dls-growth width=0.9}
部分选主元法的增长因子与$n$的关系图，两个坐标轴都是十的幂刻度。点是 1,000 个随机矩阵，元素为独立标准正态分布，每个$n = 10, 20, \dots, 100$有 100 个；过它们均值的直线在该坐标系中斜率约为$\frac{1}{2}$。深色线是威尔金森矩阵$W_n$，$\rho_n = 2^{n - 1}$，它在$n = 34$处超出图的范围。
:::

## 完全主元选法

**完全选主元**在第$k$步选整个剩余块中最大的元素作主元，并交换行和列，把它移到位置$(k, k)$。结果为$PAQ = LU$，其中包含两个置换。最坏情况下的增长小得多：Wilkinson 证明了[@wilkinson1961]
$$ \rho_n \le n^{1/2} \bigl( 2 \cdot 3^{1/2} \cdot 4^{1/3} \cdots n^{1/(n - 1)} \bigr)^{1/2} , $$
对$n = 10$约为$19$，对$n = 100$约为$3.6 \cdot 10^{3}$，且比任何指数函数$2^{cn}$增长得都慢。寻找主元约需$\frac{1}{3} n^{3}$次比较，是浮点运算次数的一半，而且要在整个矩阵中移动数据。由于部分选主元对实际遇到的矩阵是稳定的，完全选主元只在需要保证上界时才用。

::: pitfall pit:dls-scaling
部分选主元比较元素的大小，所以它依赖于行的缩放。把@fig:dls-opening方程组的第一个方程乘以$10^{30}$：它变为$10^{10} x_1 + 10^{30} x_2 = 10^{30}$，此时部分选主元把第一行留作主元行，算出的$x_1$又变成 0。在依赖主元选择之前，应先把缩放很差的方程组的行缩放到相近的大小。
:::

::: check chk:dls-pivoting
1. 对$A = \begin{pmatrix} 2 & 1 \\ 4 & 1 \end{pmatrix}$用部分选主元，求$P$、$L$和$U$。
2. 计算$W_3$在部分选主元下的增长因子。
3. 为什么部分选主元能得到$\lvert l_{ik} \rvert \le 1$？为什么这不能保证$\rho_n$不超过 1？
:::
