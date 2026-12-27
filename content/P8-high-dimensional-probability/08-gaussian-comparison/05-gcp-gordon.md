---
title: 戈登不等式
---

矩阵的最小奇异值可以写成对$x$取最大、再对$y$取最小的形式（第8.6节）。所以我们也想比较这样的数。设$X = (X_{ij})$是一张由随机变量组成的表，有$m$行$n$列，这些随机变量合起来构成$\mathbb{R}^{mn}$中的一个均值为零的高斯向量。我们先在每一行中取最大值，再在行之间取最小值。当一行中的元素彼此分开时，数$\min_i \max_j X_{ij}$变大；当各行彼此分开时，它变小。**戈登不等式**精确地刻画了这一点。

::: theorem thm:gcp-gordon (戈登不等式) {lean="none: not in Mathlib"}
设$X$和$Y$为有$m$行$n$列的均值为零的高斯表，使得对所有$i, k \le m$和$j, l \le n$都有

1. $\mathbb{E} X_{ij}^2 = \mathbb{E} Y_{ij}^2$;
2. $\lVert X_{ij} - X_{il} \rVert_{L^2} \le \lVert Y_{ij} - Y_{il} \rVert_{L^2}$ 在一行内；
3. 两行的$\lVert X_{ij} - X_{kl} \rVert_{L^2} \ge \lVert Y_{ij} - Y_{kl} \rVert_{L^2}$$i \ne k$。

则在分布下$\min_i \max_j X_{ij}$不超过$\min_i \max_j Y_{ij}$，并且
$$ \mathbb{E} \min_i \max_j X_{ij} \le \mathbb{E} \min_i \max_j Y_{ij} . $$ {#eq:gcp-gordon}
:::

::: proof
我们可以取$X$和$Y$相互独立。固定$\tau \in \mathbb{R}$，令$\chi$为@thm:gcp-slepian证明中的函数，并对$r > 0$令$\chi_r(s) = \chi(r(s - \tau))$。对一张数表$x$，令
$$ q_i(x) = 1 - \prod_{j=1}^n \chi_r(x_{ij}) , \qquad f(x) = \prod_{i=1}^m q_i(x) . $$
则$0 \le q_i \le 1$，且$f$及其$1$阶和$2$阶导数都有界。由于$\chi_r \ge 0$和$\chi_r' \le 0$，每个$\partial_{ij} q_i$都至少为$0$，其中$\partial_{ij}$表示对$x_{ij}$求偏导。二阶导数的符号为：

- 在一行内，对$j \ne l$，导数$\partial_{ij} \partial_{il} q_i = - \chi_r'(x_{ij}) \, \chi_r'(x_{il}) \prod_{h \ne j, l} \chi_r(x_{ih})$不超过$0$。$f$的其余因子都不小于$0$，所以$\partial_{ij} \partial_{il} f \le 0$。
- 对不同的两行$i \ne k$，导数$\partial_{ij} \partial_{kl} f$是$\partial_{ij} q_i \ge 0$、$\partial_{kl} q_k \ge 0$和其余$q_h \ge 0$的乘积。因此它至少为$0$。

由于方差相同，假设2和假设3给出$\mathbb{E} X_{ij} X_{il} \ge \mathbb{E} Y_{ij} Y_{il}$，以及当$i \ne k$时的$\mathbb{E} X_{ij} X_{kl} \le \mathbb{E} Y_{ij} Y_{kl}$。因此@eq:gcp-interpolation中求和式的每一项都不超过$0$，且同一个元素配对两次的项都是$0$。故$\mathbb{E} f(X) \le \mathbb{E} f(Y)$。

当$r \to \infty$时，若$\max_j x_{ij} \le \tau$，乘积$\prod_j \chi_r(x_{ij})$趋于$1$，否则趋于$0$。因此$f$趋于$\{ \min_i \max_j x_{ij} > \tau \}$的指示函数，由控制收敛定理得
$$ \mathbb{P}\big( \min_i \max_j X_{ij} > \tau \big) \le \mathbb{P}\big( \min_i \max_j Y_{ij} > \tau \big) . $$ {#eq:gcp-gordon-law}
这些均值存在，因为@eq:gcp-gordon两边的绝对值都不超过所有$\mathbb{E} \lvert X_{ij} \rvert$或$\mathbb{E} \lvert Y_{ij} \rvert$之和。
:::

只有一行的表没有假设3，此时定理就是@thm:gcp-slepian中关于最大值的分布的结论。只有一列的表没有实质的假设2。此时变量相距越远，最小值越小，这正是$-X$和$-Y$的Slepian不等式。

::: example ex:gcp-table (三张两行两列的表格)
设$g_1, \ldots, g_4$为相互独立的标准高斯变量。取表格
$$ X = \begin{pmatrix} g_1 & g_1 \\ g_2 & g_2 \end{pmatrix} , \qquad Y = \begin{pmatrix} g_1 & g_2 \\ g_3 & g_4 \end{pmatrix} , \qquad W = \begin{pmatrix} g_1 & g_2 \\ g_1 & g_2 \end{pmatrix} . $$
从$X$到$Y$，一行中的元素彼此分开，行与行之间没有变化。因此$X$和$Y$满足这些假设。从$Y$到$W$，一列中的元素彼此靠近，因此$Y$和$W$也满足假设。$\min_i \max_j$的均值分别是：$X$时为$\mathbb{E} \min(g_1, g_2) = -0.564$，$Y$时为$0.099$（由数值积分得到），$W$时为$\mathbb{E} \max(g_1, g_2) = 0.564$。
:::

::: pitfall pit:gcp-rows (假设的方向)
假设3的方向与假设2相反。如果$X$的所有距离都不超过$Y$的所有距离，那么关于最大值的最小值无法得出结论。在@ex:gcp-table中，$X$和$W$的所有距离都不超过$Y$的所有距离。但$X$的数值小于$Y$的数值，而$W$的数值更大。
:::

::: check chk:gcp-gordon
1. 我们如何利用表格$-X$和$-Y$，由@thm:gcp-gordon求出$\mathbb{E} \max_i \min_j X_{ij}$？
2. 具有单一项的表格满足假设2和假设3。若方差不同，则@eq:gcp-gordon-law对它们不成立。
:::
