---
title: 舒尔补
---

外积形式@eq:luc-outer经过一步后得到矩阵$A_{22} - v w^{\mathsf T}/a_{11}$，分块形式@eq:luc-blocked则得到$A_{22} - L_{21} U_{12}$。两者是同一个对象——舒尔补，它解释了为何消元能保持矩阵的良好性质。

## 定义与块分解

::: definition def:luc-schur-complement (舒尔补)
设$A$是一个$n \times n$矩阵，其分块形式为
$$ A = \begin{pmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{pmatrix} , $$
具有阶数为$k$且可逆的$A_{11}$。$A_{11}$在$A$中的**舒尔补**是阶数为$n - k$的矩阵。
$$ S = A_{22} - A_{21} A_{11}^{-1} A_{12} . $$ {#eq:luc-schur}
:::

对于$k = 1$，块$A_{11}$是数$a_{11}$，而$S$是@eq:luc-outer的矩阵。

::: proposition prop:luc-schur-det (块消元)
设$A$、$A_{11}$和$S$如@def:luc-schur-complement所述。

1. $A = \begin{pmatrix} I & 0 \\ A_{21} A_{11}^{-1} & I \end{pmatrix} \begin{pmatrix} A_{11} & A_{12} \\ 0 & S \end{pmatrix}$，以及$\det A = \det A_{11} \cdot \det S$。
2. $A$可逆当且仅当$S$可逆，此时$A^{-1}$的块$(2, 2)$为$S^{-1}$。
3. 若不对主元进行消去，在$A$上运行$k$步且主元非零，那么这$k$步之后的活跃块是$S$。
:::

::: proof
1. 展开乘积：乘积的$(2, 1)$块是$A_{21} A_{11}^{-1} A_{11} = A_{21}$，而$(2, 2)$块是$A_{21} A_{11}^{-1} A_{12} + S = A_{22}$。第一个因子在块形式下是单位下三角矩阵，因此其行列式为1。第二个因子在块形式下是上三角矩阵，因此其行列式为$\det A_{11} \det S$。
2. 由第1部分可知，$\det A = 0$当且仅当$\det S = 0$。若两者均可逆，则$A^{-1}$是第二个因子的逆乘以第一个因子的逆。第二个因子的逆在块$(2, 2)$中为$S^{-1}$，在块$(2, 1)$中为0。第一个因子的逆为$\begin{pmatrix} I & 0 \\ -A_{21} A_{11}^{-1} & I \end{pmatrix}$。在乘积中，块$(2, 2)$为$0 \cdot 0 + S^{-1} I = S^{-1}$。
3. 消元的每一步都对活动块应用 @eq:luc-outer。经过 $k$ 步后得到
$$ A = \begin{pmatrix} L_{11} & 0 \\ L_{21} & I \end{pmatrix} \begin{pmatrix} U_{11} & U_{12} \\ 0 & \tilde{A}_{22} \end{pmatrix} , $$
其中$L_{11}$是单位下三角矩阵，$U_{11}$是上三角矩阵，其对角线上是$k$个非零主元，$\tilde{A}_{22}$是活跃块。比较各块：$A_{11} = L_{11} U_{11}$，因此$A_{11}$可逆，且$A_{12} = L_{11} U_{12}$、$A_{21} = L_{21} U_{11}$和$A_{22} = L_{21} U_{12} + \tilde{A}_{22}$。因此
$$ \tilde{A}_{22} = A_{22} - L_{21} U_{12} = A_{22} - (A_{21} U_{11}^{-1})(L_{11}^{-1} A_{12}) = A_{22} - A_{21} A_{11}^{-1} A_{12} = S . $$
:::

第3部分说明，消元过程与如何分组无关。可以一次消去一列，也可以一次消去一组$k$列（就像分块算法那样），剩下的矩阵相同。它还用行列式表示各主元。设$A_k$是阶数为$k$的前导块。由第1和第3部分可知，$\det A_k$是前$k$个主元的乘积，所以第$k$步的主元是$\det A_k / \det A_{k - 1}$。Wilkinson（威氏）建立的界@eq:luc-complete-bound就以这个公式为基础。

取矩阵
$$ A = \begin{pmatrix} 2 & 1 & 1 \\ 4 & 3 & 3 \\ 8 & 7 & 9 \end{pmatrix} . $$
$a_{11} = 2$处的舒尔补是
$$ S_1 = \begin{pmatrix} 3 & 3 \\ 7 & 9 \end{pmatrix} - \frac{1}{2} \begin{pmatrix} 4 \\ 8 \end{pmatrix} \begin{pmatrix} 1 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 3 & 5 \end{pmatrix} , $$
此时$\det S_1 = 2$，因此$\det A = 2 \cdot 2 = 4$。取$k = 2$时，块$A_{11} = \begin{pmatrix} 2 & 1 \\ 4 & 3 \end{pmatrix}$有$A_{11}^{-1} \begin{pmatrix} 1 \\ 3 \end{pmatrix} = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$，其舒尔补为$S_2 = 9 - (8, 7) \cdot (0, 1)^{\mathsf T} = 2$。它也是$S_1$中元素1（即第一个元素）的舒尔补，即$5 - 3 \cdot 1 = 2$。测试`TestSchur`会同时计算这两个舒尔补和行列式。

## 舒尔补保持的内容

::: theorem thm:luc-schur-spd (正定矩阵的舒尔补)
设$A$为对称正定矩阵，其块形式如@def:luc-schur-complement所示。则$A_{11}$为正定矩阵，因此可逆，且舒尔补$S$为对称正定矩阵。
:::

::: proof
对于长度为$k$的$x \ne 0$，$x^{\mathsf T} A_{11} x$是$A$在向量$(x, 0)$处的二次型，因此它是正的。由于$A$是对称的，故有$A_{21} = A_{12}^{\mathsf T}$，且$S^{\mathsf T} = A_{22}^{\mathsf T} - A_{12}^{\mathsf T} A_{11}^{-\mathsf T} A_{21}^{\mathsf T} = S$。设$y \ne 0$的长度为$n - k$，并令$x = -A_{11}^{-1} A_{12} y$。则
$$ \begin{pmatrix} x \\ y \end{pmatrix}^{\mathsf T} A \begin{pmatrix} x \\ y \end{pmatrix} = x^{\mathsf T} A_{11} x + 2 x^{\mathsf T} A_{12} y + y^{\mathsf T} A_{22} y = y^{\mathsf T} A_{21} A_{11}^{-1} A_{12} y - 2 y^{\mathsf T} A_{21} A_{11}^{-1} A_{12} y + y^{\mathsf T} A_{22} y , $$
这就是$y^{\mathsf T} S y$。向量$(x, y)$不为0，所以$y^{\mathsf T} S y > 0$。
:::

由$k = 1$可知，该定理再次给出了Cholesky分解的存在性（@thm:cholesky）：主元$a_{11}$为正，舒尔补正定，其余部分由归纳法完成。所以在正定矩阵上不用选主元的消去法不会失败，每个主元都为正。测试`TestSchur`对阶数为12的随机正定矩阵，对每个$k$都验证了这一点。

对角占优的情形也一样。C1证明了，一步消元后按行严格对角占优仍然成立（@thm:dls-diagonal-dominance）。

::: proposition prop:luc-dominance-kept (对角占优矩阵的舒尔补)
若$A$按行严格对角占优，则对每个$k$，块$A_{11}$可逆，且$A_{11}$的舒尔补仍按行严格对角占优。按列也成立。
:::

::: proof
由@thm:dls-diagonal-dominance可知，不用选主元的消去法运行$k$步且主元非零，每个活跃块都按行严格对角占优。由@prop:luc-schur-det的第3部分可知，$A_{11}$可逆，且$k$步后的活跃块为$S$。按列的情形，对此结论应用于$A^{\mathsf T}$：$A_{11}^{\mathsf T}$在$A^{\mathsf T}$中的舒尔补为$A_{22}^{\mathsf T} - A_{12}^{\mathsf T} A_{11}^{-\mathsf T} A_{21}^{\mathsf T} = S^{\mathsf T}$。
:::

@sec:spm-nested-dissection的多前端方法沿树结构传递Schur补，域分解则在接口上求解Schur补系统。

::: check chk:luc-schur
1. 计算$a_{11} = 4$在$\begin{pmatrix} 4 & 2 \\ 2 & 5 \end{pmatrix}$中的舒尔补，并由此求出行列式。
2. 为何对称矩阵的舒尔补也是对称的？
3. 如果阶数为5的$A$正定，那么不用选主元的消去法有几个主元为正？
:::
