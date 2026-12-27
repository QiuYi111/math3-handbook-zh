---
title: 练习
---

::: exercise exr:inv-direct-test {level=1}
判断每个和是否为直接和。如果不是，找出一个非零向量，使其以两种方式分解。

1. $\mathbb{R}^3$中过$(1, 0, 0)$、$(0, 1, 0)$和$(1, 1, 1)$的直线。
2. 在$\mathbb{R}^4$中，满足$x_1 = x_2$的向量构成的子空间$U$，以及子空间$W = \operatorname{span}((1, 0, 0, 0), (0, 0, 1, 1))$。
3. 在$\mathcal{P}_2$中，过$1$、过$x$和过$1 + x + x^2$的三条直线。
4. 在实$2 \times 2$矩阵空间中，对称矩阵与满足$A^{\mathsf T} = -A$的矩阵。
:::

::: exercise exr:inv-projection-along {level=1}
1. 求向量$\mathbb{R}^2$沿过$(1, -1)$的直线方向在过$(1, 2)$的直线上的投影矩阵。验证$P^2 = P$。
2. 求向量$\mathbb{R}^3$沿过$(1, 0, 0)$的直线方向在平面$x + y + z = 0$上的投影矩阵。
:::

::: exercise exr:inv-diagonal-invariant {level=1}
设$D = \operatorname{diag}(1, 2, 3)$作用在$\mathbb{R}^3$上。

1. 证明由$\{e_1, e_2, e_3\}$的每个子集张成的子空间在$D$下不变。这样的子空间有多少个？
2. 求$D$的所有不变直线。
3. 平面$x = y$在$D$作用下是否不变？
4. 利用@lem:inv-restriction-diagonalizable证明$D$除第1部分所述的不变子空间外，没有其他不变子空间。
:::

::: exercise exr:inv-check-invariant {level=1}
设 $A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$。下列子空间中哪些在 $A$作用下不变：$\operatorname{span}(e_1)$，$\operatorname{span}(e_2)$，$\operatorname{span}(e_1, e_2)$，$\operatorname{span}(e_3)$，$\operatorname{span}(e_1 + e_3)$？对于每一个不变的子空间，给出其限制作用的矩阵。
:::

::: exercise exr:inv-rotation {level=2}
设$R$为$\mathbb{R}^3$关于$z$轴$L$绕角度$\theta$旋转，且满足$0 < \theta < \pi$。

1. 证明$R$的唯一实特征值是$1$，其对应的特征子空间为$L$。
2. 证明$R$的仅有的不变子空间是$\{0\}$、$L$、平面$L^\perp$和$\mathbb{R}^3$。对于平面$U \neq L^\perp$，考察$U \cap L^\perp$。
3. 当$\theta = \pi$时，会有什么变化？
:::

::: exercise exr:inv-derivative {level=2}
设$D$为$\mathcal{P}_n$上的求导算子。证明$D$的不变子空间为$\{0\}$和$\mathcal{P}_0, \mathcal{P}_1, \dots, \mathcal{P}_n$。从一个属于不变子空间$U$的次数最高的多项式出发。
:::

::: exercise exr:inv-shift {level=2}
设$L$是实数序列空间上的左移$L(a_0, a_1, a_2, \dots) = (a_1, a_2, a_3, \dots)$。

1. 证明每个实数$\lambda$都是$L$的特征值，并求其特征向量。
2. 证明满足$a_{k+2} = a_{k+1} + a_k$（对所有$k$）的序列构成一个$2$维不变子空间$U$。
3. 求矩阵$L|_U$在基$f = (1, 0, 1, 1, 2, \dots)$、$g = (0, 1, 1, 2, 3, \dots)$下的表示及其特征值。
:::

::: exercise exr:inv-quotient-matrix {level=2}
1. 设$A = \begin{bmatrix} 1 & 2 & 3 \\ 0 & 4 & 5 \\ 0 & 6 & 7 \end{bmatrix}$和$U = \operatorname{span}(e_1)$。求商算子$A/U$在基$e_2 + U$、$e_3 + U$下的矩阵，并将$A$的特征多项式因式分解。
2. 设$A = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}$和$U = \operatorname{span}((1, 1, 1))$。证明$U$是不变子空间，求商算子$A/U$在基$e_2 + U$、$e_3 + U$下的矩阵，并求$A$的特征值。
:::

::: exercise exr:inv-projection-eigen {level=2}
设$P$是空间$V$上的一个投影，该空间的维数为$n$。

1. 证明$P$的每个特征值都是$0$或$1$。
2. 证明$P$是可对角化的，其对角矩阵为$\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$。
3. 在$\mathbb{R}$上，证明$P$的迹等于它的秩。
:::

::: exercise exr:inv-compute-oblique {level=2 compute=true}
设$U = \operatorname{span}((1, 0, 1, 0), (0, 1, 0, 1))$和$W = \operatorname{span}((1, 1, 0, 0), (0, 0, 1, -1))$是$\mathbb{R}^4$中的子空间。

1. 用@alg:inv-oblique-projection或`examples/A2/proj`中的函数`Oblique`，求沿$W$方向到$U$上的投影$P$。验证$P^2 = P$，验证$P$在$W$上恒为$0$，并验证$P$的迹为$2$。
2. $P$是一个正交投影吗？
3. 将$W$中的第二个向量改为$(0, 0, 1, 1)$。算法会报告什么？为什么？
:::

::: exercise exr:inv-lean-kernel {level=2 lean=true}
设$S$和$T$是作用于$V$上的算子，满足$ST = TS$。证明$\ker T$和$\operatorname{im} T$在$S$下不变。给出两个作用于$\mathbb{R}^2$上的算子$S$和$T$，它们不交换，且$\ker T$不在$S$下不变的例子。
:::

::: lean exr:inv-lean-kernel
:::

::: exercise exr:inv-projection-family {level=3}
设$P_1, \dots, P_k$是$V$上的算子，对$i \neq j$和$P_1 + \dots + P_k = I$满足$P_i P_j = 0$。证明每个$P_j$都是投影，证明$V = \operatorname{im} P_1 \oplus \dots \oplus \operatorname{im} P_k$，并证明$P_j$是沿其余像子空间之和在$\operatorname{im} P_j$上的投影。这是@prop:inv-projection-family的逆命题，当$k = 2$时，它就是@thm:inv-projection-correspondence。
:::

::: exercise exr:inv-real-odd {level=3}
1. 证明奇数维实空间上的每个算子都有特征向量。
2. 设$A = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$。求特征值$\omega = e^{2\pi i/3}$的一个复特征向量，并利用@prop:inv-real-invariant的证明，找出$A$的一个不变平面。这个平面是哪个？
:::

::: exercise exr:inv-quotient-diagonalizable {level=3}
设$T$是有限维空间$V$上可对角化的算子，且$U$在$T$下不变。

1. 证明$U$有一个补子空间$W$，它在$T$下也不变。
2. 证明$T/U$是可对角化的。
3. 举例说明：对于一个可三角化但不可对角化的算子，这两部分都不成立。
:::

::: exercise exr:inv-triangularize-3 {level=3}
设$A = \begin{bmatrix} 1 & 1 & 0 \\ -1 & 3 & 0 \\ 1 & -1 & 2 \end{bmatrix}$。证明$2$是唯一特征值，求其特征子空间，并说明$A$不可对角化。然后求一个可逆矩阵$Q$，使$Q^{-1} A Q$为上三角矩阵。
:::

::: exercise exr:inv-commuting-projections {level=3}
设$P$和$Q$是$V$上的投影，且$PQ = QP$。证明$PQ$是投影，其像为$\operatorname{im} P \cap \operatorname{im} Q$，核为$\ker P + \ker Q$。在$\mathbb{R}^2$中举例说明当$PQ \neq QP$时$PQ$不一定是投影。
:::

::: exercise exr:inv-common-eigenvector-family {level=4 source=axler2024}
设$\mathcal{F}$是有限维复空间$V \neq \{0\}$上的算子集合，作为集合可以是无限的，且对$\mathcal{F}$中任意$S, T$都有$ST = TS$。证明$\mathcal{F}$中的所有算子都有一个公共特征向量。由此推出，存在$V$的一组基，使其中所有算子都成为上三角矩阵。
:::

::: exercise exr:inv-nilpotent-chain {level=4 source=roman2008}
设$S$是@ex:inv-shift在$F^n$上的移位，设$V_j$是由前$n - j$个分量都为$0$的向量组成的子空间，因此$\dim V_j = j$。证明$V_0, V_1, \dots, V_n$是$S$仅有的不变子空间。所以不变子空间构成一条链，任意两个都互相包含。再证明$\operatorname{diag}(0, 0, 1)$在$F^3$上有两个不变子空间，两者互不包含。
:::
