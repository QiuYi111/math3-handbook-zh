---
title: 舒尔定理
---

第四章把每个复算子化为上三角形式（@thm:inv-triangularization），但它给出的基可能离标准正交相差很远。在内积空间中，我们希望三角形式的标准正交基。这时基变换是酉矩阵，它保持长度和角度。Issai Schur 在1909年证明，两者总能兼得[@schur1909]。

## 定理

::: definition def:spec-schur-form (施尔形式)
设$A$是复$n \times n$矩阵。$A$的**Schur形**是上三角矩阵$T$，满足$A = QTQ^*$，其中$Q$是酉矩阵。分解式$A = QTQ^*$是$A$的[Schur分解]{.idx}。
:::

::: lean def:spec-schur-form
:::

Schur形的对角线上是$A$的特征值，每个出现的次数等于它的代数重数，因为$T$与$A$相似。

::: theorem thm:spec-schur (舒尔定理)
设$T$是有限维复内积空间$V$上的算子。则$V$有一组标准正交基，使$T$在该基下的矩阵为上三角矩阵。每个复方阵都有Schur形。
:::

::: proof
由@thm:inv-triangularization，$V$有基$v_1, \dots, v_n$，使$T$在该基下的矩阵为上三角矩阵。这意味着每个子空间$V_j = \operatorname{span}(v_1, \dots, v_j)$在$T$下不变。对$v_1, \dots, v_n$做Gram-Schmidt过程（@alg:cip-gram-schmidt）。得到标准正交基$e_1, \dots, e_n$，对每个$j$有$\operatorname{span}(e_1, \dots, e_j) = V_j$。则$Te_j$属于$TV_j \subseteq V_j$，所以$Te_j$是$e_1, \dots, e_j$的线性组合。因此$T$在基$e$下的矩阵为上三角矩阵。对于矩阵$A$，取$T$为$\mathbb{C}^n$上的映射$x \mapsto Ax$，并令$Q$的列为$e_1, \dots, e_n$。则$Q$是酉矩阵，$Q^*AQ$是上三角矩阵。
:::

::: lean thm:spec-schur
:::

证明只用到@def:inv-flag的旗形$V_1 \subset \dots \subset V_n$。Gram-Schmidt过程保持旗形中的每个子空间，而不变旗形在任何与之相容的基下都给出三角矩阵。

::: example ex:spec-schur-2 (二阶Schur形)
设$A = \begin{pmatrix} 1 & 1 \\ -1 & 3 \end{pmatrix}$。它的特征多项式为$\lambda^2 - 4\lambda + 4 = (\lambda - 2)^2$，$A - 2I = \begin{pmatrix} -1 & 1 \\ -1 & 1 \end{pmatrix}$有特征向量$(1, 1)$。令$q_1 = (1, 1)/\sqrt2$，并用$q_2 = (-1, 1)/\sqrt2$将它补全。则$Aq_1 = 2q_1$，$Aq_2 = (0, 4)/\sqrt2$，并且
$$ Q^*AQ = \begin{pmatrix} \langle q_1, Aq_1 \rangle & \langle q_1, Aq_2 \rangle \\ \langle q_2, Aq_1 \rangle & \langle q_2, Aq_2 \rangle \end{pmatrix} = \begin{pmatrix} 2 & 2 \\ 0 & 2 \end{pmatrix} . $$
矩阵$A$不可对角化，但仍有Schur形。
:::

对于二阶矩阵，这就是全部方法：取一个单位特征向量，补成一组标准正交基。对于更大的矩阵，证明重复这一步。取单位特征向量$q_1$，补成酉矩阵$Q_1$，得到$Q_1^*AQ_1 = \begin{pmatrix} \lambda_1 & * \\ 0 & A_1 \end{pmatrix}$。然后对阶数为$n - 1$的块$A_1$继续做。

## 舒尔形式所保持的内容

酉基变换保持Frobenius范数。由$\lVert A \rVert_F^2 = \operatorname{tr}(A^*A)$和$(QTQ^*)^*(QTQ^*) = QT^*TQ^*$，矩阵$A$与$T$的$A^*A$的迹相同。所以
$$ \lVert A \rVert_F^2 = \sum_{j} |\lambda_j|^2 + \sum_{j < k} |t_{jk}|^2 . $$ {#eq:spec-schur-norm}
对角线上的元素是特征值；对角线以上的部分衡量$A$在标准正交基下离对角矩阵有多远。@fig:spec-schur展示了一个随机矩阵及其Schur形。

::: figure fig:spec-schur {fig=a2-spec-schur width=0.9}
一个阶数为6的随机复矩阵$A$及其Schur形式$T$。单元格的深浅表示元素的模，两个网格使用相同的刻度。$T$中对角线以下的单元格为零，对角线（轮廓线所示）包含特征值，从模最大到模最小排列。两个网格中模的平方和相等。
:::

数值线性代数中的QR算法计算Schur形，求特征值的程序都用它。C1研究它。有实特征值的实矩阵有实Schur形，其中$Q$是正交矩阵；在$\mathbb{R}$上的证明相同。有非实特征值的实矩阵没有实三角形式。@sec:spec-real-normal对正规矩阵讨论这种情形。

::: check chk:spec-schur
求$A = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$的舒尔形式。
:::
