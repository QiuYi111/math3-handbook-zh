---
title: 多个最大函数同时出现
---

最大函数不是线性的，所以@prop:hlp-marcinkiewicz-zygmund对它说明不了什么。但我们需要对一串最大函数的估计，如果每个分片$\Delta_j f$被替换成它自己的一个平均。当$r = \infty$时，立刻就有这样的估计：$\sup_j Mf_j \le M(\sup_j |f_j|)$。

::: theorem thm:hlp-fefferman-stein (费弗曼-斯坦因) {lean="none: new; the Carleson project has the maximal theorem but not for sequences"}
设$1 < p, r < \infty$。存在一个仅依赖于$n$、$p$和$r$的常数$C$，使得对定义在$\mathbb{R}^n$上的所有可测函数序列$(f_j)$，有
$$ \Big\lVert \Big( \sum_j (Mf_j)^r \Big)^{1/r} \Big\rVert_p \le C \, \Big\lVert \Big( \sum_j |f_j|^r \Big)^{1/r} \Big\rVert_p . $$ {#eq:hlp-fefferman-stein}
:::

这是**向量值最大不等式**。$p = r$的情形是每个$f_j$的最大定理。对于$p > r$，我们以权重$w$检验$(Mf_j)^r$的和，而@thm:hmx-weighted将最大算子从$f_j$移到$w$。对于$p < r$则没有这样的步骤。我们在$p = 1$处证明一个弱界，并在$1$与$r$之间进行插值。

::: proof
设右边为有限值。则每个$f_j$属于$L^p$。由单调收敛性，只需考虑有限个函数$f_1, \dots, f_N$，且$C$与$N$无关。令$F = \big( \sum_j |f_j|^r \big)^{1/r}$。

*$p = r$的情况。* 由@prop:ldiff-maximal-lp知$\sum_j \int (Mf_j)^r \, dx \le C \sum_j \int |f_j|^r \, dx$。

*情形$p > r$。* 设$q$与$\frac pr$共轭，设$w \ge 0$为简单函数，满足$\lVert w \rVert_q \le 1$。由@eq:hmx-weighted-strong（指数为$r$）、Hölder不等式及$L^q$中的极大定理，有$1 < q < \infty$，
$$ \int \sum_j (Mf_j)^r \, w \, dx \le C \int F^r \, Mw \, dx \le C \, \lVert F^r \rVert_{p/r} \lVert Mw \rVert_q \le C' \lVert F \rVert_p^r . $$ {#eq:hlp-weight-duality}
对于复值简单函数$h$，我们使用$w = |h|$。函数$\sum_j (Mf_j)^r$属于$L^{p/r}$，因此@lem:hip-converse将其在该空间中的范数界定为不超过$C' \lVert F \rVert_p^r$。$r$次方根就是所要证明的结论。

*情形$p < r$。* @exr:hlp-fs-small-p对$F \in L^1(\mathbb{R}^n)$和$\alpha > 0$证明了
$$ \Big| \Big\{ \Big( \sum_j (Mf_j)^r \Big)^{1/r} > \alpha \Big\} \Big| \le \frac{C}{\alpha} \int F \, dx . $$ {#eq:hlp-fs-weak}
在$F$的高度为$\alpha$的停止立方体之外，有$F \le \alpha$，情形$p = r$已足够。在内部，我们将每个$|f_j|$替换为其在立方体上的平均值，这仅在远离立方体的地方使$Mf_j$改变一个常数倍。然后@thm:hip-marcinkiewicz给出了指数$1$与$r$之间的界。
:::

若$k$具有可积的径向上界，则$\sup_t |f_j * k_t| \le C Mf_j$由@thm:hmx-majorant得出。因此该定理对每一个列表$(f_j * k_{t_j})_j$都成立，且不同项$t_j$对应不同的$j$。对于$r = 1$而言，该结论不成立。

::: example ex:hlp-many-intervals (许多短区间)
设$n = 1$，设$f_j$为$[\frac{j-1}{N}, \frac jN)$在$1 \le j \le N$上的指示函数。则$\sum_j f_j = 1_{[0, 1)}$在每个$L^p$中具有范数$1$。在编号为$i$的区间中点，$Mf_j$的最佳区间到达编号为$j$的区间的远端。所以$Mf_j = \frac{1}{2|i - j| + 1}$在那里。对于$N = 2K + 1$和中间区间
$$ \sum_{j=1}^N Mf_j\big( \tfrac12 \big) = 1 + 2 \sum_{m=1}^{K} \frac{1}{2m + 1} , $$ {#eq:hlp-many-intervals}
增长速度类似于 $\log N$。它在 $N = 9$上是 $2.5746$，在 $N = 99$上是 $4.8755$。@exr:hlp-fs-one表明，该和在整个 $[0, 1)$上至少为 $\frac12 \log N$。对于 $r > 1$，幂的和 $(2m + 1)^{-r}$收敛，且没有任何增长。
:::

::: check chk:hlp-vector-maximal
1. 证明 $\sup_j Mf_j \le M(\sup_j |f_j|)$。
2. 为何不能在@eq:hlp-weight-duality中取$r = 1$？
3. 设 $f_j = 1_{E_j}$ 且集合 $E_j$ 互不相交。该定理对 $p = r$ 有何说明？
:::
