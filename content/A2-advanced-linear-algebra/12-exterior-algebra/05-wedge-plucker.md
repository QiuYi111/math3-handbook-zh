---
title: 用楔积表示子空间与普吕克坐标
---

$\mathbb{R}^3$中过0的平面有很多组基，每组基$u, v$都给出一个楔积$u \wedge v$。这些楔积只差一个倍数。因此，该平面给出$\Lambda^2 \mathbb{R}^3$中的一条直线，你可以用这条直线代替平面来计算。本节对任意维数的子空间做同样的处理。

::: proposition prop:wedge-subspace (一个子空间确定一个只差倍数的楔积) {lean="none: the proof needs the wedge of k vectors under a change of basis by the matrix C, and it is long"}
设$U$是$V$的子空间，其基为$u_1, \dots, u_k$。

1. 如果$u_1', \dots, u_k'$是$U$的另一个基，且$u_j' = \sum_i c_{ij} u_i$，则$u_1' \wedge \dots \wedge u_k' = \det C \; u_1 \wedge \dots \wedge u_k$，且$\det C \ne 0$。
2. 如果$v_1, \dots, v_k$是$V$中的向量，且$v_1 \wedge \dots \wedge v_k = c \; u_1 \wedge \dots \wedge u_k$，其中数$c \ne 0$，那么$v_1, \dots, v_k$是$U$的一组基。
:::

::: proof
第一部分的证明：把$u_1' \wedge \dots \wedge u_k'$在每处按线性性展开，如同@prop:wedge-top-forms的证明。这得到$\det C \; u_1 \wedge \dots \wedge u_k$，且$C$可逆。第二部分：由@thm:wedge-independence，$v_j$线性无关；由@cor:wedge-span，向量$v$在它们的张成空间中，当且仅当$v \wedge u_1 \wedge \dots \wedge u_k = 0$，也就是当且仅当$v \in U$。
:::

当$\det C = 1$时，两个楔积相等，如同@fig:wedge-same-plane中的两组基。两个平行四边形的形状不同，但所在的平面、面积和转向相同。

::: figure fig:wedge-same-plane {fig=a2-wedge-same-plane width=0.55}
$\mathbb{R}^3$中由$u = (1.2, 0, 0.3)$和$v = (0, 1, 0.5)$张成的平面。第二组基是$u' = c\,(u + 0.8 v)$和$v' = c\,(-0.5 u + 0.7 v)$，其中$c = 1/\sqrt{1.1}$，所以基变换矩阵的行列式为1。以$u$和$v$为边的阴影平行四边形，与以$u'$和$v'$为边的虚线平行四边形，有相同的楔积。
:::

::: definition def:wedge-decomposable (可分解的$k$-向量与普吕克坐标)
$k$-向量$\omega \in \Lambda^k V$称为**可分解的**，如果对某些向量$v_1, \dots, v_k \in V$有$\omega = v_1 \wedge \dots \wedge v_k$。设$U$是$F^n$的$k$维子空间，$A$是以$U$的一组基为列的$n \times k$矩阵。对$\{1, \dots, n\}$的每个$k$元子集$S$，数$p_S = \det(A_S)$是$U$的**普吕克坐标**。
:::

::: lean def:wedge-decomposable
:::

由@eq:wedge-coords，普吕克坐标是这组基的楔积的系数；由@prop:wedge-subspace，换成另一组基会把它们都乘以同一个非零数。因此，$U$的普吕克坐标只差一个公共倍数，且不全为0。当$k = 1$时，它们是张成直线$U$的向量的坐标。

空间中过0的直线全体，对空间$W$而言，是射影空间$\mathbb{P}(W)$。$W$中的非零向量给出它所张成的直线，两个向量给出同一条直线，当且仅当它们成比例。记$\mathrm{Gr}(k, V)$为$V$的$k$维子空间全体，即格拉斯曼空间。@prop:wedge-subspace说明映射
$$ \mathrm{Gr}(k, V) \to \mathbb{P}(\Lambda^k V), \qquad U \mapsto \text{the line through } u_1 \wedge \dots \wedge u_k , $$
是良定义的，且是一一的。它的像集是非零可分解$k$-向量所确定的直线全体。当$k = 2$时，可用二次方程检验可分解性。

::: theorem thm:wedge-decomposable (普吕克关系) {lean="none: Mathlib has no Plücker relations"}
设$V$以$e_1, \dots, e_n$为基，设$\omega = \sum_{i < j} p_{ij}\, e_i \wedge e_j$为一个2-向量。则$\omega$可分解当且仅当
$$ p_{ab}\, p_{cd} - p_{ac}\, p_{bd} + p_{ad}\, p_{bc} = 0 \quad \text{for all } a < b < c < d . $$
若$1 + 1 \ne 0$在$F$中，则当且仅当$\omega \wedge \omega = 0$成立。
:::

::: proof
若$\omega = u \wedge v$，则$p_{ij} = u_i v_j - u_j v_i$。展开三个乘积：十二个形如$\pm u_x v_y u_z v_w$的项两两抵消。反过来，设这些关系成立且$\omega \ne 0$。取$a < b$使$p_{ab} \ne 0$，并缩放$\omega$使$p_{ab} = 1$。则这些关系给出$\omega = u \wedge v$，其中
$$ u = \sum_{j} p_{aj}\, e_j , \qquad v = \sum_{j} p_{bj}\, e_j , $$
利用$p_{ji} = -p_{ij}$和$p_{ii} = 0$。最后，$\omega \wedge \omega$中$e_a \wedge e_b \wedge e_c \wedge e_d$的系数是该关系左边的两倍。@exr:wedge-plucker-proof要求详细说明。
:::

所以，$F^n$中过0的平面是$\mathbb{P}(\Lambda^2 F^n)$中满足一组二次方程的点。当$k > 2$时，有项数更多的二次关系【@harris1992，第6讲】。

::: example ex:wedge-klein (平面在$F^4$)
对于$n = 4$有一个由四个下标组成的集合$\{1, 2, 3, 4\}$，因此存在一个关系：
$$ p_{12}\, p_{34} - p_{13}\, p_{24} + p_{14}\, p_{23} = 0 . $$
$F^4$ 中过 0 的平面，是这个二次曲面，即克莱因二次曲面上，5 维射影空间 $\mathbb{P}(\Lambda^2 F^4)$ 的点。取 $u = (1, 0, 1, 2)$ 和 $v = (0, 1, 3, 1)$。$[u \; v]$ 的 $2 \times 2$ 阶子式给出
$$ (p_{12}, p_{13}, p_{14}, p_{23}, p_{24}, p_{34}) = (1, 3, 1, -1, -2, -5) , $$
以及$1 \cdot (-5) - 3 \cdot (-2) + 1 \cdot (-1) = 0$。对$\omega = e_1 \wedge e_2 + e_3 \wedge e_4$，左边等于1，所以$\omega$不可分解，正如@pit:wedge-not-every和@pit:wedge-square所述。
:::

维数相符：$F^4$中一般位置的平面有一组基$(1, 0, a, b)$、$(0, 1, c, d)$，所以它由四个数决定；五个比值中一个方程，剩下四个。

在`examples/A2/exterior`中，函数`Plucker`计算给定各列所成矩阵的$k \times k$阶子式，`PluckerRelation`对$n = 4$计算该关系式的值。

::: check chk:wedge-plucker
1. 求$F^4$中由$(1, 1, 0, 0)$和$(0, 0, 1, 1)$张成的平面的普吕克坐标，并验证该关系。
2. $e_1 \wedge e_2 + e_1 \wedge e_3 + e_1 \wedge e_4$和$e_1 \wedge e_3 + e_2 \wedge e_4$中哪个可分解？将它分解出来。
3. 对$U$的一组基作行列式为3的基变换。$U$的普吕克坐标会怎样变化？
:::
