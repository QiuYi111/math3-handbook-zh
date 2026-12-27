---
title: 不改变方向的指引
---

取开头图形的矩阵$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$，并与若干向量相乘：
$$ A\begin{bmatrix} 1 \\ 0 \end{bmatrix} = \begin{bmatrix} 4 \\ 2 \end{bmatrix}, \quad A\begin{bmatrix} 0 \\ 1 \end{bmatrix} = \begin{bmatrix} 1 \\ 3 \end{bmatrix}, \quad A\begin{bmatrix} 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 5 \\ 5 \end{bmatrix}, \quad A\begin{bmatrix} 1 \\ -2 \end{bmatrix} = \begin{bmatrix} 2 \\ -4 \end{bmatrix} . $$
前两幅图中的向量指向了新的方向。后两幅图中的向量是初始向量$A(1, 1) = 5(1, 1)$和$A(1, -2) = 2(1, -2)$的倍数。@fig:av-circle同时检验了所有方向。它在单位圆上每个点$\mathbf{v}$处画出向量$A\mathbf{v}$，并把它缩短，以便图中清晰可读。大多数点处，箭头不沿半径方向；而在四个点处，箭头正好落在半径上，这四个点是$(1, 1)$和$(1, -2)$的方向以及它们的相反方向。

::: figure fig:av-circle {fig=a1-av-circle width=0.6}
在单位圆上取$\mathbf{v}$的24个点，相邻两点相隔$15^\circ$；再取经过$(1, -2)$的直线上的两个点。在每个点处画一个箭头，表示$A\mathbf{v}$的方向，长度取$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$的五分之一。大多数箭头都不沿半径方向。在经过$(1, 1)$和$(1, -2)$的两条强调显示的直线上，箭头沿半径方向：在这些点处，$A\mathbf{v}$是$\mathbf{v}$的倍数。
:::

## 特征向量与特征值

::: definition def:eigenvector (特征向量)
设$A$为一个$n \times n$矩阵。向量$\mathbf{v}$在$\mathbb{R}^n$中是$A$的**特征向量**，如果$\mathbf{v} \neq \mathbf{0}$，且存在一个数$\lambda$使得
$$ A\mathbf{v} = \lambda \mathbf{v} . $$ {#eq:eig-equation}
:::

::: definition def:eigenvalue (特征值)
设$A$是$n \times n$矩阵。如果存在向量$\mathbf{v} \neq \mathbf{0}$，满足$A\mathbf{v} = \lambda\mathbf{v}$，那么数$\lambda$就是$A$的一个**特征值**。这样的$\mathbf{v}$是$A$对应于特征值$\lambda$的特征向量，（$\lambda$，$\mathbf{v}$）称为一个[特征对]{.idx}。
:::

“eigen”是德语词，意思是“自身的”：特征向量是保持自己所在直线不变的向量，它的特征值表示沿这条直线伸缩的倍数。负的特征值会使向量在其所在直线上反向，特征值为0时则会把它变成$\mathbf{0}$。对上面的矩阵$A$，$5$和$2$是特征值，对应的特征向量是$(1, 1)$和$(1, -2)$。

特征向量的任何非零倍数也是特征向量。如果$A\mathbf{v} = \lambda\mathbf{v}$，那么对每个数$c$，都有$A(c\mathbf{v}) = cA\mathbf{v} = \lambda (c\mathbf{v})$，而特征值$\lambda$不变。所以我们说，特征向量在相差一个非零倍数的意义下确定，通常选一个整数较小的倍数。

::: example ex:eig-diagonal (对角矩阵与三角矩阵)
对于对角矩阵$D$，若其对角线上的元素为$d_1, \dots, d_n$，那么标准基向量$\mathbf{e}_i$满足$D\mathbf{e}_i = d_i\mathbf{e}_i$。因此，每个$d_i$都是特征值，对应的特征向量是$\mathbf{e}_i$。对于单位矩阵，任意非零向量都是对应于$\lambda = 1$的特征向量；对于零矩阵，任意非零向量都是对应于$\lambda = 0$的特征向量。

上三角矩阵如$T = \begin{bmatrix} 2 & 5 \\ 0 & 3 \end{bmatrix}$满足$T\mathbf{e}_1 = 2\mathbf{e}_1$，所以2是特征值。它的第二个特征向量不是$\mathbf{e}_2$，因为$T\mathbf{e}_2 = (5, 3)$。试试$\mathbf{v} = (a, 1)$。此时$T\mathbf{v} = (2a + 5, 3)$，当$2a + 5 = 3a$时它等于$3\mathbf{v} = (3a, 3)$，也就是$a = 5$。所以$(5, 1)$是$\lambda = 3$的特征向量。@sec:characteristic-polynomial说明：三角矩阵的特征值总是其对角线上的元素。
:::

## 从图像中找特征向量

如果矩阵的作用可以直观看到，我们就可以不用计算，直接找出它的特征向量。@fig:eigen-gallery展示了平面的四种变换。

::: example ex:eig-gallery (平面的四种变换)
1. 投影到过$\mathbf{u} = (2, 1)$的直线$L$上的投影矩阵是$P = \tfrac15 \begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$。它保持$L$中的每个向量不变，所以$P\mathbf{u} = \mathbf{u}$：特征值为1。它把垂直直线上的每个向量都变成$\mathbf{0}$，所以$P(-1, 2) = \mathbf{0}$：特征值为0。
2. 关于同一条直线$L$的反射矩阵是$R = 2P - I = \tfrac15 \begin{bmatrix} 3 & 4 \\ 4 & -3 \end{bmatrix}$。它保持$\mathbf{u}$不变，所以1是特征值；它把$(-1, 2)$反向，即$R(-1, 2) = (1, -2)$，所以$-1$是特征值。
3. 剪切矩阵$S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$使每条水平线按其高度滑动：$S(x, y) = (x + y, y)$。$x$轴保持不动，所以$\mathbf{e}_1$是对应于$\lambda = 1$的特征向量。任何满足$y \neq 0$的向量都会横向移动，离开原来的直线。所以剪切只有一个特征向量方向，而不是两个。
4. 旋转$90^\circ$的矩阵是$Q = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$。它使每个非零向量都离开原来的直线，所以没有实特征向量，也没有实特征值。@sec:complex-eigenvalues会在复数中找到它的特征值。
:::

::: figure fig:eigen-gallery {fig=a1-eigen-gallery width=1}
四种变换的特征向量（用强调色标出），以及少数其他向量$\mathbf{x}$（用灰色标出）和它们的像。(a) 投影到直线$L$上：沿$L$方向的特征值为1，垂直方向的特征值为0。(b) 关于$L$的反射：特征值为1和$-1$。(c) 剪切：只有一个特征向量方向，特征值为1。(d) 旋转$90^\circ$：没有实特征向量。
:::

检验一个候选特征向量只需一项运算，检验一个候选特征值只需一个方程组。

::: example ex:eig-test (测试一个向量和一个数)
$(1, 2)$是$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$的特征向量吗？乘积为$A(1, 2) = (6, 8)$，它不是$(1, 2)$的倍数，因为$6/1 \neq 8/2$。所以不是。

$3$是$A$的特征值吗？我们需要求$A\mathbf{v} = 3\mathbf{v}$的非零解，也就是在$A - 3I = \begin{bmatrix} 1 & 1 \\ 2 & 0 \end{bmatrix}$条件下求$(A - 3I)\mathbf{v} = \mathbf{0}$的非零解。消元得到两个主元，所以唯一解是$\mathbf{v} = \mathbf{0}$，因此3不是特征值。对$\lambda = 5$来说，矩阵$A - 5I = \begin{bmatrix} -1 & 1 \\ 2 & -2 \end{bmatrix}$只有一个主元，特解$(1, 1)$就是我们已知的那个特征向量。
:::

第二个测试是下一节的思想：$\lambda$是一个特征值，当且仅当$A - \lambda I$的零空间非零。

## 基本性质

::: proposition prop:eig-zero-singular (零特征值)
方阵$A$有特征值0，当且仅当$A$不可逆。
:::

::: proof
0 是特征值当且仅当 $A\mathbf{v} = 0\mathbf{v} = \mathbf{0}$ 有解 $\mathbf{v} \neq \mathbf{0}$。由 @thm:invertible-elementary 知，这等价于 $A$ 不可逆。
:::

因此，“0不是$A$的特征值”也属于使$A$可逆的条件之一。

::: proposition prop:eig-powers (幂、逆与平移)
设$A\mathbf{v} = \lambda\mathbf{v}$，且$\mathbf{v} \neq \mathbf{0}$。再设$c$是一个数。则：

1. 对每个$k \ge 1$，$A^k\mathbf{v} = \lambda^k\mathbf{v}$；
2. $(A + cI)\mathbf{v} = (\lambda + c)\mathbf{v}$;
3. 如果$A$可逆，则$\lambda \neq 0$，并且$A^{-1}\mathbf{v} = \lambda^{-1}\mathbf{v}$。

所以$\mathbf{v}$是$A^k$的特征向量，是$A + cI$的特征向量，也是$A^{-1}$的特征向量，对应的特征值分别为$\lambda^k$、$\lambda + c$和$1/\lambda$。
:::

::: proof
1. 由$k$进行归纳。$k = 1$的情况是归纳假设。若$A^k\mathbf{v} = \lambda^k\mathbf{v}$，则$A^{k+1}\mathbf{v} = A(\lambda^k\mathbf{v}) = \lambda^k A\mathbf{v} = \lambda^{k+1}\mathbf{v}$。
2. $(A + cI)\mathbf{v} = A\mathbf{v} + c\mathbf{v} = (\lambda + c)\mathbf{v}$.
3. 由@prop:eig-zero-singular，$\lambda \neq 0$。在$A\mathbf{v} = \lambda\mathbf{v}$左边乘以$A^{-1}$，得到$\mathbf{v} = \lambda A^{-1}\mathbf{v}$，再除以$\lambda$。
:::

::: lean prop:eig-powers
:::

第一部分说明了特征向量为什么适用于反复进行的同一步过程。在特征向量上，做一百次$A$相当于乘以数$\lambda^{100}$。

::: remark rem:eig-other-spaces (线性映射的特征向量)
这个定义适用于任意向量空间上的线性映射$T \colon V \to V$：若向量$\mathbf{v} \neq \mathbf{0}$满足$T(\mathbf{v}) = \lambda\mathbf{v}$，它就是$T$的特征向量。如果你学过导数，可以考虑$\mathbb{R}$上所有具有任意阶导数的函数构成的向量空间$V$，并令$T(f) = f'$。函数$f(t) = e^{ct}$满足$f' = cf$，所以它是导数的特征向量，特征值为$c$。第九章将利用这一点来求解微分方程。
:::

::: pitfall pit:eig-zero-vector
零向量从不是特征向量，尽管对每个$\lambda$都有$A\mathbf{0} = \lambda\mathbf{0}$。如果允许零向量，那么每个数都会成为特征值。另一方面，特征值0是允许的：它表示某个非零向量被映成$\mathbf{0}$。
:::

::: pitfall pit:eig-row-operations
行变换会改变特征值。消元将$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$变为$U = \begin{bmatrix} 4 & 1 \\ 0 & 5/2 \end{bmatrix}$，其特征值为4和$\tfrac52$，而不是5和2。消元保持$A\mathbf{x} = \mathbf{b}$的解，但方程$A\mathbf{v} = \lambda\mathbf{v}$两边都有$\mathbf{v}$，对矩阵$A$单独进行行变换会破坏它。要在$A - \lambda I$上使用消元，绝不在$A$上使用。
:::

::: check chk:eig-eigenvectors
1. $(1, -1)$是$\begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$的特征向量吗？如果是，对应的特征值是多少？
2. 矩阵$A$满足$A\mathbf{v} = 3\mathbf{v}$。求$A^4\mathbf{v}$和$(A - 5I)\mathbf{v}$。
3. 不进行计算，给出关于$x$轴的反射的特征值和特征向量。
:::
