---
title: 重数
---

矩阵
$$ 2I = \begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix} \quad\text{and}\quad J = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix} $$
它们有相同的特征多项式$(\lambda - 2)^2$。对于$2I$，每个非零向量都是特征向量，特征子空间$E_2$是整个平面。对于$J$，矩阵$J - 2I = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$的秩为1，$E_2$只是$x$轴。该多项式把特征值2计了两次，但$J$只有一个特征向量方向，而不是两个。@fig:shear-defective显示了这一区别。本节给这两个计数起名，并对它们进行比较。

::: figure fig:shear-defective {fig=a1-shear-defective}
从单位圆上的点$\mathbf{x}$出发，沿各自的像向量画箭头，箭头长度取该向量的四分之一。（a）对于$2I$，每根箭头都从原点笔直向外：每个方向都是特征向量的方向。（b）对于$J = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$，坐标轴上方的箭头向右倾，下方的箭头向左倾，只有$x$轴上的两个点，其箭头与自身方向一致。
:::

## 两个计数

::: definition def:algebraic-multiplicity (代数重数)
设$\lambda$是$n \times n$矩阵$A$的特征值。$\lambda$的**代数重数**是使$(t - \lambda)^m$整除$p_A(t)$的最大$m$。它等于$\lambda$作为特征多项式的根出现的次数。
:::

::: definition def:geometric-multiplicity (几何重数)
矩阵$A$的特征值$\lambda$的**几何重数**是其特征空间的维数，即$\dim E_\lambda = n - \operatorname{rank}(A - \lambda I)$。
:::

本节中，我们用$t$表示$p_A$的变量，以便$\lambda$保持为一个固定特征值。

::: example ex:eig-multiplicities (计数两者)
1. 对于$2I$，特征值2的代数重数为2，几何重数为2。
2. 对于$J$，特征值2的代数重数为2，几何重数为1。
3. 对于$B = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$中的@ex:eig-eigenspaces-b，结合$p_B(t) = (t - 1)^2(t - 4)$，特征值1的代数重数和几何重数都等于2，特征值4的代数重数和几何重数都等于1。
4. 对于$M = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$，迹为4，行列式为4，所以$p_M(t) = t^2 - 4t + 4 = (t - 2)^2$。则$M - 2I = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$的秩为1。特征值2的代数重数为2，几何重数为1，对应$E_2$通过$(1, -1)$的直线。$M$中的元素最初看起来并不显示这一点。
:::

在每个例子中，几何重数最多等于代数重数。这总是成立的。

::: theorem thm:multiplicity-bound (几何最多是代数的)
设$\lambda$是$n \times n$矩阵$A$的特征值。则
$$ 1 \le \dim E_\lambda \le \text{(algebraic multiplicity of } \lambda) . $$ {#eq:eig-multiplicity-bound}
:::

::: proof
第一个不等式成立，因为特征值必有特征向量，所以$E_\lambda \neq \{\mathbf{0}\}$。

对于第二个不等式，设$g = \dim E_\lambda$，并设$\mathbf{v}_1, \dots, \mathbf{v}_g$是$E_\lambda$的一个基。按第5章的结论，将它扩充为$\mathbb{R}^n$的基$\mathbf{v}_1, \dots, \mathbf{v}_n$，并令$P$以这些向量为列。则$P$可逆，我们来看$M = P^{-1}AP$。对于$j \le g$，$M$的第$j$列是
$$ P^{-1}A\mathbf{v}_j = P^{-1}(\lambda\mathbf{v}_j) = \lambda P^{-1}\mathbf{v}_j = \lambda\mathbf{e}_j , $$
因为 $P\mathbf{e}_j = \mathbf{v}_j$。所以 $M$ 的前 $g$ 列是 $I$ 的前 $g$ 列的 $\lambda$ 倍：
$$ M = \begin{bmatrix} \lambda I_g & X \\ 0 & Y \end{bmatrix} $$
其中$g \times (n - g)$块是$X$，另有一个方块$Y$。矩阵$tI - M$的第一列是$(t - \lambda)\mathbf{e}_1$。按@prop:cofactor-expansion沿这一列展开$\det(tI - M)$，得到$(t - \lambda)$乘以删去第1行和第1列后的矩阵的行列式；后者形式相同，只是用$g - 1$代替$g$。经过$g$步后，
$$ \det(tI - M) = (t - \lambda)^g \det(tI - Y) . $$
（这是关于@exr:block-triangular的块三角矩阵的规则。）由@prop:similar-charpoly得$p_A(t) = p_M(t) = (t - \lambda)^g \det(tI - Y)$。所以$(t - \lambda)^g$整除$p_A$，代数重数至少为$g$。
:::

::: lean thm:multiplicity-bound
:::

## 回到对角化

当$p_A$是实线性因子的乘积时，代数重数之和等于次数$n$。此时，该界限提供了逐个检验对角化的判据。

::: corollary cor:eig-diagonalizable-multiplicities (可对角化意味着没有缺口)
设$A$是$n \times n$矩阵，其特征多项式是实一次因式的乘积，$p_A(t) = (t - \lambda_1)^{m_1} \cdots (t - \lambda_k)^{m_k}$，其中各$\lambda_i$互不相同。则$A$可对角化，当且仅当对每个$i$，都有$\dim E_{\lambda_i} = m_i$。
:::

::: proof
次数给出$m_1 + \dots + m_k = n$。由@thm:multiplicity-bound，对每个$i$都有$\dim E_{\lambda_i} \le m_i$，所以
$$ \sum_i \dim E_{\lambda_i} \le \sum_i m_i = n , $$
当且仅当每个$\dim E_{\lambda_i} = m_i$时成立等号。由@thm:diagonalizable-criterion可知，等号成立的条件是$A$可对角化。
:::

不能对角化的矩阵称为[缺陷矩阵]{.idx}。由推论可知，特征值均为实数的缺陷矩阵必有一个重复特征值，且其特征空间过小。代数重数为1的特征值从不会造成问题，因为此时$1 \le \dim E_\lambda \le 1$。

::: example ex:eig-family (一个矩阵族)
设$J_a = \begin{bmatrix} 2 & a \\ 0 & 2 \end{bmatrix}$，其中$a$是一个数。对每个$a$，都有$p_{J_a}(t) = (t - 2)^2$。若$a = 0$，则$J_0 = 2I$是对角矩阵。若$a \neq 0$，则$J_a - 2I = \begin{bmatrix} 0 & a \\ 0 & 0 \end{bmatrix}$的秩为1，几何重数为1，且$J_a$是缺陷矩阵。因此，在所有实数中，只有一个值$a$能使矩阵可对角化。

现在改换另一角：$K_\varepsilon = \begin{bmatrix} 2 & 1 \\ 0 & 2 + \varepsilon \end{bmatrix}$。当$\varepsilon \neq 0$时，特征值2和$2 + \varepsilon$互不相同，因此由@cor:distinct-eigenvalues可知$K_\varepsilon$可对角化，其特征向量为$(1, 0)$和$(1, \varepsilon)$。当$\varepsilon \to 0$时，第二个特征向量变为第一个，特征向量构成的基坍缩到一条直线上。
:::

::: remark rem:eig-jordan (取代对角形式的是什么)
缺陷矩阵虽然不能化为对角矩阵，但可以化为近似对角矩阵。每个特征多项式能完全分解的方阵都与一个约当标准型相似；约当标准型是块对角矩阵，其各块形如$J$[@axler2024，第8章]。每个块在对角线上有一个特征值，并且除第一个对角元素外，每个对角元素上方都是1。线性代数第二卷将证明这一点。在本书中，你将在第9章再次遇到缺陷矩阵，它们能产生微分方程中形如$t e^{\lambda t}$的解。
:::

::: pitfall pit:eig-repeated-not-defective
特征值重复并不一定使矩阵成为缺陷矩阵。矩阵$B$有重复特征值1，但却是可对角化的。你必须计算$\operatorname{rank}(A - \lambda I)$才能知道。
:::

::: pitfall pit:eig-count-roots
使用迹和行列式时，要把根按其重数计入。对于$J$，特征值“相加等于迹”是指$2 + 2 = 4$，而非$2 = 4$。
:::

::: check chk:eig-multiplicities
1. 求$\begin{bmatrix} 3 & 1 & 0 \\ 0 & 3 & 0 \\ 0 & 0 & 3 \end{bmatrix}$的每个特征值的两种重数。该矩阵可对角化吗？
2. $5 \times 5$矩阵的一个特征值，其代数重数为2。它的几何重数可能等于多少？
3. 对于哪些数$b$，$\begin{bmatrix} 1 & b \\ 0 & 4 \end{bmatrix}$是可对角化的？
:::
