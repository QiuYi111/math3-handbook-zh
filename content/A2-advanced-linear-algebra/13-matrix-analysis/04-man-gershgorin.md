---
title: 特征值在哪里
---

大矩阵的特征值很难求，但包含特征值的区域只需把所有元素过一遍就能得到。A1 在@exr:eig-gershgorin中遇到过这样的区域。这里我们用它的后半部分来证明：后半部分数出区域每一部分中有多少个特征值，然后我们再问：矩阵变化时，特征值会移动多远。

::: definition def:man-gershgorin-disc (吉尔辛格圆盘)
设$A$为$n \times n$复矩阵，且$R_i = \sum_{j \ne i} |a_{ij}|$。矩阵$A$的**吉尔辛格圆盘**（以$i$编号）是闭圆盘$D_i = \{ z \in \mathbb{C} : |z - a_{ii}| \le R_i \}$。
:::

::: lean def:man-gershgorin-disc
:::

::: theorem thm:man-gershgorin (吉尔辛格)
设$A$为一个$n \times n$复矩阵。

1. $A$的每个特征值都属于并集$D_1 \cup \dots \cup D_n$。
2. 如果$k$个圆盘的并集与其余$n - k$个圆盘都不相交，那么它恰好包含$A$的$k$个特征值，按代数重数计。
:::

::: proof
1. 设$Ax = \lambda x$，且$x \ne 0$，并设$|x_i|$取最大值的下标为$|x_j|$。由第$i$行得$(\lambda - a_{ii}) x_i = \sum_{j \ne i} a_{ij} x_j$，所以$|\lambda - a_{ii}| \, |x_i| \le R_i |x_i|$，从而$\lambda \in D_i$。
2. 设$D$是$A$的对角部分，并设$A(t) = D + t(A - D)$对$0 \le t \le 1$成立。$A(t)$的圆盘以$a_{ii}$为圆心、以$t R_i$为半径，因此都包含在$A$的圆盘内。设$G$为这$k$个圆盘的并集，$H$为其余圆盘的并集。由第 1 部分，每个$A(t)$的特征值都在$G \cup H$内，而$G$和$H$都是闭集且互不相交。多项式的根连续依赖于其系数[@hornjohnson2013，附录 D]，所以$A(t)$的特征值沿连续路径移动，没有路径能从$G$跳到$H$。当$t = 0$时，特征值就是各圆心，其中$k$个落在$G$内。因此，对每个$t$，$G$都包含$k$个特征值，当$t = 1$时也成立。
:::

::: lean thm:man-gershgorin
:::

@fig:man-eigenvalue-paths画出了证明中阶数为 4 的矩阵的特征值路径。本章开头的@fig:man-opening给出了阶数为 6 的矩阵的计数。一组相互重叠的圆盘可以使其特征值出现在该组圆盘并集中的任何位置，甚至可以全部落在同一个圆盘内，但不能让特征值离开这组圆盘。

::: figure fig:man-eigenvalue-paths {fig=a2-man-eigenvalue-paths width=0.95}
$A(t) = D + t(A - D)$的特征值，其中$0 \le t \le 1$，且$D = \operatorname{diag}(0, 1.8, 4.5 + 1.2i, 1.5 - 2.5i)$。路径从各圆心（空心点）出发，终止于$A$的特征值（实心点）。圆盘 1 和圆盘 2 重叠，它们对应的两条路径在$t = 0.95$附近靠得很近，但两条路径都留在两个圆盘的并集内。单个圆盘各自保留一个特征值。
:::

由于$A^{\mathsf T}$的特征值与$A$相同，该定理对列圆盘也成立，其半径为$\sum_{i \ne j} |a_{ij}|$。取相似变换$S^{-1} A S$，其中$S = \operatorname{diag}(s_1, \dots, s_n)$且所有$s_i > 0$，则特征值和圆心保持不变，半径变为$\sum_{j \ne i} |a_{ij}| s_j / s_i$。适当选取$S$，可以使某个圆盘变小，从而隔离出一个特征值，如@exr:man-gershgorin-compute所示。

::: corollary cor:man-diagonally-dominant (对角占优矩阵)
若 $|a_{ii}| > R_i$ 对任意 $i$ 成立，则 $A$ 可逆。
:::

::: proof
没有圆盘包含$0$，所以$0$不是特征值。
:::

::: lean cor:man-diagonally-dominant
:::

若对每个$i$都有$|a_{ii}| > R_i$，则称该矩阵为严格对角占优矩阵。这类矩阵来自许多离散模型，@exr:man-iteration的雅可比迭代对它们收敛。`examples/A2/gershgorin`的圆盘只需把各行扫一遍即可得到：

```go file=examples/A2/gershgorin/gershgorin.go region=discs
discs := make([]Disc, n)
for i := 0; i < n; i++ {
    r := 0.0
    for j := 0; j < n; j++ {
        if j != i {
            r += cmplx.Abs(a[i][j])
        }
    }
    discs[i] = Disc{Center: a[i][i], Radius: r}
}
```

函数`Groups`随后把直接重叠或通过其他圆盘间接重叠的圆盘归为一组，并给出每组的特征值个数。

## 鲍尔-菲克定理

圆盘告诉我们$A$的特征值在哪里。第二个问题是：$A$变成$A + E$时，特征值会移动多远。如果$A$是对角的，$A + E$的圆盘立刻给出答案。如果$A$可对角化，我们先换基。

::: proposition prop:man-bauer-fike (鲍尔和菲克) {lean="none: the statement uses the condition number in the p-norms for p equal to 1, 2 and infinity, which this library does not have"}
设$A = V \Lambda V^{-1}$，其中$\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$，并设$p$为$1$、$2$或$\infty$。$A + E$的每个特征值$\mu$都满足
$$ \min_i |\mu - \lambda_i| \le \kappa_p(V) \, \lVert E \rVert_p . $$
:::

::: proof
如果$\mu$是$A$的特征值，则无需证明。否则$\Lambda - \mu I$可逆，且
$$ A + E - \mu I = V (\Lambda - \mu I) \left( I + K \right) V^{-1}, \qquad K = (\Lambda - \mu I)^{-1} V^{-1} E V . $$
这个矩阵是奇异的，所以$I + K$奇异，从而$-1$是$K$的特征值。由@prop:man-rho-norm，$1 \le \rho(K) \le \lVert K \rVert_p$。由@eq:man-norm-formulas，对角矩阵的$p$-范数为$\max_i |d_i|$，所以$\lVert (\Lambda - \mu I)^{-1} \rVert_p = 1 / \min_i |\mu - \lambda_i|$。于是$1 \le \kappa_p(V) \, \lVert E \rVert_p / \min_i |\mu - \lambda_i|$。
:::

对正规矩阵，可以取$V$为酉矩阵，于是$\kappa_2(V) = 1$：每个特征值最多移动$\lVert E \rVert_2$。对远离正规的矩阵，$\kappa(V)$很大；不可对角化的矩阵则根本没有$V$。@prop:jor-perturbation的若尔当块中，特征值$0$在大小为$|\varepsilon|$的扰动下会移动$|\varepsilon|^{1/n}$。@fig:man-bauer-fike比较了这两种情况。

::: figure fig:man-bauer-fike {fig=a2-man-bauer-fike width=0.95}
$A + E$的特征值，其中 60 个随机复$E$满足$\lVert E \rVert_2 = 10^{-4}$，涉及两个 8 阶矩阵。(a) $A = 0.3 C$，其中$C$为循环移位矩阵，此矩阵是正规的，$A + E$的特征值都落在$A$的八个特征值上。(b) $A = J_8(0)$：特征值$0$分裂成八个值，分布在大约以$(10^{-4})^{1/8} \approx 0.32$为半径的圆（虚线）附近。
:::

::: check chk:man-gershgorin
1. 画出$\begin{bmatrix} 4 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & -4 \end{bmatrix}$的吉尔辛格圆盘。每个圆盘包含多少个特征值？
2. $\begin{bmatrix} 3 & 1 & 1 \\ 1 & -4 & 2 \\ 0 & 1 & 2 \end{bmatrix}$可逆吗？
3. 一个正规矩阵的特征值为 1、2 和 3，且$\lVert E \rVert_2 = 0.1$。$A + E$的特征值在哪里？
:::
