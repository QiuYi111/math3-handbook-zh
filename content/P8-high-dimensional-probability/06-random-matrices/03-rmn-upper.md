---
title: 网上的范数
---

一个$m \times n$矩阵的范数是$\langle Ax, y \rangle$在两个球面上的最大值。只用球面的网，就能把它近似到常数因子内。

::: lemma lem:rmn-net-norm (网上的范数) {lean="none: a new tie, planned for this chapter"}
设 $0 < \varepsilon < \frac12$。设 $\mathcal N$是 $\varepsilon$-网，其点属于 $S^{n-1}$，且点集为 $S^{n-1}$，$\mathcal M$是 $S^{m-1}$之一，其点属于 $S^{m-1}$。

1. 对于每一个实矩阵 $m \times n$ $A$
$$ \sup_{x \in \mathcal N, \, y \in \mathcal M} \lvert \langle Ax, y \rangle \rvert \le \lVert A \rVert \le \frac{1}{1 - 2 \varepsilon} \sup_{x \in \mathcal N, \, y \in \mathcal M} \lvert \langle Ax, y \rangle \rvert . $$ {#eq:rmn-net-norm}
2. 对于每一个实对称矩阵 $n \times n$ $S$
$$ \sup_{x \in \mathcal N} \lvert \langle Sx, x \rangle \rvert \le \lVert S \rVert \le \frac{1}{1 - 2 \varepsilon} \sup_{x \in \mathcal N} \lvert \langle Sx, x \rangle \rvert . $$ {#eq:rmn-net-symmetric}
:::

想法：将两个单位向量中的一个沿$\varepsilon$移动到网络上的某一点，形式的变化最多为$\varepsilon \lVert A \rVert$。@exr:rmn-net-norm要求证明。第二部分对非对称矩阵不成立。平面绕$90$度旋转的范数为$1$，且对任意$x$有$\langle Sx, x \rangle = 0$。@fig:rmn-net-norm展示了圆上的第二部分。

::: figure fig:rmn-net-norm {fig=p8-rmn-net-norm width=0.85}
单位圆上的形式$\langle Sx, x \rangle$，其中$x = (\cos \varphi, \sin \varphi)$，对称矩阵$S$的行是$(2, 0.8)$和$(0.8, -1)$。点表示它在网格上的取值，该网格具有$\varepsilon = \frac14$。上方虚线位于$\lVert S \rVert = 2.2$，下方虚线位于网格上的最大值$2.06$。
:::

::: theorem thm:rmn-upper (随机矩阵的范数) {lean="none: the sub-Gaussian norm is not in Mathlib"}
设$A$为一个$m \times n$矩阵，其各元素独立，均值为$0$，且对所有$i$和$j$有$\lVert a_{ij} \rVert_{\psi_2} \le K$。则对任意$t \ge 0$
$$ \mathbb{P}\big( \lVert A \rVert \le C K ( \sqrt m + \sqrt n + t ) \big) \ge 1 - 2 e^{-t^2} . $$ {#eq:rmn-upper}
常数$C = 6$已足够。
:::

::: proof
我们可以假设 $K > 0$。*一对情况。* 对于单位向量 $x$ 和 $y$，变量 $\langle Ax, y \rangle = \sum_{i,j} a_{ij} y_i x_j$ 是带有权重 $y_i x_j$ 的独立项的和。这些权重的平方和为 $\lvert x \rvert^2 \lvert y \rvert^2 = 1$。因此，@eq:sgv-hoeffding-weights 给出 $\mathbb{P}( \lvert \langle Ax, y \rangle \rvert \ge u ) \le 2 e^{-u^2/(4K^2)}$ 对于 $u \ge 0$。

*网的所有配对。* 由@prop:rmn-volume可知，对于$\varepsilon = \frac14$，两个球各有一个网$\mathcal N$和$\mathcal M$，点数分别至多为$9^n$和$9^m$。设$u = 2K \sqrt{(m + n) \log 9 + t^2}$。对$9^{m+n}$对配对用并集不等式得
$$ \mathbb{P}\Big( \max_{x \in \mathcal N, \, y \in \mathcal M} \lvert \langle Ax, y \rangle \rvert \ge u \Big) \le 9^{m+n} \cdot 2 e^{-u^2/(4K^2)} = 2 e^{-t^2} . $$ {#eq:rmn-union}

*所有配对。* 在此事件之外，由@lem:rmn-net-norm得$\lVert A \rVert \le 2u$。由于$m + n \le (\sqrt m + \sqrt n)^2$和$\log 9 > 1$，有$2u \le 4 \sqrt{\log 9} \, K (\sqrt m + \sqrt n + t)$，且$4 \sqrt{\log 9} < 6$。
:::

顺序正确。如果各项的方差为$1$，则$\mathbb{E} \lvert A e_1 \rvert^2 = m$和$\mathbb{E} \lvert A^{\mathsf T} e_1 \rvert^2 = n$。因此$\mathbb{E} \lVert A \rVert^2 \ge \max(m, n) \ge \frac14 (\sqrt m + \sqrt n)^2$。范数的均值位于@exr:rmn-mean-norm和@exr:rmn-lower。

::: example ex:rmn-union-cost (并集界限的成本)
对于符号矩阵$1{,}000 \times 250$，两个网给出至多$9^{1{,}250}$对，这是一个有$1{,}193$位的数。对一对，@eq:sgv-signs给出尾部$2e^{-u^2/2}$。乘积$9^{1{,}250} \cdot 2 e^{-u^2/2}$在$u = 74.1$处大于$1$，在$u = 74.2$处小于$0.01$。所以以至少$0.99$的概率有$\lVert A \rVert \le 148.4$。把超过$10^{1{,}000}$个事件求并集，只花费一个常数因子：界是@ex:rmn-signs的值$47.4$的$3.1$倍。
:::

::: pitfall pit:rmn-independence (独立是必需的)
设$A$的所有元素都等于同一个随机符号$\varepsilon_1$。每个元素的分布与@ex:rmn-signs中的相同。但取$e = (1, \ldots, 1) \in \mathbb{R}^m$和$f = (1, \ldots, 1) \in \mathbb{R}^n$时，$A = \varepsilon_1 e f^{\mathsf T}$，所以在任何情况下都有$\lVert A \rVert = \lvert e \rvert \lvert f \rvert = \sqrt{mn}$。对于$m = 1{,}000$和$n = 250$，这是$500$。
:::

对于$[-1, 1]$中的独立项，其范数与其中位数相差$t$或以上，概率至多为$4e^{-t^2/16}$（@cor:tcd-matrix-norm）。这并未说明中位数的位置，而@thm:rmn-upper对中位数给出了界限。

::: check chk:rmn-upper
1. 为何证明对所有矩阵选取一个网，而不是为给定的$A$单独选取一个网？
2. 证明在网具有$\varepsilon = \frac18$时，将$6$替换为哪个常数？
3. 对于哪个$t$，@eq:rmn-upper有所陈述？
:::
