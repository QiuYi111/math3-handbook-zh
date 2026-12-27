---
title: 平面的高度
---

兰兰关于超平面的罗思引理要求超平面$S(Q)$的@lem:dsub-vanishing具有较大的高度。本节表明它们确实具有较大的高度，或者$S(Q)$不移动。

## 有理子空间的高度

对于$\mathbb{Q}^n$的子空间$S$，$S \cap \mathbb{Z}^n$中的点在$S \otimes \mathbb{R}$中构成一个格。它的余体积就是*高度*$H(S)$。超平面$S$有一个*本原法向量*$N \in \mathbb{Z}^n$：向量$N$的各个分量没有公因数，且$S = \{x : N \cdot x = 0\}$。行$N$的余子式就是它的各个分量，它们的最大公因数是$1$。因此由@prop:dsie-kernel-lattice得到
$$ H(S) = \lvert N\rvert_2 . $$ {#eq:dsub-height}
对于线性无关的$v_1, \dots, v_{n-1} \in \mathbb{R}^n$，*叉积*$v_1 \times \dots \times v_{n-1}$是满足$y \cdot (v_1 \times \dots \times v_{n-1}) = \det(y, v_1, \dots, v_{n-1})$对所有$y$都成立的向量。它的分量是将列$v_j$排成的矩阵的$n - 1$阶余子式，相差一个符号。它的长度是以$v_j$为棱的平行多面体的$(n - 1)$-体积。如果$v_j$是$S$中的整向量，那么叉积等于$k$乘以$\pm N$，其中$k$是这些向量生成的格在$S \cap \mathbb{Z}^n$中的指数。

::: example ex:dsub-height (空间中的一个平面)
设$S$为平面$3x - 5y + 2z = 0$，因此$H(S) = \sqrt{38} = 6.164\ldots$。点$(5, 3, 0)$和$(2, 0, -3)$位于其中，且$(5, 3, 0) \times (2, 0, -3) = (-9, 15, -6) = -3\,(3, -5, 2)$。所以它们张成一个指数为$3$的子格。点$(1, 1, 1)$和$(5, 3, 0)$给出$(-3, 5, -2)$，因此它们是$S \cap \mathbb{Z}^3$的一组基。
:::

@fig:dsub-height展示了这个平面及其格的一个胞元。

::: figure fig:dsub-height {fig=t8-dsub-height width=0.8}
平面$3x - 5y + 2z = 0$，以及它靠近$0$的整数点。以$(1, 1, 1)$和$(5, 3, 0)$为边的阴影平行四边形是面积为$\sqrt{38}$的一个胞元，而以$(5, 3, 0)$和$(2, 0, -3)$为边的平行四边形面积是它的三倍。法向量$(3, -5, 2)$画成箭头。
:::

## 二分情形

设形式如@sec:dsub-index中，且$\lvert c_i\rvert \leq 1$。对于满足$\lambda_{n-1}(Q) \leq Q^{-\delta}$的$Q$，令$v_1, \dots, v_{n-1}$取到$\Pi_c(Q)$的最前面的$n - 1$个极小值，令$S(Q)$为它们的张成空间，并令$N(Q)$为其本原法向量。

叉积将$N(Q)$与@sec:dsub-parametric的对偶形式$L^*_i$联系起来。对于每个矩阵$M$，都有$Mv_1 \times \dots \times Mv_{n-1} = (\det M)\,M^{-\mathsf T}(v_1 \times \dots \times v_{n-1})$，因为两边都与$y$的乘积$\det M\det(M^{-1}y, v_1, \dots)$相等。左边的第$i$个分量是矩阵$(L_l(v_j))$去掉第$l = i$行后的余子式。由于$\lvert L_l(v_j)\rvert \leq \lambda_jQ^{c_l}$和$\sum_{l\neq i}c_l = -c_i$，
$$ \lvert L^*_i(N(Q))\rvert \leq \frac{(n-1)!}{\lvert D\rvert}\,\lambda_1\cdots\lambda_{n-1}\,Q^{-c_i} \leq C_1Q^{-c_i-\eta} , \qquad \eta = (n - 1)\delta . $$ {#eq:dsub-normal}
设$I = \{i : c_i \geq -\eta/2\}$。它非空，因为存在一些$c_i \geq 0$。对于$i \in I$，上界为$C_1Q^{-\eta/2}$。设$V(I)$是由满足对所有$i \in I$都有$L^*_i(y) = 0$的整点$y$张成的$\mathbb{Q}^n$的子空间。它依赖于形式、$c$和$\delta$，但不依赖于$Q$。

::: proposition prop:dsub-dichotomy (平面固定或高度较大) {lean="none: Mathlib has no successive minima of a lattice"}
设$\mathcal{Q}$是满足$\lambda_{n-1}(Q) \leq Q^{-\delta}$的数的无界集合$Q \geq 1$，且$\gamma = \eta/(2d)$。

1. 若$V(I) \neq 0$，则$V(I)$是一条直线，且对所有大的$Q \in \mathcal{Q}$都有$S(Q) = V(I)^\perp$。
2. 若$V(I) = 0$，则对所有大的$Q \in \mathcal{Q}$都有$H(S(Q)) \geq Q^\gamma$。

两种情形下，对所有大的$Q \in \mathcal{Q}$都有$H(S(Q)) \leq Q^n$。
:::

::: proof
*第1部分。* 设$y_1, \dots, y_k$是张成$V(I)$的整点。则$y_l \cdot v_j = \sum_{i\notin I}L^*_i(y_l)L_i(v_j)$，且对$i \notin I$有$\lvert L_i(v_j)\rvert \leq Q^{c_i-\delta} < Q^{-\eta/2}$。所以当$Q$很大时$\lvert y_l \cdot v_j\rvert < 1$，而这个整数是$0$。因此$V(I)$与$S(Q)$正交，所以它位于直线$\mathbb{Q}N(Q)$上。于是$V(I) = \mathbb{Q}N(Q)$且$S(Q) = V(I)^\perp$。

*第2部分。* 由于$V(I) = 0$，存在某个$i \in I$使得$L^*_i(N(Q)) \neq 0$。矩阵$M^{-\mathsf T}$的元素都属于$K$。如同@prop:dsub-reduction的证明中那样，刘维尔不等式给出$\lvert L^*_i(N)\rvert \geq c_2\lvert N\rvert^{-(d-1)}$。结合@eq:dsub-normal，得到$\lvert N(Q)\rvert^{d-1} \geq (c_2/C_1)Q^{\eta/2}$。当$d = 1$时，左边为$1$，所以情形2不可能发生。当$d \geq 2$时，它对大的$Q$给出$\lvert N(Q)\rvert_2 \geq Q^{\eta/(2d)}$。

*上界。* 有$\lvert v_j\rvert \leq AQ$，因为$\lambda_j \leq 1$和$\lvert c_i\rvert \leq 1$。$N(Q)$的长度至多是$v_1 \times \dots \times v_{n-1}$的长度，而后者至多为$\prod\lvert v_j\rvert_2 \leq (\sqrt n\,AQ)^{n-1}$。
:::

对于$n = 2$，超平面是经过好的逼近的直线（@exr:dsub-dichotomy-lines）。

::: check chk:dsub-heights
1. 求由$(1, 2, 0)$和$(0, 1, 2)$张成的平面的本原法向量和高度。
2. 为什么$I$不是空集？
3. 在证明的第1部分中，哪里用到了$\lambda_{n-1}(Q) \leq Q^{-\delta}$？
:::
