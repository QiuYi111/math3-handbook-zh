---
title: 乘积
---

两个仿射簇的乘积位于$\mathbb{A}^n \times \mathbb{A}^m = \mathbb{A}^{n + m}$中。对于射影空间，没有这样的公式：$\mathbb{P}^1 \times \mathbb{P}^1$不等于$\mathbb{P}^2$（@exr:mrat-quadric-plane）。因此我们需要另一种方法将$\mathbb{P}^n \times \mathbb{P}^m$放到射影空间中。

## 塞格雷嵌入

长度为$n + 1$的列向量$a \ne 0$与长度为$m + 1$的行向量$b \ne 0$相乘，得到秩为$1$的矩阵$(a_ib_j)$。矩阵元素同时用到两个向量，且没有信息丢失。

::: proposition prop:mrat-segre (塞格雷嵌入) {lean="none: Mathlib has no Segre map of projective spaces, and its image with the equations z_ij z_kl = z_il z_kj needs a computation that Mathlib does not give"}
设$N = (n + 1)(m + 1) - 1$，并设$z_{ij}$中坐标为$0 \le i \le n$、$0 \le j \le m$的点$\mathbb{P}^N$。该映射
$$ \sigma : \mathbb{P}^n \times \mathbb{P}^m \to \mathbb{P}^N , \qquad \sigma([a], [b]) = [a_ib_j]_{i, j} $$ {#eq:mrat-segre}
是单射。其像是射影簇$\Sigma_{n, m}$，满足方程$z_{ij}z_{kl} = z_{il}z_{kj}$。
:::

::: proof
这个映射是良定义的，因为$a$中的因子$\lambda$与$b$中的因子$\mu$相乘得到矩阵的因子$\lambda\mu$。这些方程说明矩阵$(z_{ij})$的所有$2 \times 2$阶子式都是$0$，即其秩至多为$1$。秩为$1$的非零矩阵是列向量$a$与行向量$b$的乘积。这里$a$张成列空间，$b$张成行空间。因此，即使差一个因子，矩阵也决定了$[a]$和$[b]$。
:::

映射$\sigma$是**塞格雷嵌入**。我们用它把$\mathbb{P}^n \times \mathbb{P}^m$视为射影簇：其闭集和正则函数都取自$\Sigma_{n, m}$。下一命题说明这在两个因子的坐标中意味着什么。若多项式$F$的每一项在$x_i$中的次数都是$d$、在$y_j$中的次数都是$e$，就称它关于变量$x_0, \dots, x_n, y_0, \dots, y_m$是（$(d, e)$）型的 *双齐次多项式*。此时方程$F = 0$在$\mathbb{P}^n \times \mathbb{P}^m$的点上有明确意义。

::: proposition prop:mrat-product (射影空间的乘积) {lean="none: Mathlib has no product of projective varieties with its Zariski topology and its bihomogeneous equations"}
1. $\mathbb{P}^n \times \mathbb{P}^m$的闭集是双次齐次多项式的公共零点集。
2. 开集$U_i \times U_j$同构于$\mathbb{A}^n \times \mathbb{A}^m = \mathbb{A}^{n + m}$。
3. 两个投影都是态射。从拟射影簇$Z$到$\mathbb{P}^n \times \mathbb{P}^m$的映射$\varphi$是态射，当且仅当两个分量$Z \to \mathbb{P}^n$和$Z \to \mathbb{P}^m$都是态射。
4. 设$Y \subseteq \mathbb{A}^m$为闭集。$\mathbb{P}^n \times Y$的闭子集，是系数属于$k[Y]$且关于$x_0, \dots, x_n$齐次的多项式的公共零点集。
:::

::: proof
1. 若我们将$z_{ij} = x_iy_j$化为次数$d$的形式，则得到一个双次齐次多项式，次数为$(d, d)$。每一个该次数的多项式都会出现，因为其每一项都是$d$个$x_iy_j$的乘积。若$F$关于$d < e$的次数为$(d, e)$，则$F$具有与多项式$x_0^{e - d}F, \dots, x_n^{e - d}F$相同的零点。这些多项式的次数为$(e, e)$。情形$d > e$类似。
2. 取$i = j = 0$。集合$\sigma(U_0 \times U_0)$是$\Sigma_{n, m}$中满足$z_{00} \ne 0$的部分。在$z_{00} = 1$下，方程给出$z_{ij} = z_{i0}z_{0j}$。因此这部分是坐标取$z_{10}, \dots, z_{n0}, z_{01}, \dots, z_{0m}$的空间$\mathbb{A}^{n + m}$上的多项式映射的图像，且同构于该空间。取值为$z_{i0} = x_i/x_0$和$z_{0j} = y_j/y_0$。
3. 所有命题都是局部的，因此只需考察集合$U_i \times U_j$及其原像。在那里，一个映射是态射，当且仅当其坐标是正则函数（@prop:mrat-to-affine）。一对点的坐标就是两个点的坐标合在一起。
4. 把$\mathbb{A}^m$看作$\mathbb{P}^m$中的$y_0 \ne 0$部分。$\mathbb{P}^n \times Y$的闭子集是$\mathbb{P}^n \times \mathbb{P}^m$中某个闭子集与$\mathbb{P}^n \times Y$的交，所以第1部分连同$y_0 = 1$给出这样的多项式。反之，设$F$是系数在$k[Y]$中、关于$x$的$d$次齐次多项式。将系数提升为$y_1, \dots, y_m$中的多项式。这不会改变$F$在$\mathbb{P}^n \times Y$的点处的取值。令$e$不小于这些提升后多项式的次数。则$y_0^e\,F(x, y_1/y_0, \dots, y_m/y_0)$是$(d, e)$型的双齐次多项式，且在$y_0 \ne 0$处与$F$有相同的零点。所以由第1部分，$F$的零点集是$\mathbb{P}^n \times Y$的闭子集。它在$\mathbb{P}^n \times \mathbb{A}^m$中也是闭集，因为$Y$是闭集。
:::

对于拟射影簇$X \subseteq \mathbb{P}^n$和$Y \subseteq \mathbb{P}^m$，集合$X \times Y$是$\mathbb{P}^n \times \mathbb{P}^m$中一个开集与一个闭集的交。所以它是拟射影簇，第3部分对它也成立。若$X$和$Y$是射影的，则$X \times Y$也是射影的。若$X$和$Y$是仿射的，由第2部分可得，其乘积就是@def:avar-product。与第一章一样，这里用的拓扑不是乘积拓扑。

::: example ex:mrat-quadric (二次曲面 xw = yz)
当$n = m = 1$时，簇$\Sigma_{1, 1}$是$\mathbb{P}^3$中的二次曲面$xw = yz$，其矩阵的行是$(x, y)$和$(z, w)$。集合$\{ p \} \times \mathbb{P}^1$和$\mathbb{P}^1 \times \{ q \}$都变成直线，因为$\sigma$对每个因子都是线性的。因此两族直线覆盖这个二次曲面（@fig:mrat-segre）。同一族的两条直线不相交，不同族的两条直线交于一点$\sigma(p, q)$。若$\operatorname{char} k \ne 2$，这个二次曲面的秩为$4$，而$\mathbb{P}^3$中秩为$4$的二次曲面都射影等价（@thm:pvar-quadrics）。所以它们各有两族这样的直线。

同一个映射在有限域$\mathbb{F}_q$上也成立。它表明该二次曲面在其中有$(q + 1)^2$个点。我们也可以数矩阵。非零矩阵有$q^4 - 1$个，其中$(q^2 - 1)(q^2 - q)$个可逆，其余秩为$1$。差为$(q^2 - 1)(q + 1)$，再除以$q - 1$个标量，又得到$(q + 1)^2$。
:::

::: figure fig:mrat-segre {fig=g7-mrat-segre width=0.62}
秩为$4$的二次曲面，在实空间$\mathbb{A}^3$中画作$x^2 + y^2 = z^2 + 1$。每个点处有两条位于曲面上的直线，分别来自两个族。
:::

## 对角线与图像

在拓扑中，空间是豪斯多夫空间，当且仅当其对角线在乘积中是闭集。扎里斯基拓扑几乎从不豪斯多夫。但$X \times X$的拓扑比乘积拓扑更细，对角线终究是闭集。

::: proposition prop:mrat-graph (对角线与图像) {lean="none: Mathlib has no product of quasi-projective varieties with its Zariski topology, which is not the product topology, so the diagonal and the graph have no statement there"}
设$X$和$Y$是拟射影簇，$\varphi, \psi : X \to Y$是态射。

1. 对角线$\Delta_Y = \{ (q, q) : q \in Y \}$在$Y \times Y$中是闭集。
2. 图像$\Gamma_\varphi = \{ (p, \varphi(p)) : p \in X \}$在$X \times Y$中是闭集，并且同构于$X$。
3. 满足$\varphi = \psi$的集合在$X$中是闭集。若$\varphi = \psi$在一个稠密子集$X$上成立，则$\varphi = \psi$。
:::

证明是@exr:mrat-graph。在$\mathbb{P}^m \times \mathbb{P}^m$中，对角线是多项式$x_iy_j - x_jy_i$的零点集，因为$[a] = [b]$意味着以$a$和$b$为行的矩阵秩为$1$。第3部分将用来证明有理映射有唯一的定义域。

::: check chk:mrat-products
1. $\Sigma_{2, 1}$位于哪个射影空间？方程$z_{ij}z_{kl} = z_{il}z_{kj}$中有多少个互不相同且非平凡的？
2. 求过点$[1 : 1 : 1 : 1]$且位于二次曲面$xw = yz$上的两条直线。
3. $\mathbb{P}^1 \times \mathbb{P}^1$中由方程$x_0y_0^2 = x_1y_1^2$给出的子集是否为闭集？其中有$y_1 = 0$的点是哪些？
:::
