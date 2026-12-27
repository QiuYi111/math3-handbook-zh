---
title: 乘积法则
---

行列式不满足和的性质（@pit:det-sum），但满足积的性质。在证明这一点之前，我们先回答本章的第一个问题：哪些矩阵的行列式非零？

## 可逆矩阵

::: theorem thm:det-invertible (行列式决定可逆性)
一个方阵$A$可逆当且仅当$\det A \neq 0$。
:::

::: proof
高斯-约旦消元法把$A$化为最简阶梯形$R$，由@thm:det-elimination，$\det A$是$\det R$的某个非零倍数。如果$A$可逆，那么由@thm:invertible-elementary得$R = I$，且$\det A \neq 0$。如果$A$不可逆，那么$R \neq I$，所以$R$有一行全为零，故$\det R = 0$，进而$\det A = 0$。
:::

这为@thm:invertible-matrix的陈述列表增加了第八条：$A$可逆当且仅当$\det A \neq 0$。满足$\det A = 0$的矩阵称为[奇异]{.idx}。

从$A$的行也能得到一种理解。如果$\det A = 0$，这些行构成的平行六面体是扁的，映射$\mathbf{x} \mapsto A\mathbf{x}$把整个空间压进一个更小的空间，如@fig:singular-flat所示。这正是第一章承诺检验的问题：对于$\mathbb{R}^n$中的$n$个向量$\mathbf{v}_1, \dots, \mathbf{v}_n$，它们张成$\mathbb{R}^n$当且仅当以这些向量为列的矩阵$A$满足$\det A \neq 0$。确实，它们张成$\mathbb{R}^n$当且仅当对每个$\mathbf{b}$，$A\mathbf{x} = \mathbf{b}$都有解；对于方阵，这又当且仅当其阶梯形有$n$个主元，也就是$A$可逆。由@prop:det-transpose，把向量作为行时这个检验也成立。

::: figure fig:singular-flat {fig=a1-singular-flat width=0.95}
奇异矩阵会压扁空间。（a）单位立方体。（b）在$A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix}$作用下的像，其第三列是前两列之和，因此$\det A = 0$。立方体的像是一个位于列向量张成平面内的平坦六边形，体积为0。
:::

## 乘积法则

::: theorem thm:det-product (乘积法则)
对于$n \times n$矩阵$A$和$B$，
$$ \det(AB) = \det A \, \det B . $$
如果$A$可逆，则$\det(A^{-1}) = 1 / \det A$。
:::

::: proof
首先设$A = E$为初等矩阵。由@prop:row-operation-product，$EB$是对$B$作$E$所对应的行变换得到的。该行变换把行列式乘以$-1$、乘以$c$或乘以$1$，由@eq:det-elementary，这等于$\det E$。所以$\det(EB) = \det E \det B$。

现在设$A$可逆。由@thm:invertible-elementary，$A = E_1 E_2 \cdots E_k$，其中$E_i$是初等矩阵。把第一种情况应用$k$次：
$$ \det(AB) = \det E_1 \det(E_2 \cdots E_k B) = \dots = \det E_1 \cdots \det E_k \det B . $$
对$B = I$作同样的步骤，得到$\det A = \det E_1 \cdots \det E_k$。所以$\det(AB) = \det A \det B$。

最后，设$A$为奇异矩阵。则$AB$也是奇异矩阵：如果$AB$有逆矩阵$C$，那么$A(BC) = I$，且由@thm:one-sided-inverse可知$A$可逆。由@thm:det-invertible可知，该规则两边均为0。

对于逆矩阵，$\det A \det A^{-1} = \det(AA^{-1}) = \det I = 1$。
:::

::: lean thm:det-product
:::

在图中，这条规则说明尺度因子相乘。映射$B$把每个面积乘以$|\det B|$，然后$A$把每个面积乘以$|\det A|$。所以“先$B$，再$A$”，即$AB$乘以@thm:product-composition，把每个面积乘以$|\det A| \, |\det B|$。@fig:product-rule展示了两个平面映射的情形。@sec:volume-scaling证明了矩阵把每个面积都乘以同一个因子$|\det A|$，这使这种理解完全精确。符号也相乘：两个把平面翻转的映射复合后，得到一个不翻转平面的映射。

::: figure fig:product-rule {fig=a1-product-rule width=1.0}
比例因子相乘。(a) 单位正方形，面积为 1。(b) 它在$B = \begin{bmatrix} 1 & 0.5 \\ 0 & 2 \end{bmatrix}$下的像，面积为$\det B = 2$。(c) 该像在$A = \begin{bmatrix} 1.5 & 0 \\ 0.5 & 1 \end{bmatrix}$下的像，面积为$\det A \det B = 1.5 \cdot 2 = 3$，即$\det(AB)$。
:::

## 后果

这个规则一次给出多个事实。

1. 对每个$k \ge 1$，有$\det(A^k) = (\det A)^k$；若$A$可逆，则对负整数$k$也成立。
2. $\det(AB) = \det(BA)$，尽管一般情况下$AB \neq BA$。
3. 对每个可逆的$S$，有$\det(S^{-1}AS) = \det A$。由@thm:change-of-basis，$S^{-1}AS$是同一线性映射在另一组基下的矩阵，所以行列式属于这个映射，而不属于基。
4. 若$PA = LU$，则$\det P \det A = \det L \det U$。这里$\det L = 1$，因为$L$是对角线元素全为 1 的三角矩阵，且$\det P = \pm 1$。这又是@sec:by-elimination中的方法。
5. 若$Q^{\mathsf T}Q = I$，则$(\det Q)^2 = \det Q^{\mathsf T} \det Q = 1$，因此$\det Q = \pm 1$。旋转具有$\det = 1$，反射具有$\det = -1$。

例如，若矩阵满足$A^2 = 0$，则$(\det A)^2 = 0$，所以它是奇异矩阵。若矩阵满足$A^2 = A$，则$\det A = 0$或$1$。

::: pitfall pit:product-square
乘法法则用于同阶方阵。若$A$是$2 \times 3$矩阵，$B$是$3 \times 2$矩阵，则$AB$是$2 \times 2$矩阵，$BA$是$3 \times 3$矩阵，两个行列式可能不同。矩阵$BA$的秩至多为 2，所以$\det(BA) = 0$，而$\det(AB)$可以是任意数。$A$和$B$都没有行列式。
:::

::: check chk:product-rule
1. $\det A = 3$和$\det B = -2$适用于两个$4 \times 4$矩阵。求$\det(AB)$、$\det(A^{-1}B)$、$\det(A^{\mathsf T}B^2)$和$\det(2A)$。
2. 证明对每个方阵$A$，都有$\det(A^{\mathsf T}A) \ge 0$。
3. 是否存在实$3 \times 3$矩阵满足$A^2 = -I$？请用行列式回答。
:::
