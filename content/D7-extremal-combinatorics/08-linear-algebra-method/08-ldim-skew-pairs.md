---
title: 集合的斜配对
---

## 一个较弱的条件

设 $A_1, \dots, A_m$ 是大小为 $a$ 的集合，$B_1, \dots, B_m$ 是大小为 $b$ 的集合。D4 用随机顺序（@thm:fmm-set-pairs）证明了：如果 $A_i \cap B_j = \emptyset$ 恰好在 $i = j$ 时成立，则 $m \le \binom{a+b}{a}$。该证明要求对一切 $i \ne j$ 都有 $A_i \cap B_j \ne \emptyset$。在很多应用中，这些配对是有顺序的，而我们只知道 $i < j$ 时的情形。这个界还成立吗？

随机顺序在这里不起作用，线性代数却管用。下一个定理是**斜集对定理**。它源自洛瓦兹的工作[@lovasz1977]，弗兰克尔给出了这种形式的证明[@frankl1982]。

::: theorem thm:ldim-skew-bollobas (集合的斜配对)
设 $a, b \ge 0$，并设 $A_1, \dots, A_m$ 和 $B_1, \dots, B_m$ 是有限集，对一切 $i$ 都有 $\lvert A_i \rvert = a$ 和 $\lvert B_i \rvert = b$。假设对一切 $i$ 都有 $A_i \cap B_i = \emptyset$，且对一切 $i < j$ 都有 $A_i \cap B_j \ne \emptyset$。那么 $m \le \binom{a+b}{a}$。
:::

对 $i > j$ 时的 $A_i \cap B_j$ 不做任何假设。这个界可以达到：取 $[a + b]$ 的全部 $a$ 元子集 $A_i$ 及其补集 $B_i$。

证明给每个元素 $x$ 指定一个向量 $w_x \in \mathbb{R}^{a+b}$，并把 $A_i$ 和 $B_j$ 的向量合起来排成一个方阵。如果 $A_i$ 和 $B_j$ 有公共元素，那么两行相同，行列式为 0。如果它们不相交，我们希望行列式非零。所以需要这样的向量：其中任意 $a + b$ 个都线性无关。

::: lemma lem:ldim-general-position (处于一般位置的向量)
设 $r \ge 1$，并设 $t_1, \dots, t_N$ 是互不相同的实数。向量 $w_i = (1, t_i, t_i^2, \dots, t_i^{r-1}) \in \mathbb{R}^r$ 具有如下性质：其中任意 $r$ 个下标不同的向量都线性无关。
:::

::: proof
把这 $r$ 个向量作为方阵的各行。如果它的各列线性相关，就存在不全为 0 的数 $c_0, \dots, c_{r-1}$，使 $c_0 + c_1 t + \dots + c_{r-1} t^{r-1} = 0$ 对 $r$ 个不同的 $t$ 值成立。但次数不超过 $r - 1$ 的非零多项式至多有 $r - 1$ 个根。所以各列线性无关，矩阵的秩为 $r$，再由 @thm:row-rank-column-rank 可知各行也线性无关。
:::

::: proof {of=thm:ldim-skew-bollobas}
如果 $a = 0$，那么所有 $A_i$ 都是空集，$A_i \cap B_j \ne \emptyset$ 永不成立。所以 $m \le 1 = \binom{b}{0}$。$b = 0$ 的情形相同。设 $a, b \ge 1$ 和 $r = a + b$。

*矩阵。* 给所有集合的并集中每个元素指定一个互不相同的实数。由 @lem:ldim-general-position，这给每个元素 $x$ 一个向量 $w_x \in \mathbb{R}^r$，使得任意 $r$ 个不同元素的向量都线性无关。固定各元素的一个排列顺序。设 $P_i$ 是以 $w_x$（$x \in A_i$）为行的 $a \times r$ 矩阵，$Q_j$ 是以 $w_x$（$x \in B_j$）为行的 $b \times r$ 矩阵。设 $D_{ij}$ 是把 $P_i$ 放在 $Q_j$ 上方得到的 $r \times r$ 矩阵的行列式。

如果 $A_i \cap B_j \ne \emptyset$，那么两行相同，$D_{ij} = 0$。如果 $A_i \cap B_j = \emptyset$，那么各行属于 $r$ 个不同的元素，所以它们线性无关，$D_{ij} \ne 0$。因此对一切 $i$ 都有 $D_{ii} \ne 0$，且对 $i < j$ 有 $D_{ij} = 0$。这个 $m \times m$ 矩阵 $D = (D_{ij})$ 是上三角矩阵，对角线上没有零。由 @prop:triangular-det，它的行列式不为 0，秩为 $m$。

*秩很小。* 由 @thm:det-formula，$D_{ij}$ 是对 $[r]$ 的全部排列 $\sigma$ 求和。按前 $a$ 行所用到的列集 $I = \{ \sigma(1), \dots, \sigma(a) \}$ 把各项分组。固定 $I$ 后，一个排列 $\sigma$ 由一个从前 $a$ 行到 $I$ 的双射和一个从后 $b$ 行到 $[r] \setminus I$ 的双射组成。它的符号等于只依赖于 $I$ 的符号 $\varepsilon_I$，乘以两个双射的符号，其中列按递增顺序排列。所以列集为 $I$ 的那些项加起来，等于 $\varepsilon_I$ 乘以两个较小的行列式之积：

$$ D_{ij} = \sum_{I} \varepsilon_I \, \det P_i[I] \, \det Q_j\bigl[ [r] \setminus I \bigr] . $$ {#eq:ldim-laplace}

这里 $I$ 取遍 $[r]$ 的所有 $a$ 元子集，$P_i[I]$ 是由 $P_i$ 中下标属于 $I$ 的各列组成的方阵。现在对 $[r]$ 的每个 $a$ 元子集 $I$ 定义一个坐标，构造两个向量：$u_i$ 的分量是 $\varepsilon_I \det P_i[I]$，$z_j$ 的分量是 $\det Q_j[[r] \setminus I]$。于是 $D_{ij} = u_i \cdot z_j$。所以 $D$ 是一个 $m \times \binom{r}{a}$ 矩阵与一个 $\binom{r}{a} \times m$ 矩阵的乘积，秩至多为 $\binom{r}{a}$。由此得到 $m \le \binom{a+b}{a}$。
:::

公式 @eq:ldim-laplace 是行列式沿前 $a$ 行的拉普拉斯展开。当 $a = 1$ 时，它就是通常的按第一行展开。其符号为 $\varepsilon_I = (-1)^{\sum_{i \in I} i - a(a+1)/2}$，但证明中不需要这一点。

::: example ex:ldim-skew-small (情形 $a = b = 1$)
设 $A_i = \{x_i\}$，$B_i = \{y_i\}$。规则说 $x_i \ne y_i$，并且对 $i < j$ 有 $x_i = y_j$。界为 2，而 $A_1 = \{1\}, B_1 = \{2\}, A_2 = \{2\}, B_2 = \{1\}$ 达到了它。若有三对，就需要 $x_1 = y_2 = y_3$ 和 $x_2 = y_3$，于是 $x_2 = y_2$，矛盾。在证明中，$w_x = (1, t_x)$，$D_{ij} = t_{y_j} - t_{x_i}$。这是平面中向量 $u_i = (1, -t_{x_i})$ 与 $z_j = (t_{y_j}, 1)$ 的乘积。
:::

::: pitfall pit:ldim-skew-sizes (大小固定)
D4 中的定理对任意大小的集合（@eq:fmm-lym）有一个更强的形式，其中是 $1 / \binom{\lvert A_i \rvert + \lvert B_i \rvert}{\lvert A_i \rvert}$ 之和。对斜配对，这个和可以大于 1。取 $A_1 = \{1\}$，$B_1 = \emptyset$，$A_2 = \emptyset$，$B_2 = \{1\}$。这两对不相交，没有问题，而且 $A_1 \cap B_2 \ne \emptyset$，但和等于 $1 + 1 = 2$。所以这里各集合的大小必须固定。
:::

## 弱饱和图

设 $r \ge 3$，从有 $n$ 个顶点的图 $G$ 出发。一步允许操作是添加一条缺失的边，如果这条边能补成一个 $K_r$，使新图中出现一个包含这条边、而此前不存在的 $K_r$。如果按某种顺序进行这些允许操作能得到 $K_n$，就称 $G$ 是 *弱 $K_r$-饱和的*。具有这一性质的图叫做**弱饱和图**。它最少能有多少条边？这个名称和问题都来自 Bollobás [@bollobas1968]。

对于 $r = 3$，一步就是连接两个有公共邻点的顶点。这时 $G$ 必须连通，而且每个连通图都可以（@exr:ldim-weak-triangles）。所以最少的边数是 $n - 1$，由树达到。

::: corollary cor:ldim-weak-saturation (弱饱和)
设 $n \ge r \ge 3$。有 $n$ 个顶点的弱 $K_r$-饱和图，其边数最少是 $\binom{n}{2} - \binom{n-r+2}{2}$。
:::

::: proof
*下界。* 设$G$关于顶点集$V$是弱$K_r$-饱和的。设$e_1, \dots, e_m$为按添加顺序缺失的边。当加入$e_i$时，它构成一个$K_r$的副本。设$K^i \subseteq V$为该副本的顶点集，因此$\lvert K^i \rvert = r$且$e_i \subseteq K^i$。定义

$$ A_i = e_i, \qquad B_i = V \setminus K^i . $$

于是 $\lvert A_i \rvert = 2$，$\lvert B_i \rvert = n - r$，$A_i \cap B_i = \emptyset$。对于 $j > i$，当添加 $e_i$ 时，边 $e_j$ 还不存在。所以 $e_j$ 不是 $K^i$ 上那个副本的边，从而 $e_j \not\subseteq K^i$。因此对一切 $j > i$ 都有 $A_j \cap B_i \ne \emptyset$。

这就是把 @thm:ldim-skew-bollobas 用于按倒序 $m, m - 1, \dots, 1$ 排列的配对时所满足的条件。所以 $m \le \binom{2 + n - r}{2}$，从而 $G$ 至少有 $\binom n2 - \binom{n-r+2}{2}$ 条边。

*达到这个数目的图。* 选取由 $r - 2$ 个顶点组成的集合 $C$，令 $G$ 包含至少有一个端点在 $C$ 中的所有边。缺失的边是 $V \setminus C$ 中的那些对，共有 $\binom{n-r+2}{2}$ 条。每条缺失的边 $xy$ 都能立即补成一个顶点集为 $C \cup \{x, y\}$ 的 $K_r$。所以 $G$ 是弱 $K_r$-饱和的。
:::

这个证明所构造的图，并不是边数最少的唯一图。@fig:ldim-weak-saturation 给出了 $r = 4$、 $n = 6$ 时的另一个例子。

::: figure fig:ldim-weak-saturation {fig=d7-ldim-weak-saturation width=1}
一个与证明中不同的、6个顶点的最小弱$K_4$-饱和图。左图：当$\lvert i - j \rvert \le 2$时，连接顶点$i$和$j$。左图共有9条边，6对缺失边。右图：缺失边按允许步骤的顺序排列，每步标有编号。例如，第1步添加了$14$，补出了$1, 2, 3, 4$上的$K_4$。
:::

::: example ex:ldim-weak-k4 ($K_4$的副本)
对于$r = 4$，最少的边数是$\binom n2 - \binom{n-2}{2} = 2n - 3$。对于$n = 4, 5, 6, 7$，这是$5, 7, 9, 11$。对于$n = 4$，它是$K_4$去掉一条边。在@fig:ldim-weak-saturation中，顺序是$14, 25, 36$，然后是$15, 26$，然后是$16$。步骤$15$使用了$1, 3, 4, 5$上的复制，新增了一条边$14$。数字$2n - 3$也是由$n$个节点在平面内构成刚性框架所需的杆件数量。这并非偶然：Kalai 用刚性框架证明了这一推论[@kalai1984]。
:::

如何不借助定理证明下界？对于$r = 3$，存在一个有效的不变量：连通分支数在每一步都不变。对于更大的$r$，我们尚未找到同样简短的不变量。行列式能同时追踪所有步骤。

::: check chk:ldim-skew-pairs
1. $a$和$b$取哪些值，以及在@cor:ldim-weak-saturation中得到$r = 5$和$n = 8$的什么界限？
2. 在@thm:ldim-skew-bollobas的证明中，我们在哪里用到$A_i \cap B_i = \emptyset$？
3. 这个有5个顶点的环是弱$K_3$-饱和的吗？它是最小的吗？
:::
