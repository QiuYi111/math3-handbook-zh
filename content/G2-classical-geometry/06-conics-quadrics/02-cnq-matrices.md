---
title: 圆锥曲线作为二次方程
---

@sec:cnq-conics中的每个圆锥曲线都是次数为$2$的多项式的零点集，例如$x^2/a^2 + y^2/b^2 - 1$。现在我们从多项式出发。关于$x = (x_1, x_2)$的次数为$2$的实系数多项式具有如下形式：
$$ q(x) = a_{11} x_1^2 + 2 a_{12} x_1 x_2 + a_{22} x_2^2 + 2 b_1 x_1 + 2 b_2 x_2 + c = x^{\mathsf T} A x + 2 b^{\mathsf T} x + c , $$
其中$A = (a_{ij}) \ne 0$是对称矩阵，$b = (b_1, b_2)$是向量，$c$是数。因子$2$使下面的公式更简短。二次部分$x^{\mathsf T} A x$是@def:quadratic-form意义下的二次型。

本章中，圆锥曲线是这样的多项式$q$，差一个非零因子：$q$和$\lambda q$给出同一个圆锥曲线。集合$Z(q) = \{x \in \mathbb{R}^2 : q(x) = 0\}$是它的点集。两个圆锥曲线可以有相同的点集。多项式$x_1^2 + x_2^2 + 1$和$x_1^2 + 1$的点集都是空集，但它们是不同的圆锥曲线。在$\mathbb{C}$上，它们的点集不同。

## 二次曲线的矩阵

给点$x$添上第三个坐标$1$，并写出$\hat x = (x_1, x_2, 1)$，如同@sec:graphics中的仿射矩阵那样。

::: definition def:cnq-conic-matrix (二次曲线的矩阵)
**圆锥曲线的矩阵**$q(x) = x^{\mathsf T} A x + 2 b^{\mathsf T} x + c$是对称的$3 \times 3$矩阵
$$ \hat A = \begin{pmatrix} A & b \\ b^{\mathsf T} & c \end{pmatrix} = \begin{pmatrix} a_{11} & a_{12} & b_1 \\ a_{12} & a_{22} & b_2 \\ b_1 & b_2 & c \end{pmatrix} . $$
:::

::: lean def:cnq-conic-matrix
:::

展开相乘以验证$q(x) = \hat x^{\mathsf T} \hat A \hat x$。因此，$q$是$\hat A$的二次型在$\mathbb{R}^3$上限制到平面$x_3 = 1$的限制。第九章使用整个二次型，得到@def:pmap-projective-conic的射影圆锥曲线。

::: example ex:cnq-matrix (一个矩阵)
二次曲线 $q = x^2 - xy - 2y^2 + x + 4y - 2$ 有
$$ A = \begin{pmatrix} 1 & -1/2 \\ -1/2 & -2 \end{pmatrix} , \qquad \hat A = \begin{pmatrix} 1 & -1/2 & 1/2 \\ -1/2 & -2 & 2 \\ 1/2 & 2 & -2 \end{pmatrix} . $$
这里$\det A = -9/4$，$\det \hat A = 0$。确实$q = (x - 2y + 2)(x + y - 1)$，所以$Z(q)$是一对相交于$(0, 1)$的直线。向量$(0, 1, 1)$位于$\hat A$的零空间中。
:::

## 坐标变换

设$x = M x' + t$是一个仿射映射，可逆矩阵为$M$。在加上$1$之后，它成为$\hat x = \hat M \hat x'$，其中
$$ \hat M = \begin{pmatrix} M & t \\ 0 & 1 \end{pmatrix} . $$
所以 $q(M x' + t) = \hat x'^{\mathsf T} (\hat M^{\mathsf T} \hat A \hat M) \hat x'$。在新坐标系中，二次曲线的矩阵为
$$ \hat A' = \hat M^{\mathsf T} \hat A \hat M , \qquad \text{with the quadratic part} \qquad A' = M^{\mathsf T} A M . $$ {#eq:cnq-change}
新矩阵与旧矩阵合同（@def:form-congruent）。根据西尔维斯特惯性定律（@thm:form-sylvester），$A'$与$A$具有相同的符号差，$\hat A'$与$\hat A$具有相同的符号差。行列式乘以一个正因子：$\det \hat A' = (\det M)^2 \det \hat A$和$\det A' = (\det M)^2 \det A$。

平移$x = x' + t$将线性部分变为$A t + b$，常数项变为$q(t)$。若$A$可逆，则点$t = -A^{-1} b$消去线性部分。它是二次曲线的中心，且$q(t + x') = x'^{\mathsf T} A x' + q(t)$。若$\det A = 0$，则可能没有中心：抛物线$x_1^2 - x_2$就没有中心。

## 退化圆锥曲线

::: definition def:cnq-degenerate (退化圆锥曲线)
如果对两个复系数多项式$\ell_1$、$\ell_2$，有$q = \ell_1 \ell_2$，其中两个多项式的次数为$1$，那么二次型$q$称为**退化二次曲线**。否则$q$是非退化的。
:::

::: lean def:cnq-degenerate
:::

退化的圆锥曲线包括两条相交直线$x^2 - y^2 = (x - y)(x + y)$、两条平行直线$x^2 - 1$和一条重合直线$x^2$。它们还包括$x^2 + y^2 = (x + iy)(x - iy)$（只有一个实点$0$），以及$x^2 + 1 = (x + i)(x - i)$（没有实点）。

::: proposition prop:cnq-degenerate-det (退化圆锥曲线与行列式) {lean="none: this library has not stated it yet"}
二次曲线$q$退化当且仅当$\det \hat A = 0$。
:::

::: proof
设$q = \ell_1 \ell_2$，其中$\ell_k(x) = u_k^{\mathsf T} \hat x$，$u_k \in \mathbb{C}^3$为向量。则
$$ q(x) = \hat x^{\mathsf T} u_1 u_2^{\mathsf T} \hat x = \hat x^{\mathsf T} \tfrac12 (u_1 u_2^{\mathsf T} + u_2 u_1^{\mathsf T}) \hat x . $$
以这种方式给出$q$的对称矩阵是$\hat A$，因为$\hat A$的元素就是$q$的系数。因此$\hat A = \frac12 (u_1 u_2^{\mathsf T} + u_2 u_1^{\mathsf T})$的秩至多为$2$，且$\det \hat A = 0$。

反过来，设$\hat A w = 0$，其中$w \ne 0$是实向量。若$w_3 \ne 0$，把$w$缩放为$w = (p, 1)$，并作平移$x = p + x'$。其矩阵$\hat M$的最后一列是$w$，所以$\hat A' = \hat M^{\mathsf T} \hat A \hat M$的最后一列是$\hat M^{\mathsf T} \hat A w = 0$。因此$q(p + x') = x'^{\mathsf T} A x'$，这是一个二次型$\alpha x_1'^2 + 2 \beta x_1' x_2' + \gamma x_2'^2$。若$\alpha \ne 0$，它是$\alpha (x_1' - r_1 x_2')(x_1' - r_2 x_2')$，其中$r_1$、$r_2$是$\alpha r^2 + 2 \beta r + \gamma$的两个复根。若$\alpha = 0$，它是$x_2' (2 \beta x_1' + \gamma x_2')$。

若$w_3 = 0$，则$w = (v, 0)$具有$v \ne 0$、$A v = 0$和$b^{\mathsf T} v = 0$。选取一个可逆的$M$，其第二列是$v$，并使用$x = M x'$。现在$\hat A'$的第二行和第二列均为零，因此$q$与$x_2'$无关。它是关于一个变量的多项式$\alpha x_1'^2 + 2 \beta x_1' + \gamma$，且具有$\alpha \ne 0$，因为$A' \ne 0$。在$\mathbb{C}$上，它是$\alpha (x_1' - r_1)(x_1' - r_2)$。在两种情况下，$q$都是两个次数为$1$的因式的乘积，坐标变换保持这一性质。
:::

证明显示了更多内容。在第一种情况下，$Z(q)$是两条过$p$的实直线，一条过$p$的直线，或仅是点$p$，这取决于判别式$\beta^2 - \alpha\gamma$是正、零还是负。在第二种情况下，$Z(q)$是两条平行线、一条直线，或为空集。因此，退化圆锥曲线的实点最多位于两条实直线上。

::: check chk:cnq-matrices
1. 写出二次曲线$2xy - 4x + 6y - 1$的矩阵$\hat A$。
2. 二次曲线$x^2 + 4xy + 4y^2 - 1$是否退化？描述它的点。
3. 平移把$x$变为$x + t$。$\det \hat A$如何变化？
:::
