---
title: 半直线与多边形
---

希尔伯特变换的符号是$-i \operatorname{sgn} \xi$。因此$\frac12 (I + iH)$的符号是$\frac12 (1 + \operatorname{sgn} \xi)$，它对$\xi > 0$是$1$，对$\xi < 0$是$0$（@ex:hht-half-line）。这些规则可以将割线移动到任何位置、任何方向，割线的乘积会形成多边形。

::: proposition prop:hml-polygon (半空间、区间、多边形) {lean="none: new; Mathlib has no bound for the Hilbert transform on Lp"}
设$1 < p < \infty$，设$N_p$为$H$在$L^p(\mathbb{R})$上的范数。

1. 如果$a \in \mathbb{R}^n$，$a \ne 0$，$r \in \mathbb{R}$，那么半空间$\{\xi : a \cdot \xi > r\}$的指示函数的范数在$\mathcal{M}_p(\mathbb{R}^n)$中至多为$\frac12 (1 + N_p)$。
2. 有界区间的指示函数在$\mathcal{M}_p(\mathbb{R})$中的范数至多为$N_p$。在$\mathbb{R}^n$中，边与坐标轴平行的矩形的范数至多为$N_p^n$。
3. 一个由$k$个半空间的公共部分构成的集合的特征函数，其范数至多为$\big( \frac12 (1 + N_p) \big)^k$。

集合的边界可能属于该集合，也可能不属于。
:::

::: proof
这些边界的测度为$0$，这就证明了最后一点。

*第一部分.* 存在一个可逆矩阵 $L$，使得 $L\xi$ 的第一个坐标是 $a \cdot \xi$。因此该符号为 $m(L\xi - (r, 0, \dots, 0))$，带有 $m(\eta) = 1_{(0, \infty)}(\eta_1)$。根据 @prop:hml-rules 的第4条规则，其范数不超过 $1_{(0, \infty)}$ 在直线上的范数。算子 $\frac12 (I + iH)$ 的范数不超过 $\frac12 (1 + N_p)$。

*第2部分* 对于$c \in \mathbb{R}$，算子$M_c H M_{-c}$的符号为$-i \operatorname{sgn}(\xi - c)$，范数为$N_p$。对于端点$c < d$的区间，几乎处处有
$$ 1_{(c, d)}(\xi) = \tfrac12 \big( \operatorname{sgn}(\xi - c) - \operatorname{sgn}(\xi - d) \big) , \qquad T_{1_{(c, d)}} = \tfrac i2 \big( M_c H M_{-c} - M_d H M_{-d} \big) . $$ {#eq:hml-interval}
三角不等式给出$\frac12 (N_p + N_p) = N_p$。矩形的指示函数是$n$个关于单个坐标的函数的乘积，因此规则1和规则4给出$N_p^n$。

*第三部分.* 指示函数是如同第一部分那样的$k$个指示函数的乘积。使用规则1。
:::

这些界不依赖于区间的长度或位置，也不依赖于多边形的大小和形状。@fig:hml-polygon显示了一个六边形，其界为$\big( \frac12 (1 + N_p) \big)^6$。

::: figure fig:hml-polygon {fig=n13-hml-polygon width=0.75}
左：一个半平面内的频率。这个割线在$\mathcal{M}_p$中的范数至多为$\frac12 (1 + N_p)$。右：一个六边形是六个半平面的公共部分，因此它的符号是六个割线的乘积。
:::

::: pitfall
边数确实有影响。具有$k$条边的正多边形在$k \to \infty$时趋近于一个圆，但在$p \ne 2$时我们有$N_p > 1$，且第3部分的界限趋于无穷大。因此规则5对圆没有给出任何结果。
:::

在直线上，我们可以将割补相加，而不是相乘。对于定义在$\mathbb{R}$上的函数$m$，令$V(m)$为$\sum_{i=1}^N |m(t_i) - m(t_{i-1})|$在整个实数有限列表$t_0 < \dots < t_N$上的上确界。若$V(m) < \infty$成立，则极限$m(-\infty)$和$m(\infty)$存在。此时，$m$的实部与虚部在每个区间上具有@def:bv-bounded-variation意义下的有界变差。由@thm:bv-jordan可知，它们是单调函数的差，因此$m$在可数集外连续。

::: proposition prop:hml-bounded-variation (有界变差) {lean="none: new; Mathlib has no bound for the Hilbert transform on Lp"}
设 $1 < p < \infty$，设 $m$是定义在 $\mathbb{R}$上的函数，且满足 $V(m) < \infty$。则
$$ \lVert m \rVert_{\mathcal{M}_p} \le \tfrac12 \, |m(-\infty) + m(\infty)| + \tfrac12 \, N_p \, V(m) . $$ {#eq:hml-bounded-variation}
:::

::: proof
对$k \ge 1$，令$t_i = i 2^{-k}$对$|i| \le 4^k$。令$m_k$在第一个点左侧取$m(-\infty)$，在$m(t_i)$上取$[t_i, t_{i+1})$，在最后一个点右侧（含该点）取$m(\infty)$。若$m$在$\xi$处连续，则$m_k(\xi) \to m(\xi)$。其余$\xi$只有可数多个。因此$m_k \to m$几乎处处成立，而$m$在跳跃点处的取值不起作用。

设$\delta_i$为$m_k$在$t_i$处的跳跃。则$\sum_i |\delta_i| \le V(m)$和$\sum_i \delta_i = m(\infty) - m(-\infty)$。几乎处处$1_{[t, \infty)}(\xi) = \frac12 + \frac12 \operatorname{sgn}(\xi - t)$。因此
$$ m_k(\xi) = m(-\infty) + \sum_i \delta_i \, 1_{[t_i, \infty)}(\xi) = \tfrac12 \big( m(-\infty) + m(\infty) \big) + \tfrac12 \sum_i \delta_i \operatorname{sgn}(\xi - t_i) . $$
每个函数$\operatorname{sgn}(\xi - t_i)$的范数为$N_p$。因此$\lVert m_k \rVert_{\mathcal{M}_p}$对所有$k$至多等于@eq:hml-bounded-variation的右边。规则5得出该结论。
:::

对于一个区间，$V(m) = 2$，且其边界值为$0$。因此@eq:hml-bounded-variation再次给出$N_p$。如果$m$具有连续导数，则$V(m) = \int |m'| \, d\xi$。

条件$V(m) < \infty$并非必要。下一个符号的模为$1$，具有无穷变差，且是直线上的乘子。

::: example ex:hml-wave (波动方程的符号)
设$m(\xi) = e^{i|\xi|}$和$\tau = \frac{1}{2\pi}$。在直线$m(\xi) = \cos \xi + i \operatorname{sgn} \xi \, \sin \xi$上。符号$\cos \xi$和$\sin \xi$是$\frac12 (e^{2\pi i \tau \xi} + e^{-2\pi i \tau \xi})$和$\frac{1}{2i} (e^{2\pi i \tau \xi} - e^{-2\pi i \tau \xi})$，且$i \operatorname{sgn} \xi$是$-1$倍的符号$H$。所以
$$ T_m f(x) = \tfrac12 \big( f(x + \tau) + f(x - \tau) \big) - \tfrac{1}{2i} \big( Hf(x + \tau) - Hf(x - \tau) \big) . $$ {#eq:hml-wave}
因此$\lVert T_m f \rVert_p \le (1 + N_p) \lVert f \rVert_p$对$1 < p < \infty$成立。在$\mathbb{R}^n$中且$n \ge 2$时，符号$e^{i|\xi|}$只是$p = 2$的乘子@peral1980。我们不加证明地陈述此结论；佩拉的论文求出了波动方程的精确指数。球面上所有点发出的波会在同一时刻汇聚到球心，在球心处解的值很大。
:::

::: check chk:hml-half-spaces
1. 让 $m = 2$ 在 $[0, 1)$ 上，$m = 5$ 在 $[1, 3)$ 上，其余部分为 $m = 0$。求 @eq:hml-bounded-variation 的上界。
2. 为什么$1_{[c, d]}$在$\mathcal{M}_p(\mathbb{R})$中的范数对所有$c < d$都相同？
3. 求平面中一个三角形的指示函数的范数上界，以及平面去掉一个三角形后的指示函数的范数上界。
:::
