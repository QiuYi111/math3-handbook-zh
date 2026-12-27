---
title: 定义
---

## 李代数

在本卷中$k$是一个域。从第四章开始它就是$\mathbb{C}$，除非某节另有说明。

::: definition def:lalg-lie-algebra (李代数)
域$k$上的**李代数**是$k$上的向量空间$L$，带一个双线性映射$L \times L \to L$，$(x, y) \mapsto [x, y]$，称为括号，使得对所有$x, y, z \in L$有：

1. $[x, x] = 0$;
2. $[x, [y, z]] + [y, [z, x]] + [z, [x, y]] = 0$.
:::

::: lean def:lalg-lie-algebra
:::

规则2是雅可比恒等式。为简便，我们把它称为李代数；它的维数除非另有说明，都是有限的。规则1给出反交换性：展开$[x + y, x + y] = 0$得到$[y, x] = -[x, y]$。若$k$的特征不是$2$，则逆命题成立，因为由$[x, x] = -[x, x]$得到$[x, x] = 0$。加上反交换性后，雅可比恒等式可写成
$$ [x, [y, z]] = [[x, y], z] + [y, [x, z]] . $$ {#eq:lalg-jacobi-leibniz}
所以映射$z \mapsto [x, z]$满足乘积法则。第1.6节将这类映射称为导数。

::: pitfall
在特征$2$时，反对称性弱于规则1。域$\mathbb{F}_2$上的乘积$[x, y] = xy$满足$[y, x] = -[x, y]$，因为$-1 = 1$。但$[1, 1] = 1 \ne 0$，所以它不是李代数。规则1是所有特征中的公理。
:::

由@prop:cross-rules和@eq:lalg-cross-jacobi，$\mathbb{R}^3$带叉积构成一个实李代数。满足$[X, Y] = XY - YX$的$n \times n$矩阵在每个域上构成李代数。

::: definition def:lalg-abelian (阿贝尔李代数)
一个李代数$L$是**阿贝尔李代数**，如果$[x, y] = 0$对所有$x, y \in L$成立。
:::

::: lean def:lalg-abelian
:::

每一个维度为$1$的李代数都是阿贝尔的，因为$[ax, bx] = ab[x, x] = 0$。

## 结构常数

::: definition def:lalg-structure-constants (结构常数)
设$x_1, \dots, x_n$为李代数$L$的一组基。在此基下，$L$的**结构常数**是标量$c_{ij}^{k}$，满足$[x_i, x_j] = \sum_{k=1}^{n} c_{ij}^{k} x_k$，对任意$1 \le i, j \le n$。
:::

::: lean def:lalg-structure-constants
:::

由双线性性质可知，常数决定了括号的定义。规则1给出$c_{ii}^{k} = 0$和$c_{ji}^{k} = -c_{ij}^{k}$，规则2是关于它们的一个次数为$2$的方程组。叉积具有$c_{12}^{3} = c_{23}^{1} = c_{31}^{2} = 1$，交换配对项取负，其余项具有$0$。

::: proposition prop:lalg-jacobi-basis (基上的雅可比恒等式) {lean="none: a check on structure constants in a chosen basis; Mathlib has no structure constants for Lie algebras"}
设$L$是向量空间，基为$x_1, \dots, x_n$，并带有一个双线性映射$[\,\cdot\,, \cdot\,]$，使得对所有$x \in L$有$[x, x] = 0$。只要$i < j < k$，雅可比恒等式对$x_i$、$x_j$、$x_k$成立，那么它对所有$x, y, z \in L$成立，从而$L$是李代数。特别地，若$n \le 2$，则$L$是李代数。
:::

::: proof
置$J(x, y, z) = [x, [y, z]] + [y, [z, x]] + [z, [x, y]]$。它是三线性的，且$J(x, y, z) = J(y, z, x)$。在$J(x, x, z) = [x, [x, z]] + [x, [z, x]] + [z, [x, x]]$中，前两项相消，第三项为$0$。由循环性，当两个字母相等时$J$为零，因此交换两个字母时它变号。写出$x = \sum a_i x_i$、$y = \sum b_j x_j$和$z = \sum c_k x_k$。则$J(x, y, z) = \sum_{i, j, k} a_i b_j c_k J(x_i, x_j, x_k)$。每一项为$0$，或为$\pm J(x_p, x_q, x_r)$且其中$p < q < r$，而后者由假设为$0$。若$n \le 2$，则不存在这样的三元组。
:::

所以维数$3$只需检验一次，维数为$8$、迹为$0$的$3 \times 3$矩阵需要$\binom{8}{3} = 56$次。第1.3节称这个代数为$\mathfrak{sl}_3$。

::: algorithm alg:lalg-structure-constants (矩阵李代数的结构常数)
输入：元素为有理数、线性无关的$n \times n$矩阵$B_1, \dots, B_m$。输出：它们的张成空间$L$的结构常数$c_{ij}^{k}$，或回答$L$对括号运算不封闭。

1. 把每个$B_k$写成一列，含$n^2$个元素，再令$M$为由这些列构成的$n^2 \times m$矩阵。
2. 对每一对$i, j$，计算$[B_i, B_j] = B_i B_j - B_j B_i$，并将其写成一列$b$，含$n^2$个元素。
3. 在$\mathbb{Q}$上用行化简法解$M c = b$。若无解，报告$L$不封闭，并停止。
4. 将解记录为 $c_{ij}^{1}, \dots, c_{ij}^{m}$。
:::

对于$E_{12}$和$E_{21}$的张成空间，计算在第3步停止，因为$E_{11} - E_{22}$不在其中。

::: algorithm alg:lalg-jacobi (对所有基向量三元组的雅可比恒等式)
输入：结构常数$c_{ij}^{k}$，其中$1 \le i, j, k \le n$。输出：被检验的基向量有序三元组的个数，以及雅可比恒等式不成立的个数。

1. 对每个三元组$(i, j, k)$，按规则$[u, v] = \sum_{a, b, l} u_a v_b c_{ab}^{l} x_l$计算$[x_i, [x_j, x_k]]$、$[x_j, [x_k, x_i]]$和$[x_k, [x_i, x_j]]$。
2. 将三个向量相加，若和向量的某个坐标不等于$0$，则该三元组视为失败。
:::

取$\mathfrak{sl}_3$的基，它由满足$i \ne j$的六个单位$E_{ij}$以及两个差$E_{11} - E_{22}$和$E_{22} - E_{33}$组成。它的表在所有$512$个三元组上都成立。现在改动一个常数：把$[E_{12}, E_{21}] = 2(E_{11} - E_{22})$换成$E_{11} - E_{22}$，并相应地修改$[E_{21}, E_{12}]$。新的表仍然反交换，但雅可比恒等式在$512$个三元组中的$36$个上不成立。

```go file=examples/A9/brackets/brackets.go region=jacobi
n := len(t)
for i := range n {
    for j := range n {
        for k := range n {
            x, y, z := unitVec(n, i), unitVec(n, j), unitVec(n, k)
            a := bracketVec(t, x, bracketVec(t, y, z)) // [x, [y, z]]
            b := bracketVec(t, y, bracketVec(t, z, x)) // [y, [z, x]]
            c := bracketVec(t, z, bracketVec(t, x, y)) // [z, [x, y]]
            checked++
            for l := range n {
                s := new(big.Rat).Add(a[l], b[l])
                if s.Add(s, c[l]).Sign() != 0 {
                    failed++
                    break
                }
            }
        }
    }
}
return checked, failed
```

## 李代数的两种来源

回顾A6：域$k$上的代数$A$是带有与之相容的向量空间结构（@def:tnsm-algebra）的环。

::: proposition prop:lalg-associative (结合代数是李代数)
设$A$是域$k$上的结合代数。则$A$在括号$[a, b] = ab - ba$下成为$k$上的李代数。它恰好在$A$交换时是阿贝尔的。
:::

::: proof
括号是双线性的，且$[a, a] = 0$。雅可比恒等式是第1.1节的展开，仅使用了双线性和结合律。最后，$[a, b] = 0$意味着$ab = ba$。
:::

::: lean prop:lalg-associative
:::

Weyl代数$A_1(k)$与@def:lmod-weyl-algebra构成无限维结构，$[\partial, X] = 1$由@eq:lmod-weyl给出。一个在$ab - ba$下封闭的子空间也是李代数，即使它在$ab$下不封闭，如迹为$0$的矩阵所示。

## 二维

::: proposition prop:lalg-dim-two (二维李代数) {lean="none: a classification up to isomorphism; Mathlib has no classification of Lie algebras of small dimension"}
设$L$是$k$上的$2$维李代数。要么$L$是阿贝尔的，要么$L$有一组基$x, y$，使$[x, y] = y$成立。第二类李代数彼此同构，且都与阿贝尔李代数不同构。
:::

::: proof
设$u, v$是$L$的一组基，并记$[u, v] = \alpha u + \beta v$。$L$中的括号都是$[u, v]$的倍数，因此当$\alpha = \beta = 0$时$L$是阿贝尔的。

假设 $\beta \ne 0$。令 $x = \beta^{-1} u$ 和 $y = \alpha u + \beta v = [u, v]$。向量 $x$、$y$ 的坐标矩阵的行列式为 $1$，所以 $x, y$ 是一组基，且 $[x, y] = \beta^{-1}[u, \alpha u + \beta v] = \beta^{-1} \beta [u, v] = y$。

假设$\beta = 0$和$\alpha \ne 0$。取$x = -\alpha^{-1} v$和$y = u$。它们构成一组基，且$[x, y] = -\alpha^{-1}[v, u] = \alpha^{-1}[u, v] = \alpha^{-1} \alpha u = y$。

若$[x, y] = y$和$[x', y'] = y'$，具有$x \mapsto x'$和$y \mapsto y'$的线性映射保持括号。保持括号的线性双射也保持零括号，因此阿贝尔代数不与另一个代数同构。
:::

具有$[x, y] = y$的代数在每个域上都存在，由@prop:lalg-jacobi-basis可知；它作为$x = E_{11}$、$y = E_{12}$嵌入矩阵中。映射$z \mapsto [x, z]$是沿直线$kx$到直线$ky$上的投影（@fig:lalg-dim-two）。

::: figure fig:lalg-dim-two {fig=a9-lalg-dim-two width=0.85}
平面中以$x$、$y$为基的映射$z \mapsto [x, z]$。在阿贝尔代数（左）中，它将每一个向量映射到$0$。在具有$[x, y] = y$的代数（右）中，它将$ax + by$映射到$by$。
:::

::: check chk:lalg-definition
1. 在特征不为 $2$的域上，证明一个反对称括号具有 $[x, x] = 0$。
2. 检验维数为$4$的李代数中的雅可比恒等式，需要检验多少个三元组？
3. 在具有$[x, y] = y$的代数中，计算$[2x + y, x - y]$。
:::
