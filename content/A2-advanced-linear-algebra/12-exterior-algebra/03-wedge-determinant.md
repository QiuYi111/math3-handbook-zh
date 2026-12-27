---
title: 再看行列式
---

一个线性映射会移动向量，因此会移动若干个向量的楔积。这在每一阶外幂上给出一个线性映射，而在最高阶外幂$\Lambda^n V$上，它就是行列式。

::: proposition prop:wedge-induced (线性映射的外幂)
设$T : V \to W$为线性映射，且$k \ge 1$。存在唯一一个线性映射$\Lambda^k T : \Lambda^k V \to \Lambda^k W$，使得
$$ \Lambda^k T \, (v_1 \wedge \dots \wedge v_k) = T v_1 \wedge \dots \wedge T v_k \quad \text{for all } v_1, \dots, v_k \in V . $$
对于线性映射 $S : U \to V$ 和 $T : V \to W$，有$\Lambda^k (T S) = \Lambda^k T \circ \Lambda^k S$，以及$\Lambda^k \mathrm{id}_V = \mathrm{id}$。
:::

::: proof
映射 $(v_1, \dots, v_k) \mapsto T v_1 \wedge \dots \wedge T v_k$是 $k$-线性的，因为 $T$是线性的，而楔积是 $k$-线性的，且它具有交替性，因为两个相等的 $v_i$会产生两个相等的 $T v_i$。@def:wedge-exterior-power的普遍性质给出 $\Lambda^k T$。等式 $\Lambda^k(TS) = \Lambda^k T \circ \Lambda^k S$的两边都将 $u_1 \wedge \dots \wedge u_k$映射到 $TSu_1 \wedge \dots \wedge TSu_k$，且楔积张成 $\Lambda^k U$，因此这两个线性映射相等。同样的论证也得到 $\Lambda^k \mathrm{id} = \mathrm{id}$。
:::

::: lean prop:wedge-induced
:::

## 最高阶外幂

设$\dim V = n$。由@thm:wedge-basis可知，空间$\Lambda^n V$的维数为$\binom{n}{n} = 1$。从一条一维直线到自身的线性映射就是乘以一个数。因此，对于空间$V$上的算子$T$，存在唯一的数$d$，使得对所有$\omega \in \Lambda^n V$都有$\Lambda^n T(\omega) = d\, \omega$，而它的定义不依赖基底的选取。

::: theorem thm:wedge-det-top (行列式是对最高阶外幂的作用)
设$T$是定义在维数为$n \ge 1$的空间$V$上的算子，且$A$是$T$在基$e_1, \dots, e_n$下的矩阵。则
$$ T v_1 \wedge \dots \wedge T v_n = \det A \; v_1 \wedge \dots \wedge v_n \quad \text{for all } v_1, \dots, v_n \in V . $$ {#eq:wedge-det-top}
所以上面的数$d$就是$\det A$，并且$\det A$对$T$在所有基底下的矩阵都相同。
:::

::: proof
$A$的第$j$列是$T e_j$的坐标。由@eq:wedge-coords（取$k = n$）可知，恰有一个集合$S = \{1, \dots, n\}$，且$A_S = A$，因此$T e_1 \wedge \dots \wedge T e_n = \det A \; e_1 \wedge \dots \wedge e_n$。由于$e_1 \wedge \dots \wedge e_n$张成$\Lambda^n V$，映射$\Lambda^n T$就是乘以$\det A$，而这正是@eq:wedge-det-top。数$d$的定义不依赖基底，所以每个基底都给出相同的$\det A$。
:::

::: lean thm:wedge-det-top
:::

我们把算子$T$的行列式$\det T$定义为这个数。所以相似矩阵的行列式相同，因为行列式属于算子本身。@fig:wedge-det-volume展示了该定理在平面上的情形：单位正方形变成有向面积为$\det T$的平行四边形。

::: figure fig:wedge-det-volume {fig=a2-wedge-det-volume width=0.95}
(a) $T = \begin{bmatrix} 1.5 & 0.5 \\ 0.25 & 1.75 \end{bmatrix}$把灰色的单位正方形映成由$T e_1$和$T e_2$张成的平行四边形，所以$T e_1 \wedge T e_2 = 2.5\, e_1 \wedge e_2$。(b) $S = \begin{bmatrix} 0.5 & 1.5 \\ 1.25 & 0.75 \end{bmatrix}$给出$S e_1 \wedge S e_2 = -1.5\, e_1 \wedge e_2$：面积为$1.5$，并且从$S e_1$到$S e_2$的转向是顺时针的。
:::

::: corollary cor:wedge-det-rules (行列式的法则)
设$S$和$T$是作用于$V$的算子，满足$\dim V = n$。

1. $\det(ST) = \det S \det T$和$\det \mathrm{id} = 1$。
2. $T$可逆当且仅当$\det T \ne 0$。
:::

::: proof
由@prop:wedge-induced得$\Lambda^n(ST) = \Lambda^n S \circ \Lambda^n T$。右边先乘以$\det T$，再乘以$\det S$，所以得$\det(ST) = \det S \det T$，再由$\Lambda^n \mathrm{id} = \mathrm{id}$得$\det \mathrm{id} = 1$。若$T$可逆，则$\det T \det T^{-1} = \det \mathrm{id} = 1$，所以$\det T \ne 0$。若$T$不可逆，则对某个基底$e_i$，$T e_1, \dots, T e_n$线性相关，所以由@prop:wedge-alternating-rules的第 4 部分，它们的楔积$\det T \; e_1 \wedge \dots \wedge e_n$为 0。
:::

::: lean cor:wedge-det-rules
:::

在 A1 中，乘积公式@thm:det-product需要用到初等矩阵，并对不可逆矩阵单独论证。这里它只是$\Lambda^k(ST) = \Lambda^k S \circ \Lambda^k T$的一个特例。

## 复合矩阵

对于$k < n$，映射$\Lambda^k T$在基底$e_S$下也有一个矩阵。它的元素是$T$的矩阵的$k \times k$阶子式。我们记$A[S, T]$为$A$在行集$S$和列集$T$上的子矩阵。

::: proposition prop:wedge-compound ($\Lambda^k A$ 的矩阵) {lean="none: Mathlib has the basis of an exterior power, but not the compound matrix of a matrix"}
设$A$是$m \times n$矩阵，看作映射$F^n \to F^m$，且$1 \le k \le \min(m, n)$。在$\Lambda^k F^n$的基底$e_T$和$\Lambda^k F^m$的基底$e_S$下，$\Lambda^k A$的矩阵在行$S$、列$T$处的元素是$\det A[S, T]$。这个$\binom{m}{k} \times \binom{n}{k}$矩阵称为$k$阶复合矩阵$C_k(A)$，并且有$C_k(AB) = C_k(A)\, C_k(B)$。
:::

::: proof
对于$T = \{t_1 < \dots < t_k\}$和$\Lambda^k A (e_T) = A e_{t_1} \wedge \dots \wedge A e_{t_k}$，$t_1, \dots, t_k$的楔积等于$A$。由@eq:wedge-coords，它在$e_S$上的系数是这些列在行集$S$上的子式，即$\det A[S, T]$。乘积法则用矩阵写成$\Lambda^k(AB) = \Lambda^k A \circ \Lambda^k B$。
:::

@fig:wedge-compound展示了一个$3 \times 3$矩阵的复合矩阵中的一个元素。

::: figure fig:wedge-compound {fig=a2-wedge-compound width=0.95}
(a) $A = \begin{bmatrix} 1 & 2 & 0 \\ 3 & 1 & 2 \\ 0 & 1 & 1 \end{bmatrix}$，其中行 $\{1, 2\}$ 和列 $\{1, 3\}$ 加了底纹。 (b) 复合矩阵 $C_2(A)$，即 $\Lambda^2 A$ 在基 $e_{12}, e_{13}, e_{23}$ 下的矩阵。行 $12$、列 $13$ 处加了底纹的元素是子式 $\det \begin{bmatrix} 1 & 0 \\ 3 & 2 \end{bmatrix} = 2$。这里 $\det A = -7$，且 $\det C_2(A) = 49$。
:::

复合矩阵的乘积法则包含一个经典公式。取$k$等于乘积中较小的尺寸。

::: corollary cor:wedge-cauchy-binet (柯西—比内公式) {lean="none: Mathlib has no Cauchy-Binet formula for the determinant of a product of rectangular matrices"}
设$A$为一个$k \times n$矩阵，$B$为一个$n \times k$矩阵，则
$$ \det(AB) = \sum_{S} \det A[\{1, \dots, k\}, S] \; \det B[S, \{1, \dots, k\}] , $$ {#eq:wedge-cauchy-binet}
其中$S$遍历$\{1, \dots, n\}$的所有含$k$个元素的子集。若$k > n$，则这个和为空，且$\det(AB) = 0$。
:::

::: proof
空间$\Lambda^k F^k$有一个基元素$e_{\{1, \dots, k\}}$，所以由@thm:wedge-det-top，$C_k(AB)$就是$1 \times 1$矩阵乘以$\det(AB)$。矩阵$C_k(A)$只有一行，元素为$\det A[\{1, \dots, k\}, S]$，而$C_k(B)$只有一列，元素为$\det B[S, \{1, \dots, k\}]$。因此@eq:wedge-cauchy-binet就是$C_k(AB) = C_k(A) C_k(B)$。当$k > n$时，有$\Lambda^k F^n = 0$，而$\Lambda^k(AB)$通过零空间。
:::

::: check chk:wedge-determinant
1. 对于作用在 $F^2$ 上的算子 $T(x, y) = (x + y, 2y)$，计算 $T e_1 \wedge T e_2$，并读出 $\det T$。
2. 设$A$为$3 \times 3$。问$C_2(A)$的大小是多少？$C_3(A)$又是多少？
3. 用@eq:wedge-cauchy-binet求$\det(AB)$，其中$A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix}$和$B = A^{\mathsf T}$。
:::
