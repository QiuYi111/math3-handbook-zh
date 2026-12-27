---
title: 不变因子与相似性
---

将Smith型应用于方阵$A$的特征矩阵$xI - A$。其行列式为$\chi_A$，并非$0$，因此Smith型的对角线上没有零元素。

::: definition def:rcf-invariant-factors (不变因子)
设$A$是$F$上的$n \times n$矩阵，令$\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$为$xI - A$的 Smith 标准形，其中$\deg d_i \geq 1$。多项式$d_1 \mid d_2 \mid \dots \mid d_s$是$A$的**不变因子**。算子$T$的不变因子，就是它在任意基下的矩阵的不变因子。
:::

::: lean def:rcf-invariant-factors
:::

最后一句要用到下一个命题：换基不改变它们。因为$\det P$和$\det Q$在$P(xI - A)Q$中是非零常数，而$d_i$是首一的，
$$ d_1 d_2 \cdots d_s = \det(xI - A) = \chi_A, \qquad \deg d_1 + \dots + \deg d_s = n . $$ {#eq:rcf-product}

::: proposition prop:rcf-similar-same (相似矩阵具有相同的不变因子。)
若$B = SAS^{-1}$，其中$S$在$F$上可逆，则$xI - B \approx xI - A$。所以$A$与$B$有相同的不变因子。
:::

::: proof
$xI - B = S(xI - A)S^{-1}$. 由 A1，@thm:invertible-elementary，域$F$上的可逆矩阵$S$是域$F$上初等矩阵的乘积，$S^{-1}$也是。它们也是$F[x]$上的初等矩阵。因此$xI - B$可由$xI - A$经初等变换得到，@thm:rcf-smith-form中的唯一性给出相同的 Smith 标准形。
:::

::: lean prop:rcf-similar-same
:::

逆命题是下一节的主要定理。在它之前，我们先求出该定理所使用的块的不变因子。

::: lemma lem:rcf-companion-smith (伴矩阵的史密斯形式) {lean="none: Mathlib has no companion matrix of a polynomial"}
设首一多项式$p$的次数为$d$，且$xI - C(p) \approx \operatorname{diag}(1, \dots, 1, p)$。那么$C(p)$只有一个不变因子，即$p$。
:::

::: proof
删去$xI - C(p)$的第$1$行和第$d$列。剩下的矩阵对角线上是$-1$，对角线下方全为零，所以这个$(d - 1) \times (d - 1)$子式是$(-1)^{d-1}$。因此$D_{d-1} = 1$，进而对每个$j < d$都有$D_j = 1$。事实上，$D_j$整除$D_{j+1}$，因为$j + 1$阶子式按一行展开后，是$j$阶子式的线性组合。由@thm:rcf-cyclic-companion得$D_d = \det(xI - C(p)) = p$。由@thm:rcf-smith-form可得$d_1 = \dots = d_{d-1} = 1$和$d_d = p$。
:::

对于块对角矩阵，其特征矩阵也是块对角的，对一个块的操作不会影响其他块。下一个命题利用了这一点。

::: proposition prop:rcf-block-companion (块伴随矩阵的不变因子) {lean="none: Mathlib has no companion matrix of a polynomial"}
设$d_1 \mid d_2 \mid \dots \mid d_s$为首一多项式，次数至少为$1$。则$C(d_1) \oplus \dots \oplus C(d_s)$的不变因子为$d_1, \dots, d_s$。
:::

::: proof
将每个块$xI - (C(d_1) \oplus \dots \oplus C(d_s))$减去@lem:rcf-companion-smith。结果是一个对角矩阵，其元素为$d_1, \dots, d_s$和1。交换行与相应的列，将1移到前面。矩阵$\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$处于Smith标准形，因为$d_1 \mid \dots \mid d_s$。
:::

整除性很重要。对于$p = x$和$q = x + 1$，矩阵$C(x) \oplus C(x + 1) = \operatorname{diag}(0, -1)$的特征矩阵是$\operatorname{diag}(x, x + 1)$。其史密斯标准形为$\operatorname{diag}(1, x(x + 1))$，依据@chk:rcf-smith，而非$\operatorname{diag}(x, x + 1)$。因此它的一个不变因子是$x^2 + x$，且与$C(x^2 + x)$相似。

::: example ex:rcf-invariant-jordan (由Smith标准形得出不变因子)
由@ex:rcf-smith-jordan可知，$J = J_2(2) \oplus J_1(2)$的不变因子为$x - 2$和$(x - 2)^2$。它们的乘积是$(x - 2)^3 = \chi_J$，正如@eq:rcf-product所述。最后一个因子是$m_J = (x - 2)^2$。@fig:rcf-divisibility-ladder画出了较大矩阵的不变因子。
:::

::: figure fig:rcf-divisibility-ladder {fig=a2-rcf-divisibility-ladder width=0.85}
这是一个定义在$\mathbb{Q}$上的$8 \times 8$矩阵，它的不变因子为$d_1 = x - 1$、$d_2 = (x - 1)(x^2 + 1)$和$d_3 = (x - 1)^2 (x^2 + 1)$。每向上一步，都乘以一个多项式，因此每个$d_i$整除下一个。最上面的是$m_A$，三个不变因子的乘积是$\chi_A$。
:::

不变因子直接给出$m_A$和$\chi_A$。最后一个为$m_A$：这可由下一节中的有理标准型得出（@thm:rcf-rational-form）。乘积为$\chi_A$，依据@eq:rcf-product。它们提供了比这两个多项式更多的信息：本章开头的$A$和$B$具有相同的$\chi$，而不变因子$x^2 + 1, x^2 + 1$和$(x^2 + 1)^2$能将它们区分开。

::: check chk:rcf-invariant-factors
一个$7 \times 7$矩阵$A$有三个不变因子。前两个是$x - 3$和$(x - 3)(x^2 + 1)$，且$\chi_A = (x - 3)^3 (x^2 + 1)^2$。求第三个不变因子和$m_A$。
:::
