---
title: 施布特亚种
---

## 主元位置

高斯消元法使每个子空间恰好对应一个简化阶梯形矩阵。如果我们按主元的位置对子空间进行排序，格拉斯曼流形便分解为若干简单部分。

看$\mathrm{Gr}(2, 4)$。两个主元位于四个列中的两个，因此有六种情况（@fig:grsm-cells）。在每种情况下，标记星号的项是自由项。

::: figure fig:grsm-cells {fig=g7-grsm-cells width=0.95}
$\mathrm{Gr}(2, 4)$的六种简化阶梯形，对应列$0, 1, 2, 3$，按自由变量的个数排序。一条线段从一个形连到在极限下可化为它的形。因此，较低的胞腔中的点位于较高的胞腔的闭包内。
:::

主元这一概念不依赖矩阵也有意义。设$E_i = \langle e_i, \dots, e_{n - 1} \rangle$为$k^n$中前$i$个分量均为$0$的向量构成的空间。这些子空间构成一个旗（flag）。
$$ k^n = E_0 \supset E_1 \supset \dots \supset E_{n - 1} \supset E_n = 0 , \qquad \dim E_i = n - i . $$ {#eq:grsm-flag}
我们固定这个旗（flag）。对于$W \in \mathrm{Gr}(r, n)$，数$\dim (W \cap E_i)$从$r$递减到$0$。每走一步，它减少$0$或$1$。因此，恰好有$r$次跳跃。

::: definition def:grsm-schubert (Schubert胞)
设 $0 < r < n$，且设 $I \subset \{ 0, \dots, n - 1 \}$有 $r$个元素。**Schubert cell** $C_I$是所有满足条件的 $W \in \mathrm{Gr}(r, n)$的集合，其中数字 $i$与 $W \cap E_i \ne W \cap E_{i + 1}$构成 $I$的元素。$C_I$在 $\mathrm{Gr}(r, n)$中的闭包 $X_I$是一个 **Schubert variety**。
:::

::: lean def:grsm-schubert
:::

::: theorem thm:grsm-cells (格拉斯曼流形的胞腔) {lean="none: Mathlib has no reduced echelon form of subspaces and no Grassmannian as a variety, so the cells and their dimensions have no statement there"}
设 $0 < r < n$，且设 $I = \{ i_1 < \dots < i_r \}$是 $\{ 0, \dots, n - 1 \}$的子集。

1. 当且仅当$W$的简化阶梯矩阵的主元位于$I$列时，成立$W \in C_I$。细胞$C_I$是图表$G_I$的一个闭集。它同构于$\mathbb{A}^{d(I)}$，其中$d(I)$是满足$(i, j)$、$i \in I$、$j \notin I$和$i < j$的数对的个数。
2. $\mathrm{Gr}(r, n)$是它的$\binom{n}{r}$个Schubert胞腔的不交并。
3. 设$k$是$\mathbb{F}_q$的代数闭包。$\mathrm{Gr}(r, n)$中坐标在$\mathbb{F}_q$中的点的个数是
$$ \sum_I q^{d(I)} = \prod_{i = 0}^{r - 1} \frac{q^n - q^i}{q^r - q^i} . $$ {#eq:grsm-count}
:::

::: proof
1. 设$W \in C_I$。对每个$l$，选取一个不在$E_{i_l + 1}$中的向量$w_l \in W \cap E_{i_l}$，并缩放它，使其在第$i_l$列的元为$1$。$w_l$在前面各列中的元为$0$。因此，以$w_1, \dots, w_r$为行的矩阵是主元位于第$I$列的阶梯形矩阵。从上面的行减去下面各行的倍数，直到使$I$中的列构成单位矩阵。我们就得到$W$的简化阶梯形矩阵$X$。

   反过来，设$X$是主元位于$I$的简化阶梯形矩阵，而$W$是它的行空间。在用系数$\ne 0$对各行作线性组合时，设第$l$行是第一个系数$\ne 0$的行。这时该组合的第一个非零元$\ne 0$位于第$i_l$列。因此，$W$的跳跃恰好是$I$的元素。

   $X$的列$I$构成单位矩阵。所以$W$位于图卡$G_I$中，且$X$是@prop:grsm-charts的矩阵。在图卡的坐标$x_{lj}$中，胞腔由方程$x_{lj} = 0$给出，其中$j < i_l$。这是$\mathbb{A}^{r(n - r)}$的线性子空间。它的自由坐标是满足$j \notin I$和$j > i_l$的$x_{lj}$，所以共有$d(I)$个。
2. 每个$W$恰好有一组跳跃。
3. *我们计数的对象。* 设$W$的普吕克坐标在$\mathbb{F}_q$中，这里坐标已乘以同一个公共因子。在包含$W$的坐标图$G_I$中，矩阵$X$的元素为$\pm p_J/p_I$，或为$0$，或为$1$。因此$W$在$\mathbb{F}_q^n$中有一个基。反过来，$\mathbb{F}_q^n$的$r$维子空间有定义在$\mathbb{F}_q$上的简化阶梯形矩阵，这个矩阵给出$\mathrm{Gr}(r, n)$中一个坐标在$\mathbb{F}_q$中的点。简化阶梯形矩阵由该子空间唯一确定。所以我们计数的就是$\mathbb{F}_q^n$中的$r$维子空间。

   *两个计数。* 根据第1部分，主元位于$I$的有$q^{d(I)}$个。这给出求和。对于乘积，计数$\mathbb{F}_q^n$中$r$个线性无关向量的有序组。已有$i$个向量后，下一个向量必须落在含$q^i$个元素的空间之外。因此共有$\prod_{i = 0}^{r - 1} (q^n - q^i)$个这样的有序组。每个子空间有$\prod_{i = 0}^{r - 1} (q^r - q^i)$个这样的有序组作为基。
:::

::: example ex:grsm-count (有限域上的空间中直线)
我们写$C_{01}$表示$C_{\{ 0, 1 \}}$，依此类推。对于$\mathrm{Gr}(2, 4)$，数字$d(I)$是
$$ d(01) = 4 , \quad d(02) = 3 , \quad d(03) = d(12) = 2 , \quad d(13) = 1 , \quad d(23) = 0 . $$
$\mathbb{P}^3$在$\mathbb{F}_q$上的直线条数是
$$ q^4 + q^3 + 2q^2 + q + 1 = (q^2 + 1)(q^2 + q + 1) . $$ {#eq:grsm-lines-count}
乘积公式给出同样的结果：$(q^4 - 1)(q^4 - q)/((q^2 - 1)(q^2 - q)) = (q^2 + 1)(q^3 - 1)/(q - 1)$。对于$q = 2, 3, 4, 5$，直线条数分别为$35$、$130$、$357$和$806$（@fig:grsm-count）。`examples/G7/grassmannian`中的程序列出了$q = 2$和$q = 3$时的所有点对，计算它们的普吕克坐标，并找出$35$条和$130$条不同的直线。
:::

::: figure fig:grsm-count {fig=g7-grsm-count width=0.85}
$\mathbb{P}^3$在$\mathbb{F}_q$上的直线，按Schubert胞腔排序。每根条表示该胞腔所占的比例，总条数写在右边。开胞腔所占的比例随$q$增大。
:::

## 一条直线的六个位置

对于$\mathbb{P}^3$中的直线，旗（flag）@eq:grsm-flag由一个点、一条直线和一个平面依次包含而成：
$$ P = [e_3] , \qquad M = \{ x_0 = x_1 = 0 \} , \qquad H = \{ x_0 = 0 \} , \qquad P \in M \subset H . $$
直线的胞腔$L$说明$L$相对于这个旗（flag）的位置。例如，$L \in C_{12}$表示$L$包含于$H = \mathbb{P}(E_1)$，与$M = \mathbb{P}(E_2)$交于一个点，并且不包含$P$。Schubert簇则由更弱的条件给出。

| 胞腔 | $d(I)$ | 胞腔$C_I$中的直线$L$ | 闭包$X_I$中的直线$L$ |
| --- | --- | --- | --- |
| $C_{01}$ | $4$ | $L \cap M = \emptyset$ | 所有直线 |
| $C_{02}$ | $3$ | $L$与$M$交于一点，不包含$P$，且$L \not\subset H$ | $L$与$M$相交 |
| $C_{03}$ | $2$ | $P \in L$, $L \not\subset H$ | $P \in L$ |
| $C_{12}$ | $2$ | $L \subset H$, $P \notin L$ | $L \subset H$ |
| $C_{13}$ | $1$ | $P \in L \subset H$, $L \ne M$ | $P \in L \subset H$ |
| $C_{23}$ | $0$ | $L = M$ | $L = M$ |

为了得到最后一列，我们需要闭包。如果对所有$l$都有$j_l \ge i_l$，就记作$J \ge I$，其中两个集合的元素都按递增顺序排列。对$\{ 0, 1, 2, 3 \}$的含两个元素的子集，这个顺序就是@fig:grsm-cells中的顺序，较大的集合排在下方。

::: proposition prop:grsm-closure (胞腔的闭包) {lean="none: Mathlib has no Zariski topology on the Grassmannian, so the closures of the Schubert cells have no statement there"}
1. 对每个集合$I$，满足$J \ge I$的胞腔$C_J$的并集在$\mathrm{Gr}(r, n)$中是闭的。这个并集由满足以下条件的点组成：对所有不满足$J \ge I$的$J$，都有$p_J = 0$。它包含$X_I$。
2. 对于$\mathrm{Gr}(2, 4)$这个并集等于$X_I$。
:::

::: proof
我们证明第一部分。第二部分是@exr:grsm-closure。

设$W \in C_I$，其简化阶梯形矩阵为$X$；设$J$是一个集合，对某个$l$有$j_l < i_l$。在$X$的第$l, \dots, r$行中，第$i_l$列之前的各列元素都是$0$。因此，在列取$J$的$r \times r$矩阵中，这$r - l + 1$行在前$l$列都是$0$。它们至多有$r - l$个其他列，所以线性相关，从而$p_J(W) = 0$。因此，$p_J \ne 0$在$C_I$上可能成立，只当$J \ge I$。另一方面，$p_I(W) = 1$。

设$Z_I$为由所有满足以下条件的点组成的闭集：对每个$J \not\ge I$都有$p_J = 0$。胞腔$C_{I'}$中的点$W$，若$I' \ge I$，则属于$Z_I$：若$p_J(W) \ne 0$，则$J \ge I' \ge I$。胞腔$C_{I'}$中的点$W$，若$I' \not\ge I$，则不属于$Z_I$，因为$p_{I'}(W) \ne 0$。所以$Z_I$就是命题中的并集。它包含$C_I$，并且是闭集，因此包含$X_I$。
:::

每个胞腔都是光滑的，因为它同构于仿射空间。但Schubert簇可以是奇异的：$X_{02}$，即与$M$相交的直线集合，在$M$处有一个奇点（@exr:grsm-cone）。

::: check chk:grsm-schubert
1. 过$[0 : 1 : 1 : 0]$和$[0 : 1 : 0 : 1]$的直线在哪个胞腔中？它的简化阶梯形矩阵是什么？
2. 列出$\mathrm{Gr}(2, 5)$中的数$d(I)$，并用两种方法求出$\mathbb{P}^4$在$\mathbb{F}_2$上的直线条数。
3. 在$\mathbb{F}_q$上有多少条直线与固定直线$M$相交于$\mathbb{P}^3$，且包含$M$本身？请利用各胞腔。
:::
