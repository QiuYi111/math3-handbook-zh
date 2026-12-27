---
title: 自伴算子
---

当$\overline{z} = z$时，$z$是实数。对算子来说，伴随算子相当于共轭，所以满足$T^* = T$的算子应该像实数一样。它们确实如此：它们的特征值是实数，而且每个算子都可分解为“实部”和“虚部”，这两部分都由这种算子构成。A1 证明了实对称矩阵的这种性质（@thm:symmetric-real-eigenvalues）。

## 定义

::: definition def:cip-self-adjoint (自伴算子)
一个算子$T$在有限维复内积空间中是**自伴的**，当且仅当$T^* = T$，即当且仅当$\langle Tu, v \rangle = \langle u, Tv \rangle$对所有$u$和$v$成立。一个具有$A^* = A$的复方阵$A$是**厄米矩阵**。
:::

::: lean def:cip-self-adjoint
:::

由@sec:cip-adjoint可知，一个算子在正交基下的矩阵是厄米矩阵时，该算子是自伴的。厄米矩阵的对角线元素为实数，且$a_{jk} = \overline{a_{kj}}$。映射$-iD$属于@ex:cip-derivative，是自伴的。

::: example ex:cip-hermitian-2 (2 阶厄米矩阵)
设$A = \begin{pmatrix} 2 & 1 - i \\ 1 + i & 3 \end{pmatrix}$。特征多项式是
$$ (2 - \lambda)(3 - \lambda) - (1 - i)(1 + i) = \lambda^2 - 5\lambda + 6 - 2 = (\lambda - 1)(\lambda - 4) , $$
所以特征值是1和4，均为实数。特征向量$u = (i - 1, 1)$和$v = (1 - i, 2)$互相垂直：
$$ \langle u, v \rangle = \overline{(i - 1)}\,(1 - i) + \overline{1} \cdot 2 = (-1 - i)(1 - i) + 2 = -2 + 2 = 0 . $$
:::

## 实特征值

下一个定理的第二部分仅在$\mathbb{C}$上成立。

::: theorem thm:cip-self-adjoint-real (自伴算子的特征值为实数)
设$T$是有限维复内积空间$V$上的一个算子。

1. 如果$T$是自伴的，则$\langle v, Tv \rangle$对每一个$v$都是实数，$T$的每一个特征值都是实数，且$T$对应不同特征值的特征向量相互正交。
2. 若$\langle v, Tv \rangle$对每一个$v$均为实数，则$T$是自伴的。
:::

::: proof
第一部分：对每个$v$，$\overline{\langle v, Tv \rangle} = \langle Tv, v \rangle = \langle v, Tv \rangle$，所以$\langle v, Tv \rangle$是实数。若$Tv = \lambda v$且$v \neq 0$，则$\langle v, Tv \rangle = \lambda\lVert v \rVert^2$。该数和$\lVert v \rVert^2 > 0$都是实数，所以$\lambda$是实数。设$Tu = \lambda u$和$Tv = \mu v$，且$\lambda \neq \mu$。二者均为实数。于是
$$ \lambda\langle u, v \rangle = \overline{\lambda}\langle u, v \rangle = \langle Tu, v \rangle = \langle u, Tv \rangle = \mu\langle u, v \rangle , $$
所以$(\lambda - \mu)\langle u, v \rangle = 0$，从而$\langle u, v \rangle = 0$。

第二部分：对任意算子$S$以及任意$u$和$w$，算子的极化恒等式成立：
$$ \langle u, Sw \rangle = \frac14\sum_{k=0}^{3} i^k\,\langle x_k, Sx_k \rangle, \qquad x_k = i^ku + w . $$ {#eq:cip-operator-polarization}
证明同@prop:cip-polarization：展开，乘以$i^k$，再相加。现在把@eq:cip-operator-polarization分别用于$S = T$和$S = T^*$。对每个$x$，$\langle x, T^*x \rangle = \langle Tx, x \rangle = \overline{\langle x, Tx \rangle} = \langle x, Tx \rangle$，因为$\langle x, Tx \rangle$是实数。所以两个右端相同，从而$\langle u, T^*w \rangle = \langle u, Tw \rangle$对所有$u$和$w$成立。故$T^* = T$。
:::

::: lean thm:cip-self-adjoint-real
:::

同理，若$\langle v, Tv \rangle = 0$对每个$v$成立，则$T = 0$。在$\mathbb{R}$上，两个结论都不成立：四分之一转$R$是$\mathbb{R}^2$上的算子，并且$\langle v, Rv \rangle = 0$对每个$v$成立。

在量子力学中，可观测量是自伴算子$T$。在状态$v$下，多次测量的平均值是$\langle v, Tv \rangle$。第一部分说明这个数是实数，而测量值必须是实数 [@vonneumann1932]。

::: check chk:cip-self-adjoint
下列矩阵中哪些是厄米矩阵？$\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$，$\begin{pmatrix} 0 & i \\ -i & 0 \end{pmatrix}$，$\begin{pmatrix} i & 0 \\ 0 & 1 \end{pmatrix}$。
:::

第九章说明，厄米矩阵与实对角矩阵酉等价，这是 A1 中@thm:spectral-real的复形式。

## 斜自伴算子

满足$T^* = -T$的算子称为[斜自伴算子]{.idx}，满足$A^* = -A$的矩阵称为[斜厄米矩阵]{.idx}。$T$是斜自伴的，当且仅当$iT$是自伴的，所以它的特征值在虚轴上。@ex:cip-derivative的导数$D$是斜自伴的，特征值为$ik$。

## 笛卡尔分解

每个复数都是$z = x + iy$，其中$x = (z + \overline{z})/2$，$y = (z - \overline{z})/(2i)$都是实数。同样的公式也适用于算子。设$T$为任意算子，并令
$$ A = \frac{T + T^*}{2}, \qquad B = \frac{T - T^*}{2i} . $$ {#eq:cip-cartesian}
则$T = A + iB$，且两部分都是自伴的。这个分解是唯一的，因为$T = A + iB$给出$T^* = A - iB$。这就是$T$的[笛卡尔分解]{.idx}。同样，酉算子扮演单位圆的角色。

$T$的特征值并非$A$与$iB$特征值的和，如@fig:cip-hermitian-spectrum所示。

::: figure fig:cip-hermitian-spectrum {fig=a2-cip-hermitian-spectrum width=0.95}
6 阶随机复矩阵$T$及其两部分的特征值。左图：厄米部分$A$的六个特征值（彩色点）在实轴上，斜厄米部分$iB$的六个特征值（环形）在虚轴上。右图：$T = A + iB$的特征值不在两条轴上。
:::

## 数值域

有一个集合确实由两部分共同决定。$T$的[数值域]{.idx}是集合$W(T)$，即对单位向量$v$得到的数$\langle v, Tv \rangle$。由@thm:cip-self-adjoint-real知，$\langle v, Av \rangle$和$\langle v, Bv \rangle$都是实数，
$$ \operatorname{Re}\langle v, Tv \rangle = \langle v, Av \rangle, \qquad \operatorname{Im}\langle v, Tv \rangle = \langle v, Bv \rangle . $$
在单位向量上，$\langle v, Av \rangle$是 A1 中的瑞利商，其值介于$A$的极端特征值$a_1 \le a_2$之间。所以$W(T)$位于由$A$和$B$构成的矩形$[a_1, a_2] \times [b_1, b_2]$内。它还包含$T$的每个特征值。

::: example ex:cip-cartesian (一个矩阵及其两个部分)
设$T = \begin{pmatrix} 1 + i & 2 \\ 0 & 2 - i \end{pmatrix}$，特征值为$1 + i$和$2 - i$。则
$$ A = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}, \qquad B = \begin{pmatrix} 1 & -i \\ i & -1 \end{pmatrix} . $$
$A$的特征值是$(3 \mp \sqrt5)/2$，$B$的特征值是$\mp\sqrt2$。@fig:cip-cartesian画出$W(T)$：这是一个实心椭圆，以$T$的特征值为焦点，并与矩形的四条边相切。
:::

::: figure fig:cip-cartesian {fig=a2-cip-cartesian width=0.8}
@ex:cip-cartesian中矩阵$T$的数值域$W(T)$（彩色）。它是一个以$T$的特征值$\lambda_1 = 1 + i$和$\lambda_2 = 2 - i$为焦点的椭圆。虚线矩形的左右两边分别为$A$的特征值$a_1$、$a_2$，上下两边为$B$的特征值$b_1$、$b_2$。
:::

Toeplitz [@toeplitz1918] 和 Hausdorff [@hausdorff1919] 证明了每个算子的数值域都是凸的。@exr:cip-numerical-range会带你完成证明。
