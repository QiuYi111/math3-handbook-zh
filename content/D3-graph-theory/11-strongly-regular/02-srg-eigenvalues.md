---
title: 特征值
---

这个定义计算长度为2的途径数。邻接矩阵也计算它们（@thm:walks），因此定义可写成一个矩阵方程。

::: theorem thm:srg-matrix-equation (矩阵方程) {lean="none: this library has only the equation for a strongly regular graph, not the converse"}
一个既非完全图也非无边图的图$G$，是参数为$(n, k, a, c)$的强正则图，当且仅当它的邻接矩阵$A$满足
$$ A^2 = kI + aA + c(J - I - A) . $$ {#eq:srg-matrix}
:::

::: proof
$A^2$在$(u, v)$处的元素是从$u$到$v$长度为2的途径数。当$u = v$时，它是$u$的度数。当$u \ne v$时，它是$u$和$v$的公共邻居数。矩阵$J - I - A$是补图的邻接矩阵。因此在右边，$(u, u)$处的元素是$k$，相邻顶点处的元素是$a$，不相邻顶点处的元素是$c$。所以两边完全相同，当且仅当@def:srg-strongly-regular的三个条件都成立。
:::

由于$G$是$k$-正则的，$A\mathbf 1 = k\mathbf 1$，所以$k$是一个特征值。该方程确定了其余的特征值。

::: theorem thm:srg-three-eigenvalues (三个特征值) {lean="none: Mathlib has the matrix equation of a strongly regular graph as `IsSRGWith.matrix_eq`, but not the eigenvalues that follow from it"}
设$G$是参数为$(n, k, a, c)$的连通强正则图。那么$G$恰好有三个不同的特征值：$k$，重数为1；以及两个根$r > s$，
$$ x^2 - (a - c)x - (k - c) = 0 . $$ {#eq:srg-quadratic}
因此$r$和$s$是$\frac12\big((a - c) \pm \sqrt{\Delta}\big)$，其中$\Delta = (a - c)^2 + 4(k - c)$。
:::

::: proof
由@prop:gmx-perron-graph，$k$是单特征值，它的特征空间由$\mathbf 1$张成。由于$A$是对称的，它有一组正交的特征向量基（@thm:spectral-real）。基中除$\mathbf 1$以外的每个向量$\mathbf x$都与$\mathbf 1$正交。所以$J\mathbf x = \mathbf 0$。设$A\mathbf x = \theta\mathbf x$。对$\mathbf x$应用@eq:srg-matrix：
$$ \theta^2\mathbf x = k\mathbf x + a\theta\mathbf x - c\mathbf x - c\theta\mathbf x . $$
因为$\mathbf x \ne \mathbf 0$，且$\theta^2 - (a - c)\theta - (k - c) = 0$和$\theta$满足$r$或$s$。因为$a < k$和$c \le k$，所以$\Delta > 0$和$r \ne s$。如果$r$和$s$中仅有一个发生，则$G$恰好有两个不同的特征值，并由@exr:gmx-three-eigenvalues可知它是完备的。这是错误的，因此两者都发生。
:::

设$f$和$g$分别为$r$和$s$的重数。两个线性方程可确定它们。共有$n$个特征值，其和等于$A$的迹，为0。
$$ 1 + f + g = n , \qquad k + fr + gs = 0 . $$
我们利用$r - s = \sqrt\Delta$和$r + s = a - c$来求解。

::: theorem thm:srg-multiplicities (乘法的次数) {lean="none: rests on thm:srg-three-eigenvalues and a count with traces"}
@thm:srg-three-eigenvalues的特征值$r$和$s$的重数为
$$ f, \ g = \frac12\left( (n - 1) \mp \frac{2k + (n - 1)(a - c)}{\sqrt\Delta} \right) . $$ {#eq:srg-multiplicities}
:::

::: proof
由两个方程$f(r - s) = -k - (n - 1)s$和$g(r - s) = k + (n - 1)r$可得。代入$s = \frac12(a - c - \sqrt\Delta)$和$r = \frac12(a - c + \sqrt\Delta)$，再除以$\sqrt\Delta$。
:::

对于彼得森图，@eq:srg-quadratic等于$x^2 + x - 2 = 0$，因此得到$r = 1$和$s = -2$。然后$\Delta = 9$，而@eq:srg-multiplicities得出$f = \frac12(9 + 3/3) = 5$和$g = 4$。谱为$3^1\, 1^5\, (-2)^4$，与@sec:gmx-matrices中的谱一致。表格列出了各个例子的谱，每项均写作$k^1\, r^f\, s^g$。

| 图形 | $(n, k, a, c)$ | $r^f$ | $s^g$ |
| --- | --- | --- | --- |
| $C_5$ | $(5, 2, 0, 1)$ | $\big(\frac{-1 + \sqrt5}{2}\big)^2$ | $\big(\frac{-1 - \sqrt5}{2}\big)^2$ |
| $K_{3,3}$ | $(6, 3, 0, 3)$ | $0^4$ | $(-3)^1$ |
| 国王图，$3 \times 3$ | $(9, 4, 1, 2)$ | $1^4$ | $(-2)^4$ |
| 兰兰 | $(10, 3, 0, 1)$ | $1^5$ | $(-2)^4$ |
| $T(5)$ | $(10, 6, 3, 4)$ | $1^4$ | $(-2)^5$ |
| $P(13)$ | $(13, 6, 2, 3)$ | $\big(\frac{-1 + \sqrt{13}}{2}\big)^6$ | $\big(\frac{-1 - \sqrt{13}}{2}\big)^6$ |
| 兰兰 | $(16, 5, 0, 2)$ | $1^{10}$ | $(-3)^5$ |
| 赫夫曼-辛顿 | $(50, 7, 0, 1)$ | $2^{28}$ | $(-3)^{21}$ |

图$P(13)$属于@sec:srg-paley，霍夫曼-辛顿图属于@sec:srg-moore。一般车图和$T(m)$属于@exr:srg-families-spectra。

@thm:srg-three-eigenvalues的逆命题也成立。一个连通正则图若恰好有三个不同的特征值，则它是强正则图（@exr:srg-converse）。因此，强正则图是连通正则图中在完全图之后具有最少特征值的图形。

::: check chk:srg-eigenvalues
1. 求$4 \times 4$棋盘的车图的特征值及其重数，参数为$(16, 6, 2, 2)$。
2. 在$C_5$中两个不相邻顶点的对应位置检查@eq:srg-matrix是否成立。
3. 从彼得森图的谱中求出$\operatorname{tr} A^2$，并与@eq:gmx-traces进行比较。
:::
