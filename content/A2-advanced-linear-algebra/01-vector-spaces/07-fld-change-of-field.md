---
title: 域的变换
---

一个$\mathbb{C}$上的空间也是$\mathbb{R}$上的空间：我们不再使用那些不是实数的复数标量。本节探讨当数域缩小时，基和维数会发生什么变化。结论是一个乘积公式，即塔律，它对有限域有一个直接的推论。

## 标量限制

::: definition def:fld-restriction-of-scalars (标量限制)
设$F$是$K$的子域，$V$是$K$上的空间。同一个集合$V$，加法不变，但只对$F$中的$c$取数乘$cv$，就构成$F$上的空间。从$K$上的空间变到这个$F$上的空间，叫做**标量限制**。
:::

::: lean def:fld-restriction-of-scalars
:::

$F$中标量的空间规则包含在$K$中标量的规则里，因此无需证明。关于$K$的子空间也是关于$F$的子空间，关于$K$的线性映射也是关于$F$的线性映射。反过来不成立：关于$F$的子空间和关于$F$的线性映射更多。

::: example ex:fld-c-over-r (复数作为实数平面)
把$\mathbb{C}$的标量从$\mathbb{C}$限制到$\mathbb{R}$。数$1$和$i$构成$\mathbb{R}$上的一组基：每个$z$都恰好以一种方式写成$a \cdot 1 + b \cdot i$，其中$a$是实数，$b$属于ℝ。所以$\mathbb{C}$作为$\mathbb{R}$上的空间就是平面$\mathbb{R}^2$，而$z = 3 + 2i$的坐标是$(3, 2)$，如@fig:fld-c-over-r(a) 所示。

乘以$w = 1 + i$是$\mathbb{C}$-线性的，因此也是$\mathbb{R}$-线性的。它把$1$映到$1 + i$，把$i$映到$i - 1$，所以在基$1$、$i$下，它的矩阵是
$$ M = \begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix} = \sqrt{2} \begin{bmatrix} \cos 45^\circ & -\sin 45^\circ \\ \sin 45^\circ & \cos 45^\circ \end{bmatrix} , $$
$45^\circ$乘以$\sqrt{2}$的旋转。一般地，乘以$a + bi$的矩阵是$\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$。复共轭$z \mapsto \bar z$是$\mathbb{R}$-线性的，矩阵为$\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$，但它不是$\mathbb{C}$-线性的，因为$\overline{iz} = -i\bar z$。平面上既是$\mathbb{R}$-线性又是$\mathbb{C}$-线性的映射，恰好就是这些乘法映射，其矩阵具有上面的形式。
:::

::: figure fig:fld-c-over-r {fig=a2-fld-c-over-r width=0.95}
作为$\mathbb{R}$上空间的复数。(a) 基$1$、$i$和$z = 3 \cdot 1 + 2 \cdot i$，其坐标为$(3, 2)$。(b) 乘以$1 + i$是$\mathbb{R}$-线性的。它把虚线单位正方形（顶点为$0$、$1$、$1 + i$、$i$）映为顶点为$0$、$1 + i$、$2i$、$-1 + i$的正方形：旋转$45^\circ$，再拉伸$\sqrt{2}$。
:::

同样的结论适用于$\mathbb{C}^n$。如果$e_1, \dots, e_n$是$\mathbb{C}$上的基，那么$e_1, ie_1, \dots, e_n, ie_n$是$\mathbb{R}$上的基，而$\mathbb{C}^n$作为$\mathbb{R}$上的空间是$\mathbb{R}^{2n}$的一个副本。一个复$n \times n$矩阵变成一个实$2n \times 2n$矩阵，由上述形式的$2 \times 2$块组成。第8章在比较实内积和复内积时会用到这一点。

## 塔律

::: definition def:fld-extension-degree (域扩张的度数)
设$F$是$K$的一个子域。扩张的**次数**是$[K : F] = \dim_F K$，即$K$作为$F$上的向量空间的维数。当次数为有限时，称为有限扩张。
:::

::: lean def:fld-extension-degree
:::

所以$[\mathbb{C} : \mathbb{R}] = 2$，$[\mathbb{Q}(\sqrt{2}) : \mathbb{Q}] = 2$，由@prop:fld-r-over-q可知$[\mathbb{R} : \mathbb{Q}]$是无限的。下一个定理解释了为什么叫“塔”。

::: theorem thm:fld-tower (塔律)
设$F$是$K$的一个子域，设$V$是$K$上的一个空间。若$(a_i)_{i \in I}$是$K$关于$F$的一组基，且$(v_j)_{j \in J}$是$V$关于$K$的一组基，则乘积$(a_iv_j)_{(i, j) \in I \times J}$构成$V$关于$F$的一组基。在有限维情况下，
$$ \dim_F V = [K : F] \cdot \dim_K V . $$ {#eq:fld-tower}
:::

::: proof
这些乘积张成整个空间。每个$v$都可写成$\sum_j c_jv_j$，其中$c_j$在$K$中；而每个$c_j$都可写成$\sum_i d_{ij}a_i$，其中$d_{ij}$在$F$中。因此$v = \sum_{i, j} d_{ij}(a_iv_j)$是一个线性组合，其系数在$F$中，且只有有限多项非零。

乘积是独立的。将$\sum_{i, j} d_{ij}a_iv_j = 0$代入$d_{ij}$到$F$中，具有有限支撑。按$j$分组项：$\sum_j \left(\sum_i d_{ij}a_i\right) v_j = 0$。内层求和是$K$中的元素，而$v_j$在$K$上是独立的，因此对每个$j$都有$\sum_i d_{ij}a_i = 0$。$a_i$在$F$上是独立的，因此每个$d_{ij} = 0$。计数$|I \times J| = |I| \cdot |J|$得到@eq:fld-tower。
:::

::: lean thm:fld-tower
:::

设$V$为包含$K$的域$L$。则塔律表示为$[L : F] = [L : K] \cdot [K : F]$。

::: example ex:fld-tower-sqrt2-sqrt3 (四次方塔)
设$K = \mathbb{Q}(\sqrt{2})$，设$L$是所有形如$u + v\sqrt{3}$的数组成的集合，其中$u$、$v$在$K$中。如同@ex:fld-q-sqrt2，$L$是一个域，只要$\sqrt{3}$不在$K$中。事实上，对有理数$a$、$b$，由$(a + b\sqrt{2})^2 = 3$可得$a^2 + 2b^2 = 3$和$2ab = 0$。如果$b = 0$，则$a^2 = 3$。如果$a = 0$，则$2b^2 = 3$，且$(2b)^2 = 6$。这两种情况都不可能，因为$\sqrt{3}$和$\sqrt{6}$都是无理数。所以$[L : K] = 2$，基为$1$、$\sqrt{3}$；由塔律得$[L : \mathbb{Q}] = 2 \cdot 2 = 4$，其基为乘积$1$、$\sqrt{2}$、$\sqrt{3}$、$\sqrt{6}$，如@fig:fld-tower所示。
:::

::: figure fig:fld-tower {fig=a2-fld-tower width=0.95}
域的塔。(a)$\mathbb{Q} \subset \mathbb{Q}(\sqrt{2}) \subset \mathbb{Q}(\sqrt{2}, \sqrt{3})$，每一层的次数都是2，整个塔的次数是$2 \cdot 2 = 4$。(b)$\mathbb{Q}(\sqrt{2}, \sqrt{3})$在$\mathbb{Q}$上的基：每个基向量都是下一层的基向量$1$或$\sqrt{2}$与上一层的基向量$1$或$\sqrt{3}$的乘积。
:::

塔律也说明了某些事情是不可能的。尺规作图通过开平方逐个构造数，所以它构造出的每个数都位于一个每层次数均为2的塔中，也就是一个在$\mathbb{Q}$上次数为2的幂的域。$\sqrt[3]{2}$位于一个在$\mathbb{Q}$上次数为3的域中，而3不能整除2的幂。这就是经典证明：尺规作图不能把立方体体积加倍。细节属于域论，见A5 伽罗瓦理论。

## 有限域的大小

::: proposition prop:fld-finite-field-size (有限域的大小)
有限域$F$有$p^n$个元素，其中$p = \operatorname{char} F$是素数，$n = [F : \mathbb{F}_p]$。
:::

::: proof
若特征为 0，则对每个$m = 1, 2, 3, \dots$，$m \cdot 1$都互不相同，于是$F$将是无限的。因此由@prop:fld-char-prime，特征是一个素数$p$，而$F$的素域同构于$\mathbb{F}_p$（@def:fld-prime-field）。把$F$的标量限制到$\mathbb{F}_p$的这个副本上。于是$F$是$\mathbb{F}_p$上的空间。它是有限的，因此有有限基$a_1, \dots, a_n$，它的元素都是形如$c_1a_1 + \dots + c_na_n$的组合，其中$c_i$在$\mathbb{F}_p$中，且每个元素只出现一次。这样的组合共有$p^n$个。
:::

::: lean prop:fld-finite-field-size
:::

所以没有6个或10个元素的域。存在有4个元素的域，但它不是$\mathbb{Z}/4\mathbb{Z}$。@exr:fld-four-elements把它构造为集合$\{0, 1, a, a + 1\}$，满足$a^2 = a + 1$。事实上，对每个素数$p$和每个$n \ge 1$，都存在有$p^n$个元素的域，且在同构意义下唯一。证明需要用到多项式；A4 环给出了证明，[@lidl1997, 第2章]也给出了证明。在这样的域$\mathbb{F}_q$上，@prop:fld-count-subspaces仍然成立，因为证明只用到了元素个数$q$。

::: check chk:fld-change-of-field
1. 求$\mathbb{C}^2$关于$\mathbb{R}$的基，以及$(1 + i, 2)$在此基下的坐标。
2. $z \mapsto (2 - 3i)z$作为$\mathbb{R}^2$上的空间的矩阵是什么？
3. 一个有8个元素的域能否包含一个有4个元素的子域？使用塔律。
:::
