---
title: 两个具有相同尾部的数
---

数$\sqrt2$和$\frac{3+\sqrt2}{7}$的部分商为
$$ \sqrt2 = [1; 2, 2, 2, 2, \dots], \qquad \frac{3+\sqrt2}{7} = [0; 1, 1, 1, 2, 2, 2, \dots] . $$
从某处开始，这两个列表变得相同（@fig:dcfr-tails）。不展开它们，怎么能看出这一点？答案是这两个数之间有一个整系数关系。

## 矩阵的乘积

设$\xi$为无理数，其部分商为$a_0, a_1, \dots$，收敛项为$p_n/q_n$，完全商为$x_n = [a_n; a_{n+1}, \dots]$，所以$x_0 = \xi$（@sec:cfr-finite）。T1 中的递推是行列式为$-1$的矩阵之积（@thm:cfr-recurrence）：
$$ \begin{pmatrix} a_0 & 1 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} a_1 & 1 \\ 1 & 0 \end{pmatrix}\cdots\begin{pmatrix} a_n & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} p_n & p_{n-1} \\ q_n & q_{n-1} \end{pmatrix}, \qquad \xi = \frac{p_n x_{n+1} + p_{n-1}}{q_n x_{n+1} + q_{n-1}} . $$ {#eq:dcfr-matrix}
一个行向量为$(a, b)$和$(c, d)$的矩阵作用于无理数$x$的方式是$x \mapsto \frac{ax+b}{cx+d}$。分母不是$0$，因为$x$是无理数且$(c, d) \neq (0, 0)$。矩阵的乘积作用相当于函数的复合。

::: definition def:dcfr-equivalent (等价的数)
两个无理实数$\xi$和$\eta$称为等价的，如果对某些满足$ad - bc = \pm1$的整数$a, b, c, d$，有$\eta = \frac{a\xi + b}{c\xi + d}$。
:::

行列式为$\pm1$的整数矩阵构成一个群，因此这是一个等价关系。由@eq:dcfr-matrix可知，每个$\xi$都与它的所有完全商等价。

::: example ex:dcfr-root-two (一个连接矩阵)
我们有$\frac{3+\sqrt2}{7} = [0; 1, 1, \sqrt2]$，而$0, 1, 1$的矩阵乘积的行是$(1, 1)$和$(2, 1)$。所以
$$ \frac{\sqrt2 + 1}{2\sqrt2 + 1} = \frac{(\sqrt2+1)(2\sqrt2-1)}{7} = \frac{3+\sqrt2}{7}, \qquad 1\cdot1 - 1\cdot2 = -1 . $$
这两个数等价。
:::

::: pitfall pit:dcfr-determinant
整数系数并不足够。具有行$(2, 0)$和$(0, 1)$的矩阵将$\sqrt2$映射到$2\sqrt2 = [2; 1, 4, 1, 4, \dots]$，但其行列式为$2$。根据下一个定理，这两个数不等价。
:::

## Serret 定理

::: theorem thm:dcfr-serret (塞尔特) {lean="none: Mathlib has no theorem about two numbers with the same tail"}
设$\xi$和$\eta$为无理实数，其完全商分别为$x_n$和$y_n$。它们等价当且仅当对某个$m, k \geq 0$有$x_m = y_k$。这时平移后，从某处起两者的部分商一致。
:::

为了证明，我们要在一个矩阵中认出连分数。下面的引理在第一列大于第二列时完成这一识别。

::: lemma lem:dcfr-tail (矩阵的完全商) {lean="none: a step of the theorem of Serret, not in Mathlib"}
设$P, P', Q, Q'$为整数，且满足$PQ' - P'Q = \pm1$和$Q > Q' > 0$。设$x > 1$为无理数且满足$\eta = \frac{Px + P'}{Qx + Q'}$。则$x$是$\eta$的一个完全商。
:::

::: proof
$P$和$Q$没有公因数，且$Q \geq 2$。所以$P/Q$不是整数。由@prop:cfr-rational-finite知，它恰好有两个有限展开式，且长度相差一。因此我们可以将$P/Q = [b_0; b_1, \dots, b_m]$写成$m \geq 1$，也可写成$(-1)^{m-1} = PQ' - P'Q$。整数$b_0$可能为负数，且$b_i \geq 1$适用于$i \geq 1$。

设$p_i/q_i$为该展开式的收敛项。则$p_m = P$和$q_m = Q$，因为这两个分数均处于最简形式且分母为正。由@prop:cfr-determinant得$Pq_{m-1} - p_{m-1}Q = (-1)^{m-1} = PQ' - P'Q$。因此$P(Q' - q_{m-1}) = Q(P' - p_{m-1})$，且$Q$整除$Q' - q_{m-1}$。其中$0 < Q' < Q$和$0 < q_{m-1} \leq q_m = Q$，故$\lvert Q' - q_{m-1}\rvert < Q$。其差为$0$，于是$P' = p_{m-1}$也成立。由@thm:cfr-recurrence得$\eta = \frac{p_m x + p_{m-1}}{q_m x + q_{m-1}} = [b_0; b_1, \dots, b_m, x]$。将$x > 1$代入其自身的无限展开式，其首个部分商至少为$1$。这是$\eta$的一个无限展开式，而无理数仅有唯一的（@sec:cfr-infinite）。所以$x$是$\eta$的完全商，索引为$m + 1$。
:::

现在证明@thm:dcfr-serret。思路如下：把$\eta$写成$\xi$的一个完全商$x_{n+1}$，考察$n$很大时的新矩阵，会发现它的第一列大于第二列。

::: proof
先假设$x_m = y_k$。由@eq:dcfr-matrix，$\xi$与$x_m$等价，$\eta$与$y_k$等价。所以$\xi$与$\eta$等价。（对于$m = 0$无需证明，因为$x_0 = \xi$。）

现在令$\eta = \frac{a\xi+b}{c\xi+d}$，其中$ad - bc = \pm1$。若$c\xi + d < 0$，就把四个整数的符号都改变。所以可以假设$c\xi + d > 0$。对$n \geq 2$，插入@eq:dcfr-matrix：
$$ \eta = \frac{P x_{n+1} + P'}{Q x_{n+1} + Q'}, \qquad Q = cp_n + dq_n, \quad Q' = cp_{n-1} + dq_{n-1}, $$
其中$P = ap_n + bq_n$，$P' = ap_{n-1} + bq_{n-1}$。行列式$PQ' - P'Q$是两个行列式$\pm1$的乘积。比较$Q$和$Q'$。由于
$$ Q = q_n(c\xi + d) + c\,(p_n - q_n\xi), \qquad Q' = q_{n-1}(c\xi+d) + c\,(p_{n-1} - q_{n-1}\xi) $$
且由$p_n - q_n\xi \to 0$（@thm:cfr-error）得$Q' \to \infty$。差$Q - Q'$等于$(q_n - q_{n-1})(c\xi + d)$加上一个趋于$0$的项。因为$q_n - q_{n-1} \geq q_{n-2}$，所以$Q - Q' \to \infty$也成立。当$n$充分大时，$Q > Q' > 0$，而$x_{n+1} > 1$是无理数。由@lem:dcfr-tail，$x_{n+1}$是$\eta$的一个完全商。
:::

## 同一幅图，换一组基

在T1中，$\xi$的渐近分数是直线$y = \xi x$（@fig:cfr-lattice-sail）两侧两个多边形——帆——的顶点。行列式为$\pm1$的矩阵把格点$\mathbb{Z}^2$映到自身，并把$\xi$的直线映到$\eta$的直线（@fig:dcfr-geodesic）。

::: figure fig:dcfr-geodesic {fig=t8-dcfr-geodesic width=1.0}
斜率为$\sqrt2$和$\frac{3+\sqrt2}{7}$的直线，其上的点为渐近分数$(q_n, p_n)$，两条帆经过这些点。矩阵@ex:dcfr-root-two把左边标出的顶点映到右边标出的顶点。右边的顶点$(0, 1)$和$(1, 0)$不是任何顶点的像。
:::

图中映射是$(q, p) \mapsto (2p + q, p + q)$。它把$\sqrt2$的顶点$(1, 1)$、$(2, 3)$、$(5, 7)$映到$\frac{3+\sqrt2}{7}$的顶点$(3, 2)$、$(8, 5)$、$(19, 12)$。帆的起始部分取决于坐标轴，而该映射会移动坐标轴。远离$0$时，帆只取决于直线，等价数共享这一部分。

::: check chk:dcfr-opening
1. 求$\sqrt2$和$1 + \sqrt2$共有的第一个完全商，以及连接它们的矩阵。
2. 哪个矩阵连接$\xi$和$\xi + 5$？哪个矩阵连接$\xi$和$1/\xi$？
3. @lem:dcfr-tail的证明在哪里用到了有理数有两个展开式？
:::
