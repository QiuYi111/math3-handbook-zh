---
title: 矩阵的范数
---

A1 曾用谱范数和弗罗贝尼乌斯范数来衡量矩阵。本节把这两个范数放进同一个框架，即算子范数，并另外引入两种计算更省力的范数。N2 第一章更详细地讨论$\mathbb{R}^n$上的范数。这里$F$是$\mathbb{R}$或$\mathbb{C}$，而$F^n$中的向量是列向量。

::: definition def:man-norm (范数)
域$F$上向量空间$V$的一个范数是一个从$V$到$[0, \infty)$的函数$x \mapsto \lVert x \rVert$，使得对所有$x, y \in V$和$c \in F$满足：

1. $\lVert x \rVert = 0$ 只在 $x = 0$ 时成立；
2. $\lVert c x \rVert = |c| \, \lVert x \rVert$;
3. $\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$.
:::

::: lean def:man-norm
:::

在$F^n$中我们使用三种范数：
$$ \lVert x \rVert_1 = \sum_{i=1}^n |x_i| , \qquad \lVert x \rVert_2 = \Big( \sum_{i=1}^n |x_i|^2 \Big)^{1/2} , \qquad \lVert x \rVert_\infty = \max_i |x_i| . $$ {#eq:man-p-norms}
2-范数就是 A1 和第八章中讲过的长度。1-范数和最大范数的规则都容易验证，而对 2-范数来说，规则 3 就是第八章的三角不等式。@fig:man-unit-balls画出了$\mathbb{R}^2$中的单位球。

::: figure fig:man-unit-balls {fig=a2-man-unit-balls width=0.5}
$\mathbb{R}^2$中三种范数的单位球$\lVert x \rVert \le 1$：1-范数对应菱形，2-范数对应圆盘，最大范数对应正方形。它们层层嵌套，是因为$\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1$。
:::

三个范数彼此接近：
$$ \lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1 \le n \lVert x \rVert_\infty . $$ {#eq:man-norm-compare}
第一个不等式成立，是因为平方和中的每一项都不超过整个平方和。第二个不等式成立，是因为$(\sum |x_i|)^2$包含所有的$|x_i|^2$项；第三个不等式成立，是因为每一个$|x_i|$都不超过最大值。还有更强的结论：有限维空间上的任意两个范数都是等价的，即存在常数$c, C > 0$，使得对所有$x$都有$c \lVert x \rVert \le \lVert x \rVert' \le C \lVert x \rVert$。N2 第一章用紧性证明了这一点，我们在这里不作证明。它的主要推论是：当且仅当一个向量序列在每一个范数下都收敛时，它才在某个范数下收敛，也就是说，这等同于逐项收敛。矩阵也如此，因为所有$m \times n$矩阵构成一个维数为$mn$的空间。

## 算子范数

::: definition def:man-operator-norm (算子范数)
设$\lVert \cdot \rVert$是$F^n$上的一个范数。一个$n \times n$矩阵$A$的算子范数是
$$ \lVert A \rVert = \max_{x \ne 0} \frac{\lVert A x \rVert}{\lVert x \rVert} = \max_{\lVert x \rVert = 1} \lVert A x \rVert . $$ {#eq:man-operator-norm}
记$\lVert A \rVert_1$、$\lVert A \rVert_2$和$\lVert A \rVert_\infty$为在@eq:man-p-norms中三个范数下的算子范数。
:::

::: lean def:man-operator-norm
:::

最大值之所以存在，是因为$x \mapsto \lVert Ax \rVert$是连续的，而单位球面是闭且有界的。算子范数是$A$拉伸向量的最大倍数，@fig:man-operator-norm画出了 2-范数和最大范数下的情形。对于 2-范数，它就是 A1 中的谱范数。

::: figure fig:man-operator-norm {fig=a2-man-operator-norm width=0.95}
$A = \begin{bmatrix} 1.5 & 0.5 \\ 0.3 & 1 \end{bmatrix}$的拉伸。（a）$A$将单位圆映射为一个椭圆，其最长半径为$\lVert A \rVert_2 = \sigma_1 = 1.73$。（b）$A$将最大范数下的单位正方形映射为一个平行四边形，该平行四边形在角点$A(1, 1) = (2, 1.3)$处延伸至边长为一半的正方形$\lVert A \rVert_\infty = 2$。
:::

::: proposition prop:man-operator-norm-rules (算子范数的规则)
算子范数是$n \times n$矩阵上的一个范数，并且对所有$A$、$B$和$x$有
$$ \lVert A x \rVert \le \lVert A \rVert \, \lVert x \rVert , \qquad \lVert A B \rVert \le \lVert A \rVert \, \lVert B \rVert , \qquad \lVert I \rVert = 1 . $$
:::

::: proof
对$\lVert A \rVert$有三条范数规则，它们可以由$\lVert A x \rVert$对应的规则取最大值得出。第一个不等式正是定义。对第二个不等式，有$\lVert ABx \rVert \le \lVert A \rVert \, \lVert Bx \rVert \le \lVert A \rVert \, \lVert B \rVert \, \lVert x \rVert$。最后一条规则成立，是因为$Ix = x$。
:::

::: lean prop:man-operator-norm-rules
:::

如果矩阵上的范数对一切$\lVert AB \rVert \le \lVert A \rVert \, \lVert B \rVert$都成立，就称它是子乘性的。弗罗贝尼乌斯范数是子乘性的，但它不是算子范数，因为$\lVert I \rVert_F = \sqrt n$。@eq:man-p-norms中的三种算子范数都有具体的计算公式。

::: proposition prop:man-norm-formulas (三种算子范数)
对于一个$n \times n$矩阵$A$，
$$ \lVert A \rVert_1 = \max_j \sum_{i=1}^n |a_{ij}| , \qquad \lVert A \rVert_\infty = \max_i \sum_{j=1}^n |a_{ij}| , \qquad \lVert A \rVert_2 = \sigma_1(A) . $$ {#eq:man-norm-formulas}
所以$\lVert A \rVert_1$是$|a_{ij}|$中最大的列和，$\lVert A \rVert_\infty$是最大的行和。
:::

::: proof
设$\lVert x \rVert_\infty = 1$。则$|(Ax)_i| \le \sum_j |a_{ij}| \, |x_j| \le \sum_j |a_{ij}|$，所以$\lVert A \rVert_\infty$至多等于最大的行和。设第$i$行的和最大，并取$x_j = \overline{a_{ij}} / |a_{ij}|$；若$a_{ij} = 0$，则取$x_j = 1$。于是有$\lVert x \rVert_\infty = 1$、$(Ax)_i = \sum_j |a_{ij}|$，所以上界可以达到。$\lVert A \rVert_1$的公式为@exr:man-one-norm。对于2-范数，由@cor:spec-svd将$A = U \Sigma V^*$写成这种形式。由于$U$和$V$是酉矩阵，所以有$\lVert A x \rVert_2 = \lVert \Sigma V^* x \rVert_2$和$\lVert V^* x \rVert_2 = \lVert x \rVert_2$，而$\Sigma$的最大拉伸就是$\sigma_1$，如@thm:norm-sigma所示。
:::

::: lean prop:man-norm-formulas
:::

对于@fig:man-operator-norm中的矩阵，列和是1.8和1.5，行和是2和1.3。所以$\lVert A \rVert_1 = 1.8$、$\lVert A \rVert_\infty = 2$，而$\lVert A \rVert_2 = 1.73$需要用到最大的奇异值。计算1-范数和最大范数只需把元素扫描一遍，程序包`examples/A2/cond`就是这样计算的。

::: check chk:man-norms
1. 求向量$x = (3, -4, 0)$的$\lVert x \rVert_1$、$\lVert x \rVert_2$和$\lVert x \rVert_\infty$。
2. 求矩阵$A = \begin{bmatrix} 1 & -2 \\ 3 & 4 \end{bmatrix}$的$\lVert A \rVert_1$、$\lVert A \rVert_\infty$和$\lVert A \rVert_F$。
3. 设$A^2 = A \ne 0$。证明：在每一种算子范数下都有$\lVert A \rVert \ge 1$。
:::
