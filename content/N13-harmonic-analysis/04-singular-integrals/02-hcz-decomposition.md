---
title: 切割一个函数
---

在第二章中，我们在高度$\alpha$处切开$f$：一部分是满足$|f| \le \alpha$的$f$，另一部分是其余部分。对有消去性的算子来说，这还不够，因为大块部分本身没有消去性。我们想把它换成一个函数，使其支撑集的每一块上积分都为$0$。这些块应当是互不重叠的立方体。@sec:hmx-dyadic的停止立方体具有这些性质。

::: theorem thm:hcz-decomposition (Calderón-Zygmund 分解) {lean="none: new; Mathlib has no dyadic cubes and no decomposition of this kind"}
设$f \in L^1(\mathbb{R}^n)$，$\alpha > 0$。设$Q_1, Q_2, \dots$为$|f|$的平均值高于$\alpha$的最大二进立方体。它们互不相交，个数可以是有限或$0$。于是
$$ f = g + b , \qquad b = \sum_k b_k , $$ {#eq:hcz-decomposition}
其中$g$和$b_k$具有这些性质。

1. $|g| \le 2^n \alpha$几乎处处成立，$\lVert g \rVert_1 \le \lVert f \rVert_1$，且$\lVert g \rVert_2^2 \le 2^n \alpha \, \lVert f \rVert_1$。
2. 在$Q_k$外，$b_k = 0$，$\int b_k \, dx = 0$，并且$\lVert b_k \rVert_1 \le 2 \int_{Q_k} |f| \, dx \le 2^{n+1} \alpha \, |Q_k|$。
3. $\sum_k |Q_k| \le \frac1\alpha \lVert f \rVert_1$.
4. 如果还有$f \in L^p(\mathbb{R}^n)$，且$1 \le p < \infty$，那么$\lVert g \rVert_p \le \lVert f \rVert_p$，$\lVert b_k \rVert_p \le 2 \lVert f 1_{Q_k} \rVert_p$，并且$\sum_k b_k$在$L^p$中收敛。
:::

::: proof
$|f|$在立方体$Q$上的平均值至多为$\lVert f \rVert_1 / |Q|$。所以平均值高于$\alpha$的二进立方体的边长有界；由@prop:hmx-dyadic-cubes，每个都包含在一个最大立方体中，而且这些最大立方体互不相交。由@eq:hmx-stopping和@eq:hmx-stopping-outside，
$$ \alpha < \frac{1}{|Q_k|} \int_{Q_k} |f| \, dx \le 2^n \alpha , \qquad |f| \le \alpha \ \text{ almost everywhere outside } \bigcup_k Q_k . $$ {#eq:hcz-stopping}
左边不等式表示$|Q_k| < \frac1\alpha \int_{Q_k} |f| \, dx$。对$k$求和得到第3部分。

设$m_k$为$f$在$Q_k$上的平均值。对每个$k$，在$Q_k$上令$g = m_k$；在立方体外令$g = f$，并令$b_k = (f - m_k) 1_{Q_k}$。于是每一点处都有$f = g + \sum_k b_k$，因为求和中至多有一项不为$0$，并且$\int b_k \, dx = 0$。在$Q_k$上，由@eq:hcz-stopping得$|g| = |m_k| \le 2^n \alpha$。

对于$1 \le p < \infty$，赫尔德不等式给出$|m_k|^p |Q_k| \le \int_{Q_k} |f|^p \, dx$。在立方体$g = f$之外，因此$\lVert g \rVert_p \le \lVert f \rVert_p$。此外$\lVert b_k \rVert_p \le \lVert f 1_{Q_k} \rVert_p + |m_k| |Q_k|^{1/p} \le 2 \lVert f 1_{Q_k} \rVert_p$。对于$p = 1$，这些是第1和第2部分中剩余的结论，其中包含$\int |g|^2 \, dx \le 2^n \alpha \int |g| \, dx$。$b_k$分布在互不相交的集合上，所以
$$ \Big\lVert \sum_{k > N} b_k \Big\rVert_p^p = \sum_{k > N} \lVert b_k \rVert_p^p \le 2^p \sum_{k > N} \int_{Q_k} |f|^p \, dx . $$
若$f \in L^p$，则当$N \to \infty$时，这趋近于$0$。因此该级数在$L^p$中收敛。
:::

这是$f$在高度$\alpha$处的**卡尔德隆-齐格蒙德分解**。我们称$g$为好部分，称$b_k$为坏部分。这些立方体的并集是集合$\{M_d f > \alpha\}$，即@thm:hmx-dyadic。

::: example ex:hcz-one-cube (一个立方体)
在直线上设$f = 8 \cdot 1_{[0, 1/8)}$，因此$\lVert f \rVert_1 = 1$，并设$\alpha = 1$。$[0, \frac18)$、$[0, \frac14)$、$[0, \frac12)$和$[0, 1)$上的平均值分别为$8$、$4$、$2$和$1$。最后一个值不超过$\alpha$，所以唯一的停止立方体是$Q_1 = [0, \frac12)$。好部分是$g = 2 \cdot 1_{[0, 1/2)}$，它取得允许的最大值$2^n \alpha = 2$。坏部分$b_1$在$[0, \frac18)$上为$6$，在$[\frac18, \frac12)$上为$-2$，其积分为$\frac68 - \frac68 = 0$。在第3部分中，两边分别是$\frac12$和$1$。
:::

@fig:hcz-good-bad展示了另一个$f$的三个函数，其中有两个大小不同的立方体。在@fig:hcz-cubes中，一个大的正方形覆盖了$f$的尖顶，另一个则覆盖了山形的大部分。小正方形位于集合的边缘，在这个集合上$f$高于该高度。

::: figure fig:hcz-good-bad {fig=n13-hcz-good-bad width=0.95}
分段常数函数$f$在$[0, 8)$上的图像，及其好部分$g$和坏部分$b$，高度为$\alpha = 1$（虚线）。两个停止区间$[0, 2)$和$[4, 8)$被涂上阴影。在每个区间上，$g$是$f$的平均值，分别为$\frac32$和$\frac98$，并且$b$的积分为$0$。在这些区间之外，$g = f$和$b = 0$。
:::

::: figure fig:hcz-cubes {fig=n13-hcz-cubes width=0.95}
左图：单位正方形上的函数$f$，在$1024$个小正方形上是常数，值越大颜色越深，其$21$个停止正方形对应高度$\alpha = 1$。在每个停止正方形上，$f$的平均值都大于$1$且不超过$4$。右图：好部分$g$，使用相同的灰度。它在每个停止正方形上取常数平均值，而在外面等于$f$。
:::

界$|g| \le 2^n \alpha$用到了这一点：我们在最大的立方体处停止，而它的父立方体的平均值至多为$\alpha$。任意小立方体上的平均值可以任意大。

::: check chk:hcz-decomposition
1. 求$f = 8 \cdot 1_{[0, 1/8)}$在高度$\alpha = 3$和$\alpha = 9$处的分解。
2. 如果$|f| \le \alpha$几乎处处成立，分解是什么？
3. 设$f \ge 0$。$g \ge 0$是否成立？$|b| \le f$是否成立？
:::
