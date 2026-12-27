---
title: 三角化
---

并非每个算子都有由特征向量组成的基。但在复数域上，每个算子都有上三角矩阵，其特征值出现在对角线上。上三角矩阵来自一串不变子空间，每个维数各有一个。

::: definition def:inv-flag (旗帜) {lean="none: Mathlib has flags only as maximal chains of an order, without the condition that V_j has dimension j"}
设$\dim V = n$。**$V$中的一个旗**是一串子空间$\{0\} = V_0 \subset V_1 \subset \dots \subset V_n = V$，其中对每个$j$都有$\dim V_j = j$。
:::

一个基$v_1, \dots, v_n$决定了一个旗子$V_j = \operatorname{span}(v_1, \dots, v_j)$。每一个旗子都是这样由一个基产生的：取$v_j$属于$V_j$但不属于$V_{j-1}$的元素。然后$v_1, \dots, v_j$由A1、@prop:add-vector可知是线性无关的，因此构成$V_j$的一个基。@fig:inv-flag展示了一个位于$\mathbb{R}^3$中的旗子。

::: figure fig:inv-flag {fig=a2-inv-flag width=0.6}
$\mathbb{R}^3$中的一个旗：点$0$，过$v_1$的直线$V_1$，过$v_1$和$v_2$的平面$V_2$，以及整个空间$V_3 = \mathbb{R}^3$。当每个$V_j$都在$T$下不变时，$T$在基$v_1, v_2, v_3$下的矩阵是上三角矩阵。
:::

::: proposition prop:inv-triangular-flag (三角矩阵与旗) {lean="none: the statement uses flags with the condition that V_j has dimension j, which Mathlib does not have"}
设$\mathcal{B} = (v_1, \dots, v_n)$为$V$的一个基。矩阵$[T]_{\mathcal{B}}$是上三角矩阵，当且仅当每个子空间$V_j = \operatorname{span}(v_1, \dots, v_j)$在$T$下不变。
:::

::: proof
$[T]_{\mathcal{B}}$的第$j$列在对角线以下全为零，当且仅当$Tv_j$属于$V_j$。如果每个$V_j$都保持不变，那么$Tv_j$属于$V_j$。如果每个$Tv_i$都属于$V_i$，那么对任意$i \leq j$，它都属于$V_i \subseteq V_j$，所以$V_j$不变。
:::

::: definition def:inv-triangularizable (可三角化) {lean="none: Mathlib has no triangularizable operators in the sense of a basis with an upper triangular matrix"}
一个算子$T$在有限维空间中是**三角化的**，当存在一组基，使其变为上三角矩阵。一个方阵是三角化的，当它与一个上三角矩阵相似。
:::

一个多项式在$F$上分解，当它成为若干因子$x - \lambda$的乘积，且所有$\lambda$都在$F$中。当每个次数至少为$1$的多项式在该域上都有根时，该域称为代数闭域。在这样的域上，每个多项式都能分解：取出一个因子$x - \lambda$对应一个根$\lambda$，然后重复此过程。域$\mathbb{C}$由代数基本定理可知是代数闭域。域$\mathbb{R}$不是代数闭域，因为$x^2 + 1$没有实根。

::: theorem thm:inv-triangularization (三角化定理) {lean="none: Mathlib has the generalized eigenspaces that span V when the characteristic polynomial splits, but not a basis with an upper triangular matrix"}
设$T$是$F$上向量空间$V$上的算子，且$1 \leq \dim V < \infty$。则$T$可三角化，当且仅当其特征多项式在$F$上分裂。若$T$的三角矩阵，其对角线上的元素是$T$的特征值，每个特征值出现的次数等于其代数重数。在$\mathbb{C}$上，或在任何代数闭域上，每个算子都可三角化。
:::

::: proof
设$\chi_T$为特征多项式。假设$[T]_{\mathcal{B}}$是上三角矩阵，其对角线上元素为$t_{11}, \dots, t_{nn}$。那么$xI - [T]_{\mathcal{B}}$是上三角矩阵，它的行列式等于对角线元素的乘积（A1，@prop:triangular-det）。所以$\chi_T = (x - t_{11}) \cdots (x - t_{nn})$，它能分解，而$t_{jj}$是$\chi_T$的根，且计重数。

反过来，我们对$n = \dim V$作归纳。当$n = 1$时，每个矩阵都是三角矩阵。设$n > 1$和$\chi_T = (x - \lambda_1) \cdots (x - \lambda_n)$。根$\lambda_1$是一个特征值，所以$T$有特征向量$v_1$，从而$U = \operatorname{span}(v_1)$不变。由@cor:inv-charpoly-factors，$\chi_T = (x - \lambda_1) \chi_{T/U}$。两边约去因子$x - \lambda_1$，得到$\chi_{T/U} = (x - \lambda_2) \cdots (x - \lambda_n)$，它可分解。空间$V/U$的维数为$n - 1$。由归纳法，它有一组基$c_2, \dots, c_n$，使$T/U$的矩阵为上三角矩阵。取$v_j$属于$V$，满足$v_j + U = c_j$。

向量$v_1, \dots, v_n$是$V$的一组基。如果$a_1 v_1 + \dots + a_n v_n = 0$，那么$a_2 c_2 + \dots + a_n c_n = 0 + U$，因此$a_2 = \dots = a_n = 0$，进而$a_1 = 0$。它们是维数为$n$的空间中的$n$个线性无关的向量。对$j \geq 2$，$Tv_j + U = (T/U)(c_j)$是$c_2, \dots, c_j$的线性组合，因此$Tv_j$是$v_2, \dots, v_j$的线性组合再加上一个属于$U$的向量。所以$Tv_j$属于$\operatorname{span}(v_1, \dots, v_j)$，并且该矩阵是上三角矩阵。
:::

矩阵形式：对每个复数$n \times n$矩阵$A$，都存在一个可逆矩阵$Q$，使得$A = QTQ^{-1}$，且$T$是上三角矩阵。第九章证明$Q$可以选为酉矩阵。这就是舒尔形式，是特征值计算程序的标准输出。

::: example ex:inv-triangularize-2 (一个二乘二矩阵)
设$A = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$。则$\chi_A = x^2 - 4x + 4 = (x - 2)^2$，且$A - 2I = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$的秩为$1$。因此，唯一的特征向量是$v_1 = (1, -1)$的非零倍数，且$A$不可对角化。取$v_2 = (1, 0)$。则$Av_2 = (3, -1) = v_1 + 2v_2$，且
$$ Q = \begin{bmatrix} 1 & 1 \\ -1 & 0 \end{bmatrix}, \qquad Q^{-1} A Q = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix} . $$
:::

这个证明是一个算法，称为收缩：先求出一个特征向量，把它放在基的第一位，然后对右下角的块继续做。在浮点运算中，每一步的特征向量都来自迭代。我们的代码从随机初始值出发，使用瑞利商迭代，第14章还会回到这类方法。该算法把特征向量$v$放在第一位，并用标准向量$e_i$（$i \neq j$）填满基的其余部分，其中$v_j$是$v$中绝对值最大的分量。因此，新的基矩阵$P$的行列式为$\pm v_j \neq 0$。

::: algorithm alg:inv-triangularize (用收缩法三角化)
1. 设定$T = A$和$Q = I$
2. 对$k = 1, \dots, n - 1$
3. | 让$C$是$T$的右下块，大小为$n - k + 1$
4. | 求$C$的一个特征值$\lambda$和特征向量$v$
5. | 让 $j$ 为 $v$ 中绝对值最大的项的下标
6. | 令$P$的列为$v$，对$i \neq j$列取$e_i$，并令$\hat{P} = \operatorname{diag}(I_{k-1}, P)$
7. | 将$T$替换为$\hat{P}^{-1} T \hat{P}$，并将$Q$替换为$Q\hat{P}$
8. | 把第$k$列对角线下方的元素设为$0$
9. 返回 $T$ 和 $Q$，以及 $AQ = QT$
:::

列的列举步骤改变了$k, \dots, n$的行和列$T$。乘积$\hat{P}^{-1} T \hat{P}$无需逆运算，因为$P$与$I$仅在一列上不同。每一步都保持$Q^{-1} A Q = T$，新的列$k$在舍入误差范围内是$\lambda e_k$，因为$P^{-1} C P e_1 = P^{-1} C v = \lambda e_1$。

```go file=examples/A2/proj/triangular.go region=deflate
// b is the lower right block of t, and b v = lambda v.
_, v, err := Eigenpair(block(t, k))
if err != nil {
    return nil, nil, err
}
j := largest(v) // v_j is not zero, so P is invertible
// left multiplication by P^-1 changes the rows k to n-1
for c := 0; c < n; c++ {
    col := make([]complex128, n-k)
    for i := range col {
        col[i] = t[k+i][c]
    }
    col = solveExchange(v, j, col)
    for i := range col {
        t[k+i][c] = col[i]
    }
}
for _, m := range []CMatrix{t, q} { // right multiplication by P
    for r := range m {
        m[r] = mulExchange(m[r], k, v, j)
    }
}
for i := k + 1; i < n; i++ { // P^-1 b P has the first column lambda e_1
    t[i][k] = 0
}
```

测试会在大小为$2$到$6$的随机实矩阵和复矩阵上运行该算法，也会在一个旋转矩阵和一个只有一个特征值、但特征向量不够的矩阵上运行。测试检查$T$是上三角矩阵，检查$AQ = QT$，并检查$A$的迹和行列式是否分别等于$T$（A1，@thm:trace-det-eigenvalues）对角线上元素的和与积。

在$\mathbb{R}$上，该定理说明：实矩阵在$\mathbb{R}$上可三角化，当且仅当它的所有特征值都是实数。平面上的旋转矩阵不满足这一点。但每个实算子仍有一个小的不变子空间。

::: proposition prop:inv-real-invariant (实算子) {lean="none: the proof needs a complex eigenvalue of the complexification of T and its real and imaginary parts, and it is long"}
实向量空间$V$上的每个算子$T$，若$1 \leq \dim V < \infty$，则有一个维数为$1$或$2$的不变子空间。
:::

::: proof
设$A$是$T$在某组基下的矩阵。由代数基本定理，它的特征多项式有一个复根$\lambda = a + bi$。若$b = 0$，则$\lambda$是实特征值，对应的特征向量张成一条不变直线。若$b \neq 0$，取一个复特征向量$z = x + iy$，使$x, y$在$\mathbb{R}^n$中。$Az = (a + bi)(x + iy)$的实部和虚部给出
$$ Ax = ax - by, \qquad Ay = bx + ay . $$
因此$\operatorname{span}(x, y)$在$A$下不变。它不是$\{0\}$，因为$z \neq 0$；它的维数是$1$或$2$。$V$中坐标属于$\operatorname{span}(x, y)$的向量构成$T$的不变子空间。
:::

对于开头的矩阵，$\lambda = 1 + i$有特征向量$(1, -i, 0)$，因此$x = (1, 0, 0)$和$y = (0, -1, 0)$。它们张成不变平面$z = 0$。用这个命题代替特征向量，重复@thm:inv-triangularization的证明。结果是：存在一组基，使$T$的矩阵是分块上三角矩阵，对角块的维数为$1$或$2$。

::: check chk:inv-triangularization
旋转矩阵$\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$在$\mathbb{R}$上是否可三角化？在$\mathbb{C}$上呢？如果可以，对角线上是什么数？
:::
