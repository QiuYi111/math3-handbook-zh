---
title: 读出分解
---

奇异值分解包含了前几章大多数问题的答案。秩、四个子空间的基、行列式和逆矩阵都可以从三个因子中读出。

::: theorem thm:svd-rank (奇异值分解与四个子空间)
设$A = U\Sigma V^{\mathsf T}$为$m \times n$矩阵$A$的奇异值分解，具有$r$个正奇异值。则$r$是$A$的秩，且
1. $\mathbf{v}_1, \dots, \mathbf{v}_r$是行空间$C(A^{\mathsf T})$的一个正交归一基；
2. $\mathbf{v}_{r+1}, \dots, \mathbf{v}_n$是零空间$N(A)$的一个正交归一基；
3. $\mathbf{u}_1, \dots, \mathbf{u}_r$是$C(A)$的列空间的一个正交归一基；
4. $\mathbf{u}_{r+1}, \dots, \mathbf{u}_m$是左零空间$N(A^{\mathsf T})$的一个正交归一基。
:::

::: proof
由于$V$是正交矩阵，由$AV = U\Sigma$可得$A\mathbf{v}_i = \sigma_i\mathbf{u}_i$对每个$i$成立，其中当$i > r$时$\sigma_i = 0$。同样，由$A^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}$可得$A^{\mathsf T}\mathbf{u}_i = \sigma_i\mathbf{v}_i$，其中当$i > r$时$\sigma_i = 0$。

向量$A\mathbf{v}_1, \dots, A\mathbf{v}_n$张成$C(A)$，它们就是那些$\sigma_1\mathbf{u}_1, \dots, \sigma_r\mathbf{u}_r$和零向量。所以$\mathbf{u}_1, \dots, \mathbf{u}_r$张成$C(A)$，又因为它们是正交归一的，所以线性无关。这证明了第3项和$r = \operatorname{rank} A$。对$A^{\mathsf T}$用同样的论证，证明了第1项。

向量$\mathbf{v}_{r+1}, \dots, \mathbf{v}_n$位于$N(A)$中，并且正交归一，所以线性无关。它们的个数是$n - r$，由@thm:rank-nullity可知它等于$\dim N(A)$。所以它们是$N(A)$的一个基，这就是第2项。第4项就是$A^{\mathsf T}$的第2项，它的零空间维数为$m - r$。
:::

::: lean thm:svd-rank
:::

该定理同时给出四个子空间的正交归一基，并把它们配成对。@fig:svd-subspaces就是第五章基本子空间示意图，其中画出了这些基向量。矩阵$A$把行空间的基向量$\mathbf{v}_i$送到列空间的基向量$\mathbf{u}_i$的$\sigma_i$倍。在这些基下，$A$在行空间上的限制是对角矩阵$\Sigma_r$，而$\mathbb{R}^n$的其余部分都送到零。由@prop:fundamental-orthogonality得到的行空间与零空间的正交性，表现为$V$的列彼此正交。

::: figure fig:svd-subspaces {fig=a1-svd-subspaces width=0.9}
写出@thm:svd-rank中的基之后，四个子空间如图。右奇异向量$\mathbf{v}_1, \dots, \mathbf{v}_r$张成行空间，$\mathbf{v}_{r+1}, \dots, \mathbf{v}_n$张成零空间。左奇异向量以同样的方式划分$\mathbb{R}^m$。$A$把$\mathbf{v}_i$送到$\sigma_i\mathbf{u}_i$，$A^{\mathsf T}$把$\mathbf{u}_i$送回到$\sigma_i\mathbf{v}_i$，两者都把其他基向量送到零。
:::

::: example ex:svd-subspaces
对于@ex:svd-tall中的高矩阵$B$，秩为 2，且$N(B) = \{\mathbf{0}\}$，因为$V$的两列都对应正的奇异值。列空间是由$\mathbf{u}_1 = (2, 1, 1)/\sqrt6$和$\mathbf{u}_2 = (0, 1, -1)/\sqrt2$张成的平面，左零空间是过$\mathbf{u}_3 = (1, -1, -1)/\sqrt3$的直线。向量$\mathbf{b}$位于$C(B)$中，当且仅当$\mathbf{u}_3 \cdot \mathbf{b} = 0$，即$b_1 = b_2 + b_3$。
:::

## 秩为一的项之和

简化形式@eq:svd-reduced把$A$写成$r$个秩为一的矩阵之和，
$$ A = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \sigma_2\mathbf{u}_2\mathbf{v}_2^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T} . $$ {#eq:svd-rank-one-sum}
每一项$\mathbf{u}_i\mathbf{v}_i^{\mathsf T}$是两个单位向量的外积，所以它的每个元素都不超过 1，因子$\sigma_i$表示这一项的份量。这些项在两个方面彼此正交：它们的列在过$\mathbf{u}_i$的正交直线上，它们的行在过$\mathbf{v}_i$的正交直线上。

在贯穿本章的例子中，这两项是
$$ \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix} = 3\sqrt5\,\frac{1}{\sqrt{20}}\begin{bmatrix} 1 & 1 \\ 3 & 3 \end{bmatrix} + \sqrt5\,\frac{1}{\sqrt{20}}\begin{bmatrix} 3 & -3 \\ -1 & 1 \end{bmatrix} = \begin{bmatrix} 1.5 & 1.5 \\ 4.5 & 4.5 \end{bmatrix} + \begin{bmatrix} 1.5 & -1.5 \\ -0.5 & 0.5 \end{bmatrix} . $$
第一项较大。去掉第二项，就得到一个秩为一的矩阵，它在两种范数下的误差都是$\sqrt5$，如@sec:low-rank所示。

部分和$A_k = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \dots + \sigma_k\mathbf{u}_k\mathbf{v}_k^{\mathsf T}$是秩为$k$的矩阵。@fig:rank-one-sum画出了一个$8 \times 8$的 0-1 矩阵的各个部分和，图中画的是一个窗口。它的各行只有三种模式，所以秩为 3，三项就能精确地重建它。第一项已经给出了大致轮廓。这就是@sec:image-compression中图像压缩背后的思想。

::: figure fig:rank-one-sum {fig=a1-rank-one-sum width=0.95}
上排：秩为 3 的$8 \times 8$矩阵$A$的三个项$\sigma_i\mathbf{u}_i\mathbf{v}_i^{\mathsf T}$，画成图像，元素大时颜色深。下排：部分和$A_1$、$A_2$和$A_3 = A$。每一项都是外积，所以在行或列模式相同的直线上取值不变。
:::

## 行列式、逆矩阵和幂运算

对于一个方阵$A = U\Sigma V^{\mathsf T}$，其行列式为$\det A = \det U \det\Sigma \det V$，且$\det U$与$\det V$是$\pm 1$。所以
$$ |\det A| = \sigma_1\sigma_2\cdots\sigma_n . $$ {#eq:svd-det}
@fig:svd-opening的体积因子等于各拉伸量的乘积，因为旋转和反射不改变体积。在贯穿本章的例子中，$\det A = 15 = 3\sqrt5 \cdot \sqrt5$。

当所有$n$个奇异值都为正时，矩阵$A$可逆，此时
$$ A^{-1} = V\Sigma^{-1}U^{\mathsf T} = \frac{1}{\sigma_1}\mathbf{v}_1\mathbf{u}_1^{\mathsf T} + \dots + \frac{1}{\sigma_n}\mathbf{v}_n\mathbf{u}_n^{\mathsf T} . $$ {#eq:svd-inverse}
$\mathbf{u}$和$\mathbf{v}$的角色互换，$A^{-1}$的最大拉伸是$1/\sigma_n$。$A$的一个小奇异值意味着一个大的逆矩阵。@sec:norms把它变成一种敏感性的度量，@sec:pseudoinverse则把这个公式推广到所有矩阵。

奇异值分解不会像谱分解那样给出幂：$A^2 = U\Sigma V^{\mathsf T}U\Sigma V^{\mathsf T}$，且$V^{\mathsf T}U$一般不是单位矩阵。但它确实给出了乘积$A^{\mathsf T}A = V\Sigma^{\mathsf T}\Sigma V^{\mathsf T}$和$AA^{\mathsf T} = U\Sigma\Sigma^{\mathsf T}U^{\mathsf T}$。这些是两个对称矩阵的谱分解，其特征值为$\sigma_i^2$和零。

::: check chk:svd-reading
1. 一个$5 \times 3$矩阵的奇异值是 4、2、0。它的四个子空间的维数各是多少？
2. 在@ex:svd-tall中，$U$和$V$的哪几列构成$B$的左零空间的一个基？哪几列构成零空间的一个基？
3. 一个$3 \times 3$矩阵的奇异值为 5、2、0.1。$|\det A|$是多少？$A^{-1}$的最大奇异值是多少？
:::
