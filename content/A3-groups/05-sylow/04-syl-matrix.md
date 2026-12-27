---
title: 矩阵群的 Sylow 子群
---

有限域上的广义线性群给出了可以明确写出的 Sylow 子群。对于素数$p$，令$\mathbb{F}_p$为$\mathbb{Z}/p$（按类的加法和乘法）。“类”即同余类。这是一个域：类的算术运算与整数相同，所以这些规则对类也成立；又因为每个非零类都属于$U(p)$（@def:grp-units-mod-n），所以每个非零类都有逆元。域$\mathbb{F}_2$就是 A1 中$p = 2$的情形。在$\mathbb{F}_p$上的线性代数与在$\mathbb{R}$上的相同：一个矩阵可逆，当且仅当它的各列线性无关（@thm:invertible-matrix，证明相同），而$\mathbb{F}_p^n$有$p^n$个向量。

## GL_n(F_p) 的阶数

::: proposition prop:syl-gl-order (一般线性群的阶数)
对于素数 $p$ 和 $n \geq 1$，
$$ |\mathrm{GL}_n(\mathbb{F}_p)| = (p^n - 1)(p^n - p)(p^n - p^2) \cdots (p^n - p^{n-1}) . $$ {#eq:syl-gl-order}
:::

::: proof
一个矩阵可逆当且仅当它的$n$列向量线性无关。我们逐个选择这些列向量的方法数来计算。假设前$i$列$\mathbf{v}_1, \dots, \mathbf{v}_i$线性无关。那么不同的权重对应不同的组合$c_1 \mathbf{v}_1 + \dots + c_i \mathbf{v}_i$，因此它们的张成空间恰好包含$p^i$个向量。列$\mathbf{v}_1, \dots, \mathbf{v}_{i+1}$线性无关当且仅当$\mathbf{v}_{i+1}$不在该张成空间内。因此，对于每个从0到$n - 1$的$i$，有$p^n - p^i$种选择用于第$i + 1$列。
:::

例如，$|\mathrm{GL}_2(\mathbb{F}_2)| = 3 \cdot 2 = 6$，如第一章所述，和
$$ |\mathrm{GL}_2(\mathbb{F}_3)| = 8 \cdot 6 = 48, \qquad |\mathrm{GL}_3(\mathbb{F}_2)| = 7 \cdot 6 \cdot 4 = 168, \qquad |\mathrm{GL}_2(\mathbb{F}_5)| = 24 \cdot 20 = 480 . $$

提出每个项中的因子 $p^i$：$p^n - p^i = p^i (p^{n-i} - 1)$。第二个因子不是 $p$ 的倍数，因此能整除 $|\mathrm{GL}_n(\mathbb{F}_p)|$ 的 $p$ 的最高次幂是
$$ p^{0 + 1 + \dots + (n - 1)} = p^{n(n-1)/2} . $$
这是一个 Sylow $p$-子群的阶。寻找一个包含如此多元素的子群：一个 $n \times n$ 矩阵上三角部分有 $n(n-1)/2$ 个条目。

## 上三角群

::: definition def:syl-unitriangular (上三角矩阵)
一个$n \times n$矩阵称为上单位三角矩阵，如果它对角线以下的元素都是 0，对角线上的元素都是 1。**单位三角群**$U_n(\mathbb{F})$是域$\mathbb{F}$上所有$n \times n$的上单位三角矩阵所成的集合，运算为矩阵乘法。
:::

::: proposition prop:syl-unitriangular ($\mathrm{GL}_n$的Sylow子群)
$U_n(\mathbb{F})$是$\mathrm{GL}_n(\mathbb{F})$的子群。在$\mathbb{F}_p$上它有$p^{n(n-1)/2}$个元素，因此它是$\mathrm{GL}_n(\mathbb{F}_p)$的一个 Sylow$p$–子群。
:::

::: proof
设$A$和$B$是上单位三角矩阵。元素$(AB)_{ij} = \sum_l a_{il} b_{lj}$只有在$i \leq l \leq j$时才有非零项。因此当$i > j$时它为 0，当$i = j$时它为$a_{ii} b_{ii} = 1$。所以$AB$是上单位三角矩阵。写$A = I + N$，其中$N$在对角线上及对角线以下都是 0。用同样的项数计数，元素$(N^j)_{il}$除非$l \geq i + j$，否则为 0，所以$N^n = 0$。因此
$$ (I + N)(I - N + N^2 - \dots + (-1)^{n-1} N^{n-1}) = I + (-1)^{n-1} N^n = I , $$
所以$A$可逆，且它的逆$I - N + N^2 - \dots + (-1)^{n-1} N^{n-1}$是上单位三角矩阵。因此$U_n(\mathbb{F})$是子群。在$\mathbb{F}_p$上，对角线以上的$n(n-1)/2$个元素各有$p$种取值。
:::

由@thm:syl-second，$\mathrm{GL}_n(\mathbb{F}_p)$的每个 Sylow$p$-子群都是某个共轭$g U_n(\mathbb{F}_p) g^{-1}$。用 A1 中的语言来说，它就是使得矩阵在$g$的各列所构成的基下是上单位三角矩阵的矩阵集合。

对于$n = 3$和$p = 3$，群$U_3(\mathbb{F}_3)$有 27 个元素，
$$ M(a, b, c) = \begin{bmatrix} 1 & a & c \\ 0 & 1 & b \\ 0 & 0 & 1 \end{bmatrix} , \qquad a, b, c \in \mathbb{F}_3 , $$
你可以把它画成 3×3×3 方盒中的点（@fig:syl-heisenberg）。这是@exr:act-heisenberg的群。它的中心由三个矩阵$M(0, 0, c)$组成。

::: figure fig:syl-heisenberg {fig=a3-syl-heisenberg width=0.55}
$M(a, b, c)$的 27 个矩阵$U_3(\mathbb{F}_3)$可以看成方盒中的点。竖直线$a = b = 0$上的三个大点是中心。这三个大点对应中心里的三个元素。$U_3(\mathbb{F}_3)$是$\mathrm{GL}_3(\mathbb{F}_3)$的一个 Sylow 3-子群，其阶为$26 \cdot 24 \cdot 18 = 11232 = 27 \cdot 416$。
:::

::: example ex:syl-gl-counts (计数矩阵群的Sylow子群)
1. $\mathrm{GL}_2(\mathbb{F}_3)$的阶为$48 = 16 \cdot 3$，$U_2(\mathbb{F}_3)$是矩阵$\begin{bmatrix} 1 & b \\ 0 & 1 \end{bmatrix}$构成的 3 阶子群。这些矩阵固定直线（过$(1, 0)$）上的每个向量。一个 Sylow 3-子群$gU_2g^{-1}$固定直线（过$g$第一列）上的向量，直线不同，子群也不同。$\mathbb{F}_3^2$有$8/2 = 4$条过原点的直线，所以$n_3 = 4$。确实，$4$整除 16，且$4 \equiv 1 \pmod 3$。
2. $\mathrm{GL}_3(\mathbb{F}_2)$的阶是$168 = 8 \cdot 3 \cdot 7$。@sec:syl-conjugacy中的程序作用在$\mathbb{F}_2^3$的 7 个非零向量上，算出$n_2 = 21$、$n_3 = 28$和$n_7 = 8$。与@thm:syl-third核对：$21$整除 21 且为奇数，$28$整除 56 且$28 \equiv 1 \pmod 3$，$8$整除 24 且$8 \equiv 1 \pmod 7$。
:::

第二个例子中$n_7$的个数给出$8 \cdot 6 = 48$个阶为 7 的元素，因为两个 7 阶子群只在$e$处相交。@sec:syl-not-simple中用到这类计数方法。

::: check chk:syl-matrix
1. 求 $|\mathrm{GL}_2(\mathbb{F}_7)|$ 及其 Sylow 7-子群的阶。
2. 证明$U_2(\mathbb{F}_p)$与$\mathbb{Z}/p$是同构的。
3. $\mathrm{GL}_4(\mathbb{F}_2)$的Sylow 2-子群的阶是多少？
:::
