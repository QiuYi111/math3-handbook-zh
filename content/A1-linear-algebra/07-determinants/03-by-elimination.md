---
title: 用消元法计算
---

@thm:det-unique的证明用行变换计算行列式。它不需要化为简化阶梯形。化为阶梯形就够了，因为三角矩阵的行列式等于其对角元素的乘积。

::: proposition prop:triangular-det (三角矩阵)
如果$A$是上三角矩阵或下三角矩阵，则$\det A = a_{11} a_{22} \cdots a_{nn}$。
:::

::: proof
设$A$是上三角矩阵。先假设对角元素都不为0。从各行减去第$n$行的倍数，消去第$n$列中对角线上方的元素。再用第$n - 1$行消去第$n - 1$列中对角线上方的元素，依次向上做到第2行。这些运算不改变行列式（@prop:axiom-consequences），也不改变对角元素，因为第$k$行在$a_{kk}$左侧全为0。结果是一个对角矩阵，其对角元素为$a_{11}, \dots, a_{nn}$。由规则1，从第$k$行中各提出因子$a_{kk}$，剩下的是$\det I = 1$。

现在设$k$是最后一个满足$a_{kk} = 0$的位置。第$k$行在第$1$列到第$k$列全为0。它下面各行的对角元素非零，如上面一样，这些行逐列从左到右消去第$k$行在第$k + 1, \dots, n$列中的元素，且不改变行列式。第$k$行变为全零，且$\det A = 0$，即对角元素的乘积。对于下三角矩阵，同样的论证用上面的行代替下面的行。
:::

所以$\det \begin{bmatrix} 2 & 7 & -1 \\ 0 & 3 & 5 \\ 0 & 0 & 4 \end{bmatrix} = 2 \cdot 3 \cdot 4 = 24$，对角线上方的元素不起作用。特别地，对角矩阵的$\det$等于其对角元素的乘积，第3章的初等矩阵有
$$ \det P_{ij} = -1, \qquad \det D_i(c) = c, \qquad \det E_{ij}(c) = 1 . $$ {#eq:det-elementary}
第一个是把@prop:axiom-consequences的第2部分用于$I$；另外两个是三角矩阵。

## 各主元的乘积

消元通过行交换和添加行的倍数，将方阵化为上三角矩阵 $U$。每次交换改变符号，而添加行的倍数不改变符号。因此，$A$的行列式等于$U$的行列式，仅相差一个符号。

::: theorem thm:det-elimination (用消元法求行列式)
设行变换把$n \times n$矩阵$A$化为上三角矩阵$U$。设这些运算中有$s$次行交换，并把各行乘以非零数$c_1, \dots, c_k$，其余运算都是把一行的倍数加到另一行上。那么
$$ \det A = \frac{(-1)^s}{c_1 c_2 \cdots c_k}\, u_{11} u_{22} \cdots u_{nn} . $$
特别地，如果消元只用行交换和把一行的倍数加到另一行，那么$\det A$等于$(-1)^s$乘以$U$对角元素的乘积。
:::

::: proof
由@prop:axiom-consequences和规则1，每次交换将行列式乘以$-1$，每个操作$R_i \to c_jR_i$将它乘以$c_j$，每次加法将它乘以1。所以$\det U = (-1)^s c_1 \cdots c_k \det A$。两边除以$(-1)^s c_1 \cdots c_k \neq 0$，并对$\det U$使用@prop:triangular-det。
:::

::: lean thm:det-elimination
:::

如果$A$可逆，$U$的对角元素就是$n$个主元，定理由此说明行列式等于主元的乘积，带符号因子$(-1)^s$。如果$A$不可逆，$U$的某个对角元素为0，且$\det A = 0$。

::: example ex:det-elimination (不需要交换的消元)
设$A = \begin{bmatrix} 2 & 1 & 1 \\ 4 & -6 & 0 \\ -2 & 7 & 2 \end{bmatrix}$。步骤$R_2 \to R_2 - 2R_1$和$R_3 \to R_3 + R_1$得到行$(0, -8, -2)$和$(0, 8, 3)$。然后$R_3 \to R_3 + R_2$得到$(0, 0, 1)$。主元是$2$、$-8$和$1$，并且
$$ \det A = 2 \cdot (-8) \cdot 1 = -16 . $$
:::

::: example ex:det-exchange (有一次交换的消元)
设$A = \begin{bmatrix} 0 & 2 & 1 \\ 1 & 1 & 1 \\ 2 & 0 & 3 \end{bmatrix}$。元素$(1, 1)$为0，所以交换第1行和第2行。然后$R_3 \to R_3 - 2R_1$得到$(0, -2, 1)$，$R_3 \to R_3 + R_2$得到$(0, 0, 2)$。对角元素是$1, 2, 2$，一次交换给出符号$-1$：$\det A = -4$。
:::

@sec:lu中的二阶差分矩阵$K_n$的主元是$2, \tfrac32, \tfrac43, \dots, \tfrac{n+1}{n}$，不需要交换。乘积逐项相消：
$$ \det K_n = \frac{2}{1} \cdot \frac{3}{2} \cdot \frac{4}{3} \cdots \frac{n+1}{n} = n + 1 . $$ {#eq:det-second-difference}
这就是第3章@exr:second-difference-lu所得的数。

## 消元作为形状的变换

每次将一行的倍数加到另一行，都是对以各行构成的平行六面体做一次剪切。它保持体积不变，并使一条边沿平行于另一条边的方向移动。先向下、再向上的完整消元，把平行六面体变成一个长方体：各条边分别沿坐标轴，长度就是各个主元。@fig:elimination-volume展示了$2 \times 2$矩阵的这两步操作。

::: figure fig:elimination-volume {fig=a1-elimination-volume width=1.0}
通过两次剪切进行消元，用于行列式为5的矩阵的第$(2, 1)$行和第$(1, 3)$行。（a）由这两行构成的平行四边形。（b）经过$R_2 \to R_2 - \tfrac12 R_1$之后，第二条边变为$(0, \tfrac52)$，它的端点沿平行于第一条边的方向移动。（c）经过$R_1 \to R_1 - \tfrac25 R_2$之后，第一条边变为$(2, 0)$。这个矩形相邻的两条边长分别为$2$和$\tfrac52$，即两个主元；每一步的面积都是$5$。
:::

## 方法及其成本

::: algorithm alg:det-elimination (用消元法求行列式)
1. 设置$U = A$和$d = 1$
2. 对于$k = 1, 2, \dots, n$
3. | 从$p \ge k$中选出$|u_{pk}|$最大的那一行
4. | 若 $u_{pk} = 0$，则返回 $0$
5. | 若$p \neq k$，交换$U$中第$p$行与第$k$行，并设$d = -d$
6. | 设置$d = d \cdot u_{kk}$
7. | 对$i = k + 1, \dots, n$，在$U$中执行$R_i \to R_i - (u_{ik}/u_{kk}) R_k$
8. 返回 $d$
:::

第三步是@sec:lu的部分选主元：它选取最大的元素作为主元，以减小舍入误差。在 Go 中，步骤相同：

```go file=examples/A1/det/det.go region=pivots
n := len(a)
u := clone(a)
d := 1.0
for k := 0; k < n; k++ {
    p := k // the row with the largest entry in column k
    for i := k + 1; i < n; i++ {
        if math.Abs(u[i][k]) > math.Abs(u[p][k]) {
            p = i
        }
    }
    if u[p][k] == 0 {
        return 0 // no pivot in column k: the matrix is singular
    }
    if p != k {
        u[k], u[p] = u[p], u[k] // a row exchange changes the sign
        d = -d
    }
    d *= u[k][k] // the pivot is a factor of det A
    for i := k + 1; i < n; i++ {
        f := u[i][k] / u[k][k]
        for j := k + 1; j < n; j++ {
            u[i][j] -= f * u[k][j] // adding a multiple of a row changes nothing
        }
    }
}
return d
```

这项工作是不带右侧项的@prop:elimination-count的前向消元：约需$\tfrac23 n^3$次运算。对于$n = 1000$，这少于$10^9$次运算，笔记本电脑上只需几分之一秒。每一个计算大矩阵行列式的程序都这样做，或者利用已经算好的$LU$分解。若$PA = LU$，则$\det A$等于$\det P = \pm 1$乘以$U$对角线元素的乘积。

::: pitfall pit:scaled-rows
若在消元过程中把一行除以其主元，使主元变为1，行列式就会乘上这个数的倒数。请保留这个因子（如@thm:det-elimination所示），或者完全不做行缩放。
:::

::: pitfall pit:small-det
行列式小，并不意味着矩阵接近奇异。大小为100的矩阵$0.1\, I$的行列式为$\det = 10^{-100}$，但它只是$I$的倍数，并不可怕；它的逆矩阵是$10\, I$。行列式会随矩阵的整体缩放而改变，如@pit:det-scalar所示。第13章用条件数来衡量矩阵接近奇异的程度。
:::

::: check chk:det-elimination
1. 用消元法计算 $\det \begin{bmatrix} 1 & 2 & 3 \\ 2 & 5 & 7 \\ 1 & 4 & 9 \end{bmatrix}$。
2. 对$A$进行消元需交换两行，得到主元$3$、$-1$、$2$。求$\det A$。
3. 为什么上三角矩阵对角线上的元素为零时，其行列式等于 0？
:::
