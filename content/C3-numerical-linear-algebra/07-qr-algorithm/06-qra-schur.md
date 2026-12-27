---
title: 收敛后
---

当@alg:qra-francis停止时，$H$已变成块上三角矩阵$T$，其对角线上是阶数为1和2的块。本节说明这种形式总是存在，并据此读出特征值和特征向量。

## 实Schur型

::: definition def:qra-real-schur (实Schur标准形)
实$n \times n$矩阵$A$的**实 Schur 型**是指分解$A = Z T Z^{\mathsf T}$，其中$Z$是实正交矩阵，$T$是实块上三角矩阵。$T$的每个对角块都是 1 阶的，或者是 2 阶的且含一对共轭复特征值。
:::

A2 的复 Schur 形式（@thm:spec-schur）使 $T$ 变为三角矩阵，但包含复数项。实 Schur 形式保持所有运算为实数。每一对复数需要一个 $2 \times 2$ 块。

::: theorem thm:qra-real-schur (实Schur型)
每个实方阵都有实Schur型。
:::

::: proof
对$n$归纳；$n = 1$和$n = 2$时取$Z = I$即成立；若$2 \times 2$矩阵有实特征值，则旋转后成立。设$n \ge 3$，设$\lambda$是$A$的一个特征值。

若$\lambda$为实数，取一个实单位特征向量$q$和一个正交矩阵$Q = [q, Q_2]$。则$Q^{\mathsf T} A Q$的第一列是$\lambda e_1$，且阶数为$n - 1$的块$B = Q_2^{\mathsf T} A Q_2$仍保留。

若$\lambda = \alpha + i \beta$，其中$\beta \ne 0$，取特征向量$y + i z$，其中$y$和$z$都是实的。由$A (y + i z) = \lambda (y + i z)$的实部和虚部得
$$ A y = \alpha y - \beta z , \qquad A z = \beta y + \alpha z . $$ {#eq:qra-real-pair}
若$y$和$z$线性相关，则特征向量是某个实向量的复数倍，于是$\lambda$是实数。所以它们张成一个实平面，$A$把这个平面映到自身。设$W$的列正交规范并张成该平面。则$A W = W S$，其中$2 \times 2$矩阵$S$是实矩阵，由@eq:qra-real-pair知其特征值为$\lambda$和$\bar\lambda$。取正交矩阵$Q = [W, Q_2]$，
$$ Q^{\mathsf T} A Q = \begin{pmatrix} S & W^{\mathsf T} A Q_2 \\ 0 & Q_2^{\mathsf T} A Q_2 \end{pmatrix} . $$
在两种情况下，对末尾块应用归纳假设，并合并正交矩阵。
:::

行分别为$(a, b)$和$(c, d)$的$2 \times 2$块，其特征值为
$$ \frac{a + d}{2} \pm \sqrt{\Bigl( \frac{a - d}{2} \Bigr)^{2} + b c} . $$ {#eq:qra-block-eig}
当根是实数时，`Francis`通过一个旋转将特征向量变为$e_1$。因此在输出中，二阶块始终包含一个复共轭对，如@fig:qra-schur所示。

::: figure fig:qra-schur {fig=c3-qra-schur width=0.8}
随机$8 \times 8$矩阵的实Schur型。第1、2行，第4、5行和第6、7行中的$2 \times 2$强调块包含复共轭对$0.0084 \pm 0.805 i$、$0.445 \pm 0.290 i$和$-0.350 \pm 0.273 i$。深色的对角格3和8是实特征值0.714和$-0.098$。
:::

## 特征向量

$T$的特征向量用回代求出，$A$的特征向量则为$Z x$。对于实特征值$\lambda = t_{kk}$，设$x_k = 1$和$x_j = 0$，其中$j > k$；然后从第$k - 1, \dots, 1$行起，向上求解$(T - \lambda I) x = 0$的各行。$k$行上方的$2 \times 2$块给出一个$2 \times 2$方程组。

对于第$k$、第$k + 1$行组成的块（其各行为$(a, b)$和$(c, d)$），取虚部为正的特征值$\lambda$。向量$(b, \lambda - a)$是该块的特征向量，因为$(a - \lambda) b + b (\lambda - a) = 0$。之后的回代在复数域中进行。

::: algorithm alg:qra-schur-vectors (由实Schur型求特征向量)
1. 对$T$的每个对角块，从最后一个到第一个：
2. $\quad$若该块是$t_{kk}$：$\lambda \leftarrow t_{kk}$，$x_k \leftarrow 1$
3. $\quad$若该块由第$k, k + 1$行组成：$\lambda \leftarrow$取@eq:qra-block-eig中虚部为正的特征值，$(x_k, x_{k + 1}) \leftarrow (t_{k, k + 1}, \lambda - t_{kk})$
4. $\quad$ 将 $x$ 中块下方的元素设为 0
5. $\quad$对上面的每个块，从下往上求解$(T_{jj} - \lambda I) x_j = - \sum_{i > j} T_{ji} x_i$，将绝对值小于$2^{-52} \max(\max_{ij} \lvert t_{ij} \rvert, 1)$的数作为除数替换掉
6. $\quad$返回$Z x / \lVert Z x \rVert$；对$\bar\lambda$，返回其复共轭
:::

替换的除数能处理接近的特征值：此时向量会变得很大，但其方向仍然是附近矩阵的一个良好的特征向量。`Vectors`在`examples/C3/hqr/`中遵循该算法，对所有特征向量的计算代价为顺序$n^{3}$次浮点运算。

## 平衡化

@alg:qra-francis的后向误差是$u \lVert A \rVert$的倍数。行列大小相差悬殊的矩阵，其范数相对于特征值很大。平衡化用$D^{-1} A D$代替$A$，其中$D$是对角矩阵，使每一行和对应列的范数大致相等。Parlett 和 Reinsch 的方法取$D$的元素为2的幂次，所以缩放是精确的[@golubvanloan2013，第7.5节]。`examples/C3/hqr/`中的`Balance`循环处理各行，直到没有2的幂次再起作用。

## 多项式的根

$p(x) = x^{n} + c_{n - 1} x^{n - 1} + \dots + c_0$的伴随矩阵$C$对角线下方的元素为1，最后一列为$-c_0, \dots, -c_{n - 1}$。它的特征多项式是$p$（@prop:evc-companion）。所以$p$的根就是$C$的特征值；`Roots`先做平衡化，再用@alg:qra-francis计算它们。伴随矩阵已经是 Hessenberg 型，无需约化。MATLAB 的`roots`就是这样工作的。

Edelman 和 Murakami 证明了：计算出的根是某个系数相近的多项式的精确根[@edelmanmurakami1995]。根移动多远，则取决于根的条件数。设$\kappa_k = \sum_j \lvert c_j \rvert k^{j} / (k \lvert p'(k) \rvert)$是根$k$在系数发生小的相对变化时的相对条件数。

@fig:qra-roots 将 `Roots` 应用于 20 阶威尔金森多项式。所有计算出的根均为实根。根 1 的精度达到 $10^{-12}$ 以下，根 1 至 4 的精度达到 $10^{-7}$。在根 15 处误差增长到 0.20，根 16 处增长到 0.21，随后在根 20 处下降至约 $2 \cdot 10^{-3}$。条件数 $\kappa_{15}$ 约为 $5.0 \cdot 10^{13}$，每个误差都不超过 16 倍的估计值 $\kappa_k u k$。该算法的精度达到了问题允许的范围。

::: figure fig:qra-roots {fig=c3-qra-roots width=0.9}
威尔金森多项式$(x - 1)(x - 2) \cdots (x - 20)$的根：由取整后的系数得到，即平衡后伴随矩阵的特征值。圆点：$k$处的计算根的误差。虚线：估计值$\kappa_k u k$。
:::

::: check chk:qra-schur
1. 求第$(1, -2)$行和第$(1, 1)$行组成的块的特征值，方法见@eq:qra-block-eig。
2. 在@thm:qra-real-schur的证明中，为什么这个平面必须在$A$下不变？
3. 写出$x^{3} - 6 x^{2} + 11 x - 6$的伴随矩阵，并验证其特征值为 1、2 和 3。
:::
