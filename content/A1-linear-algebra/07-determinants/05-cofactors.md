---
title: 余子式
---

按第一行中的因子把@eq:det-formula的$n!$项分组。含有因子$a_{11}$的项相加，等于一个大小为$n - 1$的行列式乘以$a_{11}$；含有因子$a_{12}$的项也一样，依此类推。当$n = 3$时，@eq:det-three重新整理为
$$ \det A = a_{11}(a_{22}a_{33} - a_{23}a_{32}) - a_{12}(a_{21}a_{33} - a_{23}a_{31}) + a_{13}(a_{21}a_{32} - a_{22}a_{31}) . $$
每个括号是删除第一行和一列后剩下的$2 \times 2$行列式。这把一个大行列式化成几个小行列式。

::: definition def:minor (余子式)
设$A$为一个$n \times n$矩阵，且具有$n \ge 2$。$M_{ij}$是$A$的**余子式**，即删除$A$的第$i$行和第$j$列后剩下的$(n - 1) \times (n - 1)$矩阵的行列式。
:::

::: definition def:cofactor (代数余子式)
$A$的元素$(i, j)$的**代数余子式**是$C_{ij} = (-1)^{i + j} M_{ij}$。
:::

符号$(-1)^{i + j}$呈现棋盘式规律，对角线上为$+$：
$$ \begin{bmatrix} + & - & + & \cdots \\ - & + & - & \cdots \\ + & - & + & \cdots \\ \vdots & \vdots & \vdots & \ddots \end{bmatrix} . $$

::: proposition prop:cofactor-expansion (按代数余子式展开)
设$A$为一个$n \times n$矩阵，且$n \ge 2$。对每一行$i$，
$$ \det A = a_{i1}C_{i1} + a_{i2}C_{i2} + \dots + a_{in}C_{in} , $$ {#eq:cofactor-row}
并且对每一列$j$，
$$ \det A = a_{1j}C_{1j} + a_{2j}C_{2j} + \dots + a_{nj}C_{nj} . $$ {#eq:cofactor-column}
:::

::: proof
从第一行开始。第一行是$a_{11}\mathbf{e}_1 + \dots + a_{1n}\mathbf{e}_n$，所以由规则1，$\det A = \sum_j a_{1j} \det B_j$，其中$B_j$是$A$将第一行换成$\mathbf{e}_j$。在$B_j$中，从其他行减去第一行的倍数，把第$j$列中这个1下方的元素化为0。这不会改变$\det B_j$（@prop:axiom-consequences）。然后把第$j$列移到最前面，要进行$j - 1$次相邻列的交换；由@prop:det-transpose，每次交换都改变符号。结果得到分块矩阵
$$ \begin{bmatrix} 1 & \mathbf{0} \\ \mathbf{0} & M \end{bmatrix} , $$
其中$M$是$A$去掉第一行和第$j$列。作为$M$的函数，这个分块矩阵的行列式满足大小为$n - 1$的三条规则，所以由@thm:det-unique它等于$\det M = M_{1j}$。因此$\det B_j = (-1)^{j-1} M_{1j} = (-1)^{1+j} M_{1j} = C_{1j}$，这就证明了@eq:cofactor-row对$i = 1$成立。

对于第$i$行，将第$i$行通过$i - 1$次相邻行的交换移到最上方。其余各行保持原有顺序，因此新第一行的余子式是$M_{i1}, \dots, M_{in}$的$A$的余子式，符号改变$(-1)^{i - 1}$次。得到@eq:cofactor-row。沿列$j$的展开等于沿行$j$展开$A^{\mathsf T}$，通过@prop:det-transpose次变换实现。
:::

::: lean prop:cofactor-expansion
:::

@fig:cofactor-expansion展示了沿第一行展开一个$3 \times 3$行列式。该行的每个元素乘以去掉它所在的行和列后剩下的元素构成的行列式。

::: figure fig:cofactor-expansion {fig=a1-cofactor-expansion width=1.0}
沿第一行展开$A = \begin{bmatrix} 2 & 1 & 3 \\ 0 & 4 & 1 \\ 5 & 2 & 0 \end{bmatrix}$。在每幅图中，删除的行和列被阴影标出，剩下的四个元素构成余子式。符号分别为$+$、$-$、$+$和$\det A = 2 \cdot (-2) - 1 \cdot (-5) + 3 \cdot (-20) = -59$。
:::

## 选择含有零的行

展开可以沿任意一行或一列进行，所以选择零较多的一行或一列：每个零元素都省去一个余子式。对于三角矩阵，沿第一列展开得到$a_{11}$乘以一个更小的三角行列式，而这个更小的行列式又等于@prop:triangular-det。

::: example ex:cofactor-four (一个$4 \times 4$行列式)
设$A = \begin{bmatrix} 1 & 0 & 2 & 0 \\ 3 & 1 & 0 & 1 \\ 0 & 2 & 1 & 0 \\ 1 & 0 & 0 & 2 \end{bmatrix}$。第一行有两个零，所以
$$ \det A = 1 \cdot C_{11} + 2 \cdot C_{13} = \begin{vmatrix} 1 & 0 & 1 \\ 2 & 1 & 0 \\ 0 & 0 & 2 \end{vmatrix} + 2 \begin{vmatrix} 3 & 1 & 1 \\ 0 & 2 & 0 \\ 1 & 0 & 2 \end{vmatrix} . $$
第一个余子式有行$(0, 0, 2)$，沿它展开得$2 \cdot (1 \cdot 1 - 0 \cdot 2) = 2$。第二个余子式有行$(0, 2, 0)$，沿它展开得$2 \cdot (3 \cdot 2 - 1 \cdot 1) = 10$。两个符号$(-1)^{3+3}$和$(-1)^{2+2}$都是$+$。所以$\det A = 2 + 2 \cdot 10 = 22$。
:::

消元与展开配合得很好。通过行运算清除一列，这些行运算不改变行列式值，然后沿该列展开，此时仅剩一个元素。

## 递归方法

沿第一行展开，再对每个余子式重复这一操作，就是一种完整的计算方法。它写起来很短。它的终止情形是大小为0的矩阵，其行列式是空积1，所以一个$1 \times 1$矩阵$[a]$得到$a \cdot 1 = a$。

::: algorithm alg:det-cofactor (用代数余子式计算行列式)
1. 如果 $n = 0$，则返回 $1$
2. 设 $d = 0$
3. 对$j = 1, 2, \dots, n$
4. | 令$M$为$A$去掉第一行和第$j$列后得到的矩阵
5. | 令$d = d + (-1)^{1 + j} a_{1j} \cdot \det M$，其中$\det M$由本方法求得
6. 返回 $d$
:::

Go函数会跳过行中的零元素，这是该方法唯一省力之处。

```go file=examples/A1/det/cofactor.go region=recursive
n := len(a)
if n == 0 {
    return 1 // the empty product
}
d, sign := 0.0, 1.0
for j := 0; j < n; j++ {
    if a[0][j] != 0 {
        d += sign * a[0][j] * Cofactor(minor(a, j)) // a_1j times C_1j
    }
    sign = -sign // the signs alternate along the row
}
return d
```

代价是个问题。设$T(n)$为大小为$n$的全矩阵所需的乘法次数。该方法进行$n$次大小为$n - 1$的递归调用，还要做$n$次乘法，所以$T(n) = nT(n - 1) + n$。由$T(0) = 0$，两边除以$n!$：$T(n)/n! = T(n-1)/(n-1)! + 1/(n-1)!$，所以$T(n)/n! = 1 + \tfrac1{1!} + \dots + \tfrac1{(n-1)!}$，它趋于$e \approx 2.72$。代价按$n!$增长。当$n = 20$时，大约需要$6.6 \cdot 10^{18}$次乘法，用笔记本电脑要算上几个世纪，而消元法只需约5000次运算。`examples/A1/det`中的测试对该方法计时，并检验从$n$到$n + 1$的每一步，时间是否大约变为$n + 1$倍。@sec:cramer展示了测得的用时。

::: pitfall pit:cofactor-sign
余子式$M_{ij}$没有符号，代数余子式$C_{ij}$有符号。忘记棋盘式符号，是代数余子式展开中最常见的错误。沿第2行，符号从$-$开始。
:::

::: check chk:cofactors
1. 求元素 $A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{bmatrix}$的余子式 $M_{23}$和代数余子式 $C_{23}$。
2. 按一行或一列展开计算 $\det \begin{bmatrix} 5 & 0 & 0 \\ 1 & 2 & 3 \\ 4 & 0 & 1 \end{bmatrix}$。
3. 沿$2 \times 2$矩阵的第一行展开得到$ad - bc$。
:::
