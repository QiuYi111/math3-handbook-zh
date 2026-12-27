---
title: Nakayama引理
---

## 引理

对双边理想$I$和左模$M$，由$a_i \in I$的有限和$\sum a_i m_i$组成的集合$IM$是子模（@sec:lmod-carry-over）。

::: theorem thm:jrad-nakayama (Nakayama引理)
设$M$是有限生成的左$R$-模，且$J = J(R)$。

1. 如果 $JM = M$，那么 $M = 0$。
2. 如果$N$是子模且$N + JM = M$，则$N = M$。
:::

::: proof
1. 假设$M \neq 0$，取生成元$m_1, \dots, m_n$，使$n \geq 1$尽可能小。由于$m_1 \in JM$，且$JM$中每个元素都是形如$\sum a_k y_k$的和，其中$a_k \in J$，$y_k$是$m_i$的组合，所以可得$m_1 = r_1 m_1 + \dots + r_n m_n$，其中所有$r_i \in J$。这里用到$J$是双边的（@thm:jrad-characterizations）。所以$(1 - r_1) m_1 = r_2 m_2 + \dots + r_n m_n$。由@thm:jrad-characterizations，$1 - r_1$是单位。所以$m_1$是$m_2, \dots, m_n$的组合，因而这$n - 1$个元素生成$M$。这与$n$的选取矛盾。

2. 商$M/N$是有限生成的，且$J(M/N) = (JM + N)/N = M/N$。由1可知，$M/N = 0$。
:::

::: lean thm:jrad-nakayama
:::

这就是**中山引理**。该证明把@exr:proj-kaplansky从局部交换环推广到任意环。

该引理需要有限生成。设$R = \mathbb{Z}_{(p)}$，即分子为$a/b$、分母满足$p \nmid b$的分数。它的根是$p\mathbb{Z}_{(p)}$，因为$R$是局部环。模$M = \mathbb{Q}$满足$pM = M$，因为$x = p \cdot (x/p)$，所以$J(R)M = M$，且$M \neq 0$。这里$\mathbb{Q}$在$\mathbb{Z}_{(p)}$上不是有限生成的。对有限个分数，存在$e$，使得用$p^e$乘每个分数后，分母都不含$p$。它们的组合也一样，所以$1/p^{e+1}$不是其中之一。

## 提升生成元

::: corollary cor:jrad-lift-generators (模根的生成元)
设$M$是有限生成的，且$m_1, \dots, m_n \in M$的像生成$M/J(R)M$。则$m_1, \dots, m_n$生成$M$。
:::

::: proof
设 $N = Rm_1 + \dots + Rm_n$。每个 $m \in M$ 模 $J(R)M$ 同余于 $\sum r_i m_i$，因此 $N + J(R)M = M$。由 @thm:jrad-nakayama 得 $N = M$。
:::

::: lean cor:jrad-lift-generators
:::

取$R = \mathbb{Z}/4$，其中$J(R) = (2)$，并取$M = R^2$（@fig:jrad-nakayama）。则$JM = 2M$有$4$个元素，且$M/JM \cong (\mathbb{Z}/2)^2$。$u = (1, 2)$和$v = (2, 3)$的像为$(1, 0)$和$(0, 1)$，它们生成$(\mathbb{Z}/2)^2$。所以$u$和$v$生成$M$。事实上，以$u$和$v$为列的矩阵，其行列式为$3 - 4 = -1$，它是$\mathbb{Z}/4$的单位。所以该理想必须包含在根中。对$M = \mathbb{Z}$，$3$的像生成$M/5M$，但$3$不生成$\mathbb{Z}$。这里$5\mathbb{Z} \not\subseteq J(\mathbb{Z}) = 0$。

::: figure fig:jrad-nakayama {fig=a6-jrad-nakayama width=0.85}
左：$M = (\mathbb{Z}/4)^2$的$16$个元素，其中$JM = 2M$的$4$个元素为强调色。右：商$M/JM \cong (\mathbb{Z}/2)^2$。$u = (1, 2)$和$v = (2, 3)$的像为商中的基$(1, 0)$和$(0, 1)$，所以它们生成$M$。
:::

## 局部环上的最小生成集

若$M$的生成集的任何真子集都不能生成$M$，则称它为极小生成集。在$\mathbb{Z}$上，$\{1\}$和$\{2, 3\}$都是$\mathbb{Z}$的极小生成集，但大小不同。在局部环上不会发生这种情况。

::: proposition prop:jrad-minimal-generators (极小生成集) {lean="none: this library has not stated the minimal generating sets and the bases yet"}
设$R$是一个局部环，具有$\mathfrak{m} = J(R)$和$D = R/\mathfrak{m}$，且设$M$是有限生成的。则$M/\mathfrak{m}M$是除环$D$上的有限维向量空间，其维数为$d$。一个有限集$m_1, \dots, m_n$是$M$的一个极小生成集，当且仅当它的像构成$M/\mathfrak{m}M$的一个基。因此，每一个极小生成集都有$d$个元素。
:::

::: proof
理想 $\mathfrak{m}$ 零化 $M/\mathfrak{m}M$，因此 $M/\mathfrak{m}M$ 是一个 $D$-模，由 $M$ 的任意生成元的像张成。令 $m_1, \dots, m_n$ 为一个极小生成集。这些像张成该模。若它们线性相关，则其中一个像位于其余像的张成中。于是这些其余像张成 $M/\mathfrak{m}M$，由 @cor:jrad-lift-generators 可知它们生成 $M$，与极小性矛盾。因此这些像构成一组基。反之，若这些像构成一组基，则 $m_i$ 由 @cor:jrad-lift-generators 生成 $M$。任何真子集的像不能张成，因此不能生成 $M$。由 @thm:lmod-ibn-division，$D$ 向量空间的基具有相同的大小。
:::

在 $R = k[[x, y]]$ 中，单位是常数项 $\neq 0$ 的幂级数，因此 $R$ 是局部环，其极大理想为 $\mathfrak{m} = (x, y)$。令 $I = (x^2, xy, y^2)$。则 $\mathfrak{m}I$ 是由次数低于 $3$ 的项组成的幂级数集合，而 $I/\mathfrak{m}I$ 有基 $x^2$、$xy$、$y^2$。因此 $I$ 的每个极小生成集都有 $3$ 个元素。集合 $\{x^2, xy, y^2, x^2 + y^3\}$ 生成 $I$，但不是极小的，因为 $x^2 + y^3$ 和 $x^2$ 的像相同。

## 局部环上的投射模

::: proposition prop:jrad-local-free (局部环上的投射模是自由模。)
设$R$为局部环。每个有限生成的左$R$-模$P$都是自由模。
:::

::: proof
设$\mathfrak{m} = J(R)$、$D = R/\mathfrak{m}$，并选取$x_1, \dots, x_n \in P$，使其像构成$P/\mathfrak{m}P$的一个基。设$p : R^n \to P$把$e_i$映射到$x_i$。由@cor:jrad-lift-generators可知它是满射。由于$P$是投射模，$p$分裂（@thm:proj-equivalent），因此 $R^n \cong P \oplus K$，其中 $K = \ker p$。于是$K$是$R^n$在投影下的像，故为有限生成。对$\mathfrak{m}$取商得$D^n \cong P/\mathfrak{m}P \oplus K/\mathfrak{m}K$。由维数可得$n = n + \dim_D K/\mathfrak{m}K$，所以$K = \mathfrak{m}K$。由@thm:jrad-nakayama，$K = 0$，且$p$是同构。
:::

::: lean prop:jrad-local-free
:::

没有局部条件，该命题不成立。在$T_2(k)$中（它不是局部环），第一列 $T_2(k) E_{11} = k E_{11}$ 是环的一个直和项，因此是投射模。它的维数是$1$，而自由模$T_2(k)^n$的维数是$3n$。

::: check chk:jrad-nakayama
1. $(3, 1)$ 和 $(1, 3)$ 能生成 $(\mathbb{Z}/9)^2$ 吗？
2. 在$\mathbb{Z}_{(3)}$上，$\{2, 3\}$是环的一个极小生成集吗？一个极小生成集包含多少个元素？
3. 求 $k[[x]]$ 的理想 $(x^2, x^3)$ 的一个极小生成集。
:::
