---
title: 闭集
---

在$\mathbb{R}^2$和$\mathbb{C}^2$上有距离。在$\mathbb{F}_p$的代数闭包上，没有可用的距离，但仍然有曲线，以及它们的方程。有一种拓扑只用方程，不用别的，它在任何域上都有效。

## 仿射空间及其拓扑

::: definition def:avar-affine-space (仿射空间)
对于$n \geq 0$，$k$上的**仿射$n$-空间**是满足$a_i \in k$的点$a = (a_1, \dots, a_n)$的集合$\mathbb{A}^n = k^n$。多项式$f \in k[x_1, \dots, x_n]$是它的函数，在点$a$处的值为$f(a)$。我们称$\mathbb{A}^1$为仿射直线，$\mathbb{A}^2$为仿射平面。
:::

::: lean def:avar-affine-space
:::

回顾A4@def:noeth-variety：多项式集$S$的零点集$V(S)$，以及点集$X$的理想$I(X)$。仿射簇是形如$V(S)$的集合，它可以是空集，也可以有几块。本章中“簇”指“仿射簇”。

::: definition def:avar-topology (代数簇的扎里斯基拓扑)
$\mathbb{A}^n$的扎里斯基拓扑是那些在$\mathbb{A}^n$中作为仿射变种的闭集构成的拓扑。**变种的扎里斯基拓扑**$X \subseteq \mathbb{A}^n$是指其作为子空间的拓扑。$X$的闭子集称为$X$的闭子变种，或简称子变种。
:::

::: lean def:avar-topology
:::

这是一个拓扑。集合$\emptyset = V(1)$和$\mathbb{A}^n = V(0)$是闭集。两个闭集的并集是闭集，因为$V(J) \cup V(J') = V(JJ')$（A4，@prop:noeth-variety-operations）。任意族的交集是闭集：一个点位于每一个$V(J_i)$当且仅当它在所有$J_i$中的所有多项式处都是零点。由于$X$本身是闭集，它的闭子集就是包含于$X$的代数簇。

一个集合$E \subseteq \mathbb{A}^n$的闭包可以写出来。它是
$$ \overline{E} = V(I(E)) . $$ {#eq:avar-closure}
确实，$V(I(E))$是闭集且包含$E$。若一个闭集$V(J)$包含$E$，则每一个$f \in J$在$E$上恒为零，因此$J \subseteq I(E)$和$V(I(E)) \subseteq V(J)$。

::: example ex:avar-line-closed (仿射直线)
设$V(J) \subseteq \mathbb{A}^1$。则$k[x]$的理想$J$由一个多项式$f$生成。若$f = 0$，则$V(J) = \mathbb{A}^1$。否则，$V(J)$是$f$的根的集合，是一个有限集。每个有限集$\{a_1, \dots, a_r\}$都会出现，只要取$f = (x - a_1) \cdots (x - a_r)$。因此，直线的闭集就是有限集和整条直线，$\mathbb{A}^1$上的扎里斯基拓扑是余有限拓扑。
:::

在平面中，除了有限点集之外，还有曲线，且没有别的（@fig:avar-closed-sets）。

::: proposition prop:avar-plane-closed (平面的闭集）Mathlib 中没有 V(f, g) 的有限性) for coprime f, g in k[x, y], which needs resultants or Bezout for plane curves"}
1. 若$f, g \in k[x, y]$除了常数外没有公因式，则$V(f, g)$是有限集。
2. $\mathbb{A}^2$中每个不等于$\mathbb{A}^2$的闭集，都是一个有限集与一个集合$V(d)$的并集，其中$d \in k[x, y]$，$d \neq 0$。
:::

::: proof
我们同时证明这两部分。设$Z = V(f_1, \dots, f_m)$，其中多项式$f_i$不全为$0$（A4，@prop:noeth-varieties-stop）。设$d$为它们在$k[x, y]$（一个唯一分解整环）中的最大公因式，并设$f_i = dg_i$。所有$dg_i$在某一点处为$0$，当且仅当$d$为$0$或所有$g_i$在该点处均为$0$。因此$Z = V(d) \cup V(g_1, \dots, g_m)$，且这些$g_i$除常数外没有公因式。只需证明$V(g_1, \dots, g_m)$是有限的。

在$K[y]$中，$K = k(x)$是主理想整环。假设$g_i$有一个公共因子$h \in K[y]$，其在$y$中的次数至少为$1$。乘以$K$中的一个元素，可使$h \in k[x][y]$成为本原多项式。令$g_i \neq 0$。则$g_i = (r/s)\,hh_i$，其中$r, s \in k[x]$互素且$h_i \in k[x][y]$为本原多项式。乘积$hh_i$由高斯引理（A4，@thm:pring-gauss-lemma）知为本原多项式，因此$s\,g_i = r\,hh_i$表明$s$整除$r$。故$s$为常数，且$h$整除$k[x, y]$中的每一个$g_i$，矛盾。所以$g_i$生成$K[y]$的单位理想，且$1 = \sum_i c_ig_i$与$c_i \in K[y]$。乘以系数的公分母$s(x) \neq 0$，得$s(x) = \sum_i b_ig_i$，其中$b_i \in k[x, y]$。在$g_i$的公共零点$(a, b)$处有$s(a) = 0$，因此$a$的取值是有限的。同样地，交换$x$与$y$后，$b$的取值也是有限的。故$V(g_1, \dots, g_m)$是有限的。
:::

::: figure fig:avar-closed-sets {fig=g7-avar-closed-sets width=0.95}
三个由实点构成的集合。左图：直线上的闭集要么是有限集，要么是整条直线。中图：平面上的一个闭集，是抛物线、一条直线和两个点的并集。右图：实点构成的圆盘不是闭集。它在扎里斯基拓扑中的闭包是整个平面。
:::

考虑图@fig:avar-closed-sets所示的圆盘，设$f \in \mathbb{C}[x, y]$在每一个满足$a^2 + b^2 < 1$的实点$(a, b)$处都为零。对于固定的实数$a$，若$|a| < 1$，则多项式$f(a, y)$有无穷多个根，所以它恒为$0$。因此，$f$作为$y$的多项式，其每个系数都有无穷多个根$a$，故$f = 0$。由@eq:avar-closure可知，圆盘的闭包是$\mathbb{A}^2$。

闭集因此是小的，开集是大的。在直线上，两个有限集的补集一定相交，因为$k$是无限的。所以$\mathbb{A}^1$上的扎里斯基拓扑不是豪斯多夫的，尽管点是闭集。

## 不可约变种

::: definition def:avar-irreducible (不可约变种)
一个仿射簇$X$是**不可约簇**，如果它是不可约的拓扑空间：$X \neq \emptyset$，且$X$不是两个都不同于$X$的闭集的并集。
:::

::: lean def:avar-irreducible
:::

这就是 A7，@def:prsp-irreducible，用于扎里斯基拓扑。一条直线是不可约的，而两条坐标轴$V(xy) = V(x) \cup V(y)$不是。

::: proposition prop:avar-dense (开集是稠密的) {lean="none: the Lean files state the Zariski topology, but Mathlib has no irreducibility of k^n in it as a set of points, nor the density of open sets in an irreducible variety in this form"}
1. $\mathbb{A}^n$对每一个$n \geq 0$都是不可约的。
2. 设$X$为不可约变种，$U \subseteq X$为非空开集。则$U$在$X$中稠密，且$U$不可约。$X$的任意两个非空开子集相交。
3. 设$X$和$U$如第2部分所述。一个在$U$上恒为零的多项式也在$X$上恒为零。
4. 一个有多个点的不可约变种不是豪斯多夫的。
:::

::: proof
1. 若多项式$f \in k[x_1, \dots, x_n]$对所有$a \in k^n$都满足$f(a) = 0$，则它是$0$。对$n = 1$，这成立是因为$k$是无限的；归纳步骤就是上面圆盘的论证。假设$\mathbb{A}^n = Z_1 \cup Z_2$，其中$Z_i \neq \mathbb{A}^n$都是闭集。选取$f_i \neq 0$属于$I(Z_i)$。则$f_1f_2$在整个$\mathbb{A}^n$上为零，所以$f_1f_2 = 0$。这在整环中是不可能的。
2. $X = \overline{U} \cup (X \setminus U)$是两个闭集的并集，且$X \setminus U \neq X$。因此$\overline{U} = X$。若$U'$是另一个非空开集，且$U \cap U' = \emptyset$，则$U \subseteq X \setminus U'$，这是一个比$X$小的闭集，且$U$不是稠密的。最后，设$U = (U \cap Z_1) \cup (U \cap Z_2)$，其中$Z_1, Z_2$在$X$中是闭集。则$U \subseteq Z_1 \cup Z_2$，所以$X = \overline{U} \subseteq Z_1 \cup Z_2$。因此有一个$Z_i$是$X$，且$U \cap Z_i = U$。
3. 多项式$X$的零点构成一个闭集，包含$U$，因此也包含$\overline{U} = X$。
4. 在豪斯多夫空间中，两个不同的点有不相交的开邻域，而第二部分排除了这一点。
:::

第三部分是一种证明方法：在非空开集上证明一个多项式恒等式，其中额外条件有助于证明。

::: example ex:avar-cayley-hamilton (用稠密性证明凯莱-哈密顿定理)
$k$上的$n \times n$矩阵构成仿射空间$\mathbb{A}^{n^2}$，以矩阵的元素作为坐标。设$\chi_A$为$A$的特征多项式。矩阵$\chi_A(A)$的元素是矩阵$A$的元素的多项式，我们断言它们都是$0$。

设$\lambda_1, \dots, \lambda_n$是$A$的特征值，带重数。乘积$\prod_{i < j}(\lambda_i - \lambda_j)^2$是$\lambda_i$的对称多项式。所以它是$\chi_A$的系数的多项式（A5，@thm:splf-symmetric-fundamental），因而是$A$的元素的多项式。使它不为$0$的集合$U$，也就是有$n$个不同特征值的矩阵的集合，是开集。它不是空的，因为它包含一个对角线元素$n$互不相同的对角矩阵。对$A \in U$，存在由特征向量$v_i$组成的基，对应的特征值为$\lambda_i$，并且$\chi_A(A)v_i = \chi_A(\lambda_i)v_i = 0$。所以$\chi_A(A) = 0$在$U$上成立，再由@prop:avar-dense的第 3 部分，它对每个矩阵$A$成立。这就是凯莱-哈密顿定理（A2，@thm:minp-cayley-hamilton）。
:::

在$\mathbb{A}^n$中，闭集的递减链会终止（A4，@prop:noeth-varieties-stop），因此每一个代数簇都是诺特拓扑空间（A7，@def:prsp-noetherian-space）。

::: check chk:avar-topology
1. 求$(0, 1/n)$（其中$n = 1, 2, 3, \dots$）的点在$\mathbb{C}$上的$\mathbb{A}^2$中的闭包。
2. 求抛物线 $X = V(y - x^2)$的所有闭集。
3. 点$(a, b) \in \mathbb{A}^2$（其中$ab \neq 0$）组成的集合是开集吗？它是稠密的吗？
:::
