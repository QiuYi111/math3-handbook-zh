---
title: 圆与椭圆
---

对单位向量$\mathbf{x} = (\cos t, \sin t)$作用$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$。长度$\lVert A\mathbf{x} \rVert$随$t$变化，@fig:circle-ellipse(c) 画出了这种变化。长度在$t = \pi/4$处最大，在$t = 3\pi/4$处最小，这两个方向互相垂直。最大长度为$3\sqrt5 \approx 6.71$，最小长度为$\sqrt5 \approx 2.24$。

::: figure fig:circle-ellipse {fig=a1-circle-ellipse width=0.98}
(a) 单位圆，标出$\mathbf{v}_1 = (1, 1)/\sqrt2$和$\mathbf{v}_2 = (-1, 1)/\sqrt2$。(b) 它在$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$下的像：一个半轴为$A\mathbf{v}_1 = \sigma_1\mathbf{u}_1$和$A\mathbf{v}_2 = \sigma_2\mathbf{u}_2$的椭圆；灰圆是按 (b) 比例画的单位圆。(c) 沿圆的长度$\lVert A\mathbf{x} \rVert$：最大值$\sigma_1 = 3\sqrt5$出现在$\mathbf{v}_1$，最小值$\sigma_2 = \sqrt5$出现在$\mathbf{v}_2$。
:::

不画图时，可以把长度平方。由@eq:transpose-dot的$(A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y})$，
$$ \lVert A\mathbf{x} \rVert^2 = (A\mathbf{x}) \cdot (A\mathbf{x}) = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} . $$ {#eq:svd-length-squared}
长度平方是矩阵$A^{\mathsf T}A$的二次型。这个矩阵是对称的，因为$(A^{\mathsf T}A)^{\mathsf T} = A^{\mathsf T}A$；它是半正定的，因为它的二次型是一个长度平方。所以第12章适用。在单位向量上，二次型就是瑞利商；由@thm:rayleigh，它的最大值是$A^{\mathsf T}A$的最大特征值，并在对应的特征向量处取到。

对例子中的矩阵，
$$ A^{\mathsf T}A = \begin{bmatrix} 3 & 4 \\ 0 & 5 \end{bmatrix}\begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix} = \begin{bmatrix} 25 & 20 \\ 20 & 25 \end{bmatrix} , $$
它的特征值为$45$和$5$，单位特征向量为$\mathbf{v}_1 = (1, 1)/\sqrt2$和$\mathbf{v}_2 = (-1, 1)/\sqrt2$。$A\mathbf{x}$的最大长度为$\sqrt{45} = 3\sqrt5$，在$\mathbf{v}_1$处取到；最小长度为$\sqrt5$，在$\mathbf{v}_2$处取到。$A^{\mathsf T}A$的特征值的平方根有一个专门名称。

::: definition def:singular-value (奇异值)
设$A$为实$m \times n$矩阵，令$p = \min(m, n)$，并设$\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n \ge 0$为$A^{\mathsf T}A$的特征值。$A$的**奇异值**是$p$个数
$$ \sigma_i = \sqrt{\lambda_i} , \qquad i = 1, \dots, p , $$
按顺序$\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_p \ge 0$。
:::

由谱定理和@exr:sym-ata，这些特征值是实数且非负，所以平方根存在。当$n > m$时，阶数为$n$的矩阵$A^{\mathsf T}A$的秩至多为$m$，因此它最后$n - m$个特征值为 0，定义中没把它们算进去。@exr:svd-transpose表明$A$和$A^{\mathsf T}$有相同的奇异值。

::: example ex:svd-first-values
若矩阵是对角矩阵，它的奇异值就是对角元素的绝对值。若$D = \begin{bmatrix} 2 & 0 \\ 0 & -3 \end{bmatrix}$，则$D^{\mathsf T}D = \operatorname{diag}(4, 9)$，因此$\sigma_1 = 3$且$\sigma_2 = 2$。$-3$的符号在平方后消失，排序时把 3 排在前面。

把列$\mathbf{a} = (1, 2, 2)$看成一个$3 \times 1$矩阵，则$\mathbf{a}^{\mathsf T}\mathbf{a} = 9$是一个$1 \times 1$矩阵。它只有一个奇异值，即$\sigma_1 = 3 = \lVert \mathbf{a} \rVert$。
:::

## 圆的像

在例子中，像$A\mathbf{v}_1 = (3, 9)/\sqrt2$和$A\mathbf{v}_2 = (-3, 1)/\sqrt2$互相垂直，因为$-9 + 9 = 0$。这不是巧合。由@eq:transpose-dot，对$A^{\mathsf T}A$的任意两个特征向量$\mathbf{v}_i$、$\mathbf{v}_j$，
$$ (A\mathbf{v}_i) \cdot (A\mathbf{v}_j) = \mathbf{v}_i^{\mathsf T}A^{\mathsf T}A\mathbf{v}_j = \lambda_j\,\mathbf{v}_i \cdot \mathbf{v}_j . $$ {#eq:svd-images-orthogonal}
对于正交归一化的特征向量，右边在$0$时等于$i \neq j$，在$\lambda_i = \sigma_i^2$时等于$i = j$。因此，像$A\mathbf{v}_i$互相垂直，长度为$\sigma_i$。当$\sigma_i > 0$时，我们用单位向量$\mathbf{u}_i$表示$A\mathbf{v}_i = \sigma_i\mathbf{u}_i$。在例子中，$\mathbf{u}_1 = (1, 3)/\sqrt{10}$和$\mathbf{u}_2 = (-3, 1)/\sqrt{10}$。

::: proposition prop:ellipse (单位球面的像)
设$A$是可逆的$n \times n$矩阵，其奇异值为$\sigma_1 \ge \dots \ge \sigma_n$。则存在$\mathbb{R}^n$的两组标准正交基$\mathbf{v}_1, \dots, \mathbf{v}_n$和$\mathbf{u}_1, \dots, \mathbf{u}_n$，使得$A\mathbf{v}_i = \sigma_i\mathbf{u}_i$。在$A$作用下，单位球面的像是椭球
$$ \frac{z_1^2}{\sigma_1^2} + \frac{z_2^2}{\sigma_2^2} + \dots + \frac{z_n^2}{\sigma_n^2} = 1 , $$
其中$z_1, \dots, z_n$是基$\mathbf{u}_1, \dots, \mathbf{u}_n$下的坐标。椭球的半轴为$\sigma_1\mathbf{u}_1, \dots, \sigma_n\mathbf{u}_n$。
:::

::: proof
由谱定理（@thm:spectral-real），对称矩阵$A^{\mathsf T}A$有一组标准正交的特征向量$\mathbf{v}_1, \dots, \mathbf{v}_n$，对应的特征值为$\sigma_1^2 \ge \dots \ge \sigma_n^2$。若某个$\sigma_i$为 0，则$\lVert A\mathbf{v}_i \rVert = 0$，因而由@eq:svd-images-orthogonal可知$A$不可逆。所以每个$\sigma_i > 0$都大于 0，且由@eq:svd-images-orthogonal，$\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$是$n$个标准正交向量，构成$\mathbb{R}^n$的一组基。

由@prop:orth-parseval，单位向量为$\mathbf{x} = y_1\mathbf{v}_1 + \dots + y_n\mathbf{v}_n$，其中$y_1^2 + \dots + y_n^2 = 1$。它的像是
$$ A\mathbf{x} = y_1\sigma_1\mathbf{u}_1 + \dots + y_n\sigma_n\mathbf{u}_n , $$
其中$z_i = \sigma_iy_i$是它在基$\mathbf{u}_i$下的坐标。于是$\sum z_i^2/\sigma_i^2 = \sum y_i^2 = 1$。反过来，椭球上坐标为$z_i$的点，是单位向量（满足$y_i = z_i/\sigma_i$）的像。
:::

::: lean prop:ellipse
:::

该命题在任何维度都成立。@fig:svd-sphere-3d画出了它在$\mathbb{R}^3$中的情形：球面上三个互相垂直的单位向量，映到椭球的三个轴上。若矩阵不可逆，有些$\sigma_i$为 0，椭球在这些方向上是扁平的：球面映成一个填实的椭圆、一条线段或一个点。

::: figure fig:svd-sphere-3d {fig=a1-svd-sphere-3d width=0.95}
一个$3 \times 3$矩阵$A$，奇异值为$2.2$、$1.3$和$0.5$。(a) 单位球面，标出右奇异向量$\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3$。(b) 它的像是椭球，半轴为$\sigma_1\mathbf{u}_1, \sigma_2\mathbf{u}_2, \sigma_3\mathbf{u}_3$。背面的线颜色较浅。
:::

::: pitfall pit:svd-not-eigenvalues
奇异值并不是特征值的绝对值。矩阵$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$的特征值是 3 和 5，但它的奇异值是$3\sqrt5 \approx 6.71$和$\sqrt5 \approx 2.24$。特征值描述方阵保持不变的各个方向，奇异值描述矩��拉伸最多和最少的方向。对对称矩阵，奇异值是特征值的绝对值$\lvert \lambda_i \rvert$，如@exr:svd-symmetric所示。
:::

::: check chk:svd-circle
1. 求$\begin{bmatrix} 0 & 2 \\ 3 & 0 \end{bmatrix}$的奇异值，以及使$\lVert A\mathbf{x} \rVert$取得最大值的单位向量$\mathbf{x}$。
2. 求行向量$\begin{bmatrix} 3 & 4 \end{bmatrix}$的奇异值。
3. 可逆的$2 \times 2$矩阵的奇异值是 4 和 1。单位圆盘在变换下的像的面积是多少？
:::
