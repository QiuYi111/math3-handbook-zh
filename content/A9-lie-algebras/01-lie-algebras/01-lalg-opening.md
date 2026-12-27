---
title: 不满足结合律的乘积
---

## 叉积

@def:cross-product的叉积把两个$\mathbb{R}^3$中的向量映到第三个向量。由@prop:cross-rules，它是双线性的，并且是反交换的：$\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$，特别地$\mathbf{u} \times \mathbf{u} = \mathbf{0}$。在标准基上，它给出
$$ \mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{e}_3, \qquad \mathbf{e}_2 \times \mathbf{e}_3 = \mathbf{e}_1, \qquad \mathbf{e}_3 \times \mathbf{e}_1 = \mathbf{e}_2 . $$ {#eq:lalg-cross-basis}

但 $\mathbf{e}_1 \times (\mathbf{e}_1 \times \mathbf{e}_2) = -\mathbf{e}_2$，而 $(\mathbf{e}_1 \times \mathbf{e}_1) \times \mathbf{e}_2 = \mathbf{0}$。所以乘积不具备结合律。

有一个较弱的规则成立。A1 在@exr:double-cross中证明了$\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) = (\mathbf{u} \cdot \mathbf{w})\mathbf{v} - (\mathbf{u} \cdot \mathbf{v})\mathbf{w}$。把这个式子写三遍，每遍把字母循环移位，然后相加。右边的六个项两两抵消，因为点积是对称的。所以
$$ \mathbf{u} \times (\mathbf{v} \times \mathbf{w}) + \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) + \mathbf{w} \times (\mathbf{u} \times \mathbf{v}) = \mathbf{0} . $$ {#eq:lalg-cross-jacobi}

这就是雅可比恒等式。

## 两个矩阵的交换子

设$X$和$Y$是域上的$n \times n$矩阵，令$[X, Y] = XY - YX$。这个乘积是双线性的，并且$[X, X] = 0$、$[Y, X] = -[X, Y]$。雅可比恒等式也成立。展开$[X, [Y, Z]] = XYZ - XZY - YZX + ZYX$以及它的两个循环移位：由$X$、$Y$、$Z$组成的每个三元乘积都带正、负号各出现一次，所以总和为$0$。这个乘积也不满足结合律。取
$$ e = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}, \qquad h = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad f = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix} . $$ {#eq:lalg-efh}
那么$[e, f] = h$和$[e, h] = -2e$。所以$[e, [e, f]] = -2e$，而$[[e, e], f] = 0$。矩阵$e$、$h$、$f$张成迹为$0$的矩阵。

## 小角度旋转

设
$$ L_1 = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & -1 \\ 0 & 1 & 0 \end{bmatrix}, \qquad L_2 = \begin{bmatrix} 0 & 0 & 1 \\ 0 & 0 & 0 \\ -1 & 0 & 0 \end{bmatrix}, \qquad L_3 = \begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix} . $$ {#eq:lalg-l-matrices}
在第二个和第三个坐标构成的平面上，$L_1$的作用是@ex:dyn-exp-examples的矩阵$J$，并且把$\mathbf{e}_1$映为零。所以矩阵指数（@def:matrix-exponential）$e^{tL_1}$是绕$x$轴旋转角度$t$。同样地，$e^{tL_2}$和$e^{tL_3}$分别绕$y$轴和$z$轴旋转。它们的乘积给出$L_1 L_2 = E_{21}$和$L_2 L_1 = E_{12}$，其中$E_{ij}$是在第$(i, j)$位为$1$的矩阵单位。所以$[L_1, L_2] = E_{21} - E_{12} = L_3$，同样地$[L_2, L_3] = L_1$和$[L_3, L_1] = L_2$。这些是叉积的规则@eq:lalg-cross-basis，只是用$L_i$代替了$\mathbf{e}_i$。

现在比较两个小旋转的两种顺序。将$e^{tX}$和$e^{tY}$的级数相乘，并保留到$t^2$项：
$$ e^{tX} e^{tY} = I + t(X + Y) + t^2 \left( \tfrac12 X^2 + XY + \tfrac12 Y^2 \right) + t^3 (\dots) . $$
乘积$e^{tY} e^{tX}$包含相同的项，只是把$XY$换成了$YX$。所以两者之差为$t^2 [X, Y]$加上$t^3$阶的项。当$X = L_1$和$Y = L_2$时，第一项是$t^2 L_3$，它是绕$z$轴旋转的第一步，如@fig:lalg-opening所示。第1.8节控制$t^3$阶的项（@prop:lalg-group-commutator）。

## 本卷的问题

三个产品表现出相同的两条规则。第1.2节将它们作为公理。哪些矩阵空间在括号运算下是封闭的？其中哪些不能被分割成更小的部分，而其他部分又如何分解？第九章在$\mathbb{C}$中给出了答案。它列出了有限维的单李代数，而经典代数填满了其四个无限族。

::: check chk:lalg-opening
1. 计算 $\mathbf{e}_2 \times (\mathbf{e}_2 \times \mathbf{e}_3)$ 和 $(\mathbf{e}_2 \times \mathbf{e}_2) \times \mathbf{e}_3$。
2. 对于矩阵@eq:lalg-efh，计算$[h, f]$。
3. 两个方阵的乘积 $XY + YX$ 是否具有反对称性？
:::
