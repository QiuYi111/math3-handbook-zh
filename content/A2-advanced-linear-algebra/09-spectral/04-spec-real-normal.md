---
title: 实正规算子
---

在实内积空间中，矩阵的伴随是其转置，一个实矩阵$A$是正规的当且仅当$A^{\mathsf T}A = AA^{\mathsf T}$。对称矩阵、反对称矩阵和正交矩阵都是正规矩阵。一个实正规矩阵的特征值可以位于实轴之外，例如四分之一旋转矩阵的情况。此时不存在实基使之对角化，最好的实形式包含二阶块。

## 实正规形

复数$a + ib$通过乘法作用于平面$\mathbb{R}^2 = \mathbb{C}$。在基$1, i$下，这个映射的矩阵是
$$ \begin{pmatrix} a & -b \\ b & a \end{pmatrix} = r\begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}, \qquad a + ib = re^{i\theta} , $$ {#eq:spec-rotation-block}
先旋转$\theta$，再拉伸$r$倍。其特征值为$a \pm ib$。这些块是构成实正规算子的基本模块。

::: corollary cor:spec-real-normal-form (实正规形) {lean="none: the proof needs the complexification of a real normal operator and its pairs of conjugate eigenvalues, and it is long"}
设$T$是有限维实内积空间$V$上的正规算子。则$V$有一组标准正交基，使$T$在这组基下的矩阵是分块对角的。每个块要么是一个1阶的实特征值，要么是满足$b > 0$的块@eq:spec-rotation-block，其中$a \pm ib$是$T$的特征值。
:::

::: proof
我们对 $\dim V$ 进行归纳。设 $A$ 是 $T$ 在一组标准正交基下的矩阵，因此 $A$ 为实矩阵且满足 $A^{\mathsf T}A = AA^{\mathsf T}$。作为复矩阵，$A$ 是正规矩阵，且满足 $A^* = A^{\mathsf T}$。

先假设$A$有一个实特征值$\mu$。它有对应的实单位特征向量$u$。由@prop:spec-normal-eigen可知，$A^{\mathsf T}u = \mu u$也成立。令$L = \operatorname{span}(u)$。对$L^\perp$中的$w$，有$\langle u, Aw \rangle = \langle A^{\mathsf T}u, w \rangle = \mu\langle u, w \rangle = 0$，所以$L^\perp$在$A$下不变，同样在$A^{\mathsf T}$下不变。因此，$T$限制在$L^\perp$上是正规的。由归纳假设，$L^\perp$有一组具有所需形式的标准正交基。再把$u$加入其中。

否则设$\lambda = a + ib$与$b > 0$为$A$的特征值。由于$A$是实数，$\overline{\lambda} = a - ib$也是特征值。取$z = x + iy$为$\overline{\lambda}$的特征向量，且$x$与$y$为实数。则$\overline{z} = x - iy$是$\lambda$的特征向量，且$\lambda \neq \overline{\lambda}$。由@prop:spec-normal-eigen、$\langle \overline{z}, z \rangle = 0$，即为
$$ \sum_j z_j^2 = \lVert x \rVert^2 - \lVert y \rVert^2 + 2i\,\langle x, y \rangle = 0 . $$
所以$x \perp y$和$\lVert x \rVert = \lVert y \rVert$，并将$z$进行缩放，使得$x$和$y$成为单位向量。$Az = (a - ib)(x + iy)$的实部和虚部分别给出$Ax = ax + by$和$Ay = -bx + ay$。因此平面$P = \operatorname{span}(x, y)$是不变的，在基$x, y$下，$A$在$P$上的矩阵为@eq:spec-rotation-block。由@prop:spec-normal-eigen的第2部分可知$A^{\mathsf T}z = \lambda z$，所以$P$也对$A^{\mathsf T}$不变。如同第一种情况，$P^\perp$对$A$和$A^{\mathsf T}$不变。将归纳假设应用于$P^\perp$。
:::

@fig:spec-real-block把一个正规块与一个具有相同特征值但不正规的矩阵作比较。

::: figure fig:spec-real-block {fig=a2-spec-real-block width=0.95}
单位圆上的八个点（黑色）以及两个具有特征值$1 \pm i$的实矩阵作用下的像（彩色）。左图：正规块$N$将每个点旋转45度并拉伸$\sqrt2$倍，因此圆变成圆。右图：$M$不是正规矩阵，圆变成椭圆。
:::

## 三个特殊情形

实正常形利用各个块对经典实矩阵进行分类。

- 对称矩阵的特征值都是实数，所以它的所有块都是1阶的。这就是A1中的谱定理。
- 反对称矩阵的特征值都是纯虚数。它的块是0和$\begin{pmatrix} 0 & -b \\ b & 0 \end{pmatrix}$。
- 正交矩阵的特征值模为1。它的块是$1$、$-1$以及旋转角为$\theta$的旋转块，其中$a = \cos\theta$，$b = \sin\theta$。

::: example ex:spec-cyclic ($\mathbb{R}^3$上的循环移位)
设$C$把$e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$。它是正交的，其特征多项式为$\lambda^3 - 1$，根为$1$、$e^{2\pi i/3}$和$e^{-2\pi i/3}$。向量$u = (1, 1, 1)/\sqrt3$不变。平面$x_1 + x_2 + x_3 = 0$与$u$正交，因此是不变子空间，且$C$把它旋转$2\pi/3$。在正交基$u, x, y$中，若$x$和$y$位于该平面内，则$C$的矩阵为
$$ \begin{pmatrix} 1 & 0 & 0 \\ 0 & -1/2 & -\sqrt3/2 \\ 0 & \sqrt3/2 & -1/2 \end{pmatrix} . $$
所以$C$是绕$u$的直线旋转120度。
:::

每个行列式为1的$3 \times 3$正交矩阵都有特征值1，所以它是绕某一轴的旋转（@exr:spec-rotation-axis）。这就是欧拉旋转定理。

::: check chk:spec-real-normal
一个$3 \times 3$实正规矩阵的特征值是$2$和$1 \pm i$。写出它的实正常形。这个矩阵是对称的、反对称的、正交的，还是都不是？
:::
