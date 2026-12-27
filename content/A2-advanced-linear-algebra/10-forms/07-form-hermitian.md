---
title: 埃尔米特形式
---

## 共轭对称的形式

复空间上的双线性形式无法度量长度。因为它满足$B(cv, cv) = c^2B(v, v)$，对于满足$c^2 = i$的数$c$，两边都是实数仅当$B(v, v) = 0$。所以在$\mathbb{C}$上，用来表示长度和能量的形式是第 8 章讲的那种：对第二个位置线性，对第一个位置共轭线性。

::: definition def:form-hermitian (埃尔米特形式)
设$V$是复向量空间。$V$上的**埃尔米特形式**是一个映射$H : V \times V \to \mathbb{C}$，它对第二个位置线性，并且对所有$u$和$v$满足$H(v, u) = \overline{H(u, v)}$。
:::

::: lean def:form-hermitian
:::

这两个条件合起来使$H$对第一个位置共轭线性，即$H(cu, v) = \overline{c}H(u, v)$。它们还使$H(v, v)$对每个$v$都是实数。埃尔米特内积（@def:cip-hermitian-inner-product）是满足$H(v, v) > 0$对所有$v \neq 0$成立的埃尔米特形式。$\mathbb{C}^2$上的形式$H(z, w) = \overline{z_1}w_1 - \overline{z_2}w_2$是埃尔米特的，而且$H(z, z) = |z_1|^2 - |z_2|^2$可正可负。

在基$v_1, \dots, v_n$下，元素为$a_{jk} = H(v_j, v_k)$的矩阵$A$是埃尔米特矩阵，即$A^* = A$，并且对坐标向量$x$和$y$有$H(u, v) = x^*Ay$。若$P$的列给出另一个基，新矩阵是$P^*AP$。共轭的出现是因为第一个位置是共轭线性的。当$V$有内积且基是标准正交基时，对以$A$为矩阵的算子$T$有$H(u, v) = \langle u, Tv \rangle$，并且$T$是自伴的。

## 惯性

::: theorem thm:form-hermitian-inertia (埃尔米特形式的西尔维斯特惯性定律) {lean="none: Mathlib has the signature of a real quadratic form, but not the law of inertia for Hermitian forms"}
设$H$是维数为$n$的复空间$V$上的埃尔米特形式。则$V$有一组基$v_1, \dots, v_n$，使$j \neq k$不相等时$H(v_j, v_k) = 0$成立，且每个$H(v_k, v_k)$等于$1$、$-1$或$0$。取每个值的个数$n_+$、$n_-$和$n_0$与基无关。$A$是$H$的矩阵时，$n_+$和$n_-$分别计算$A$的正特征值和负特征值的个数（计入重数）。
:::

::: proof
矩阵$A$是正规的，所以由@thm:spec-complex可得$A = UDU^*$，其中$U$是酉矩阵，$D$是对角矩阵；由@thm:cip-self-adjoint-real知$D$的对角元是实数。由于$U^* = U^{-1}$，矩阵$D = U^*AU$是$H$在以$U$的列为基下的矩阵。对每个满足$d_k \neq 0$的基向量，除以$\sqrt{|d_k|}$。由此得到定理中的基，其计数就是特征值正负号的个数。@thm:form-sylvester的证明可逐字用于复子空间，因为$H(u, u)$是实数。所以$n_+$是使$H(u, u) > 0$对所有$u \neq 0$成立的子空间的最大维数，对$n_-$也如此。
:::

两个埃尔米特矩阵在意义$A' = P^*AP$上是合同的，当且仅当它们具有相同的符号。对称消元只需作一处修改。为消除元素$a_{ki}$，将$v_i$替换为$v_i - (a_{ki}/a_{kk})v_k$，且列操作是行操作的共轭。零主元的修复需谨慎，因为$H(v_k + v_j, v_k + v_j) = a_{kk} + a_{jj} + 2\operatorname{Re}a_{kj}$和$\operatorname{Re}a_{kj}$可能为0。此时应使用$v_k + iv_j$。

埃尔米特形式由它的实值$q(v) = H(v, v)$决定。@eq:cip-operator-polarization的证明给出
$$ H(u, v) = \frac14\sum_{k=0}^{3} i^k\,q(i^ku + v) . $$ {#eq:form-hermitian-polarization}
这起到了@eq:form-polarization的作用，而且不需要对域加任何条件。

## 实空间视角

维数为$n$的复空间$V$也是维数为$2n$的实空间。埃尔米特形式可分解为$H = S + i\,\omega$，即其上的两个实形式。实部$S(u, v) = \operatorname{Re}H(u, v)$是$\mathbb{R}$上的对称双线性型。虚部$\omega(u, v) = \operatorname{Im}H(u, v)$是交错的，因为$H(v, v)$是实数。两部分通过$\omega(u, v) = S(iu, v)$相关联。取$\mathbb{C}^n$的标准内积，并写$z_k = x_k + iy_k$。则实部是$\mathbb{R}^{2n}$的点积，虚部是@sec:form-alternating的标准形式$\omega$，以$x_k$为位置、以$y_k$为动量来看。因此本书这一部分的三种结构——内积、对称形式和辛形式——相互结合。@exr:form-hermitian-real-part计算$S$的惯性指数。

埃尔米特$2 \times 2$矩阵给出第二种联系。它们构成一个 4 维实空间，坐标为$t$、$x$、$y$和$z$，在此
$$ X = \begin{pmatrix} t + x & y - iz \\ y + iz & t - x \end{pmatrix}, \qquad \det X = t^2 - x^2 - y^2 - z^2 . $$ {#eq:form-hermitian-det}
所以行列式是符号差为$(1, 3)$的实二次型，即时空的形式。由@thm:form-hermitian-inertia，当$\det X > 0$且$t > 0$时，$X$作为埃尔米特形式的符号差为$(2, 0)$；当$\det X > 0$且$t < 0$时为$(0, 2)$；当$\det X < 0$时为$(1, 1)$。@fig:form-hermitian-cone展示了$z = 0$的情形，即实对称矩阵。

::: figure fig:form-hermitian-cone {fig=a2-form-hermitian-cone width=0.75}
实对称$2 \times 2$矩阵$\begin{pmatrix} t + x & y \\ y & t - x \end{pmatrix}$的点为$(x, y, t)$。锥面$t^2 = x^2 + y^2$由奇异矩阵组成。在上半锥内（彩色），矩阵正定；在下半锥内（灰色），矩阵负定；在锥外，符号为$(1, 1)$。第9章的正算子填满闭上半锥。
:::

::: check chk:form-hermitian
求出$\mathbb{C}^2$的一组基，它关于矩阵为$\begin{pmatrix} 1 & 2i \\ -2i & 1 \end{pmatrix}$的埃尔米特型正交，并求出该型的符号。
:::
