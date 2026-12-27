---
title: 链接：N5 中沿布朗路径的调和函数
---

本节将布朗运动与 N5 的调和函数进行比较。后续内容不受其影响。

## 布朗运动求解狄利克雷问题 {#sec:ctm-kakutani-link link=N5}

设 $U$ 为平面上的有界区域，$f$ 在 $\partial U$ 上连续。狄利克雷问题要求找到一个函数，它在 $\bar U$ 上连续，在 $U$ 上调和，并且在 $\partial U$ 上等于 $f$（@def:harm-dirichlet-problem）。设 $\tau = \inf\{t \ge 0 : B_t \notin U\}$。1944年，角谷静夫把这个问题和下面的函数联系起来
$$ u(z) = \mathbb{E}_z[f(B_\tau)] , \qquad z \in U , $$ {#eq:ctm-kakutani}
即 $f$ 在路径离开 $U$ 之处的值 [@kakutani1944] 的均值。由 @ex:ctm-ball，因为 $U$ 位于某个圆盘内，我们有 $\mathbb{E}_z[\tau] < \infty$。

一个解必须是 $u$。让 $v$ 解狄利克雷问题。当 $n$ 很大时，令 $\tau_n$ 为距离 $B$ 到 $\partial U$ 不超过 $\frac1n$ 的首次时间。在 $U$ 中距离较大的点附近，$v$ 与一个具有紧支集的 $C^2$ 函数一致，因此 @thm:ctm-dynkin 给出 $v(z) = \mathbb{E}_z[v(B_{\tau_n})]$。$\tau_n$ 随时间增加到时间 $S \le \tau$，且满足 $B_S \in \partial U$，因此 $S = \tau$。由于 $v$ 在 $\bar U$ 上有界且连续，其极限为 $v(z) = \mathbb{E}_z[f(B_\tau)] = u(z)$。这给出了唯一性的第二个证明（@cor:harm-uniqueness）。对于单位圆盘，解存在（@thm:harm-dirichlet-disc）。因此从开始 $re^{i\theta}$ 起，退出点 $e^{it}$ 的密度为 $\frac{1}{2\pi} P_r(\theta - t)$，由泊松核 $P_r$ 给出（@def:harm-poisson-kernel）。

*函数 $u$ 在 $U$ 上总是调和的。* 它有界且可测。设 $\bar D(z, r) \subseteq U$，令 $\sigma$ 为首次到达圆周的时刻。在 $\sigma$ 处用强马尔可夫性，得 $u(z) = \mathbb{E}_z[u(B_\sigma)]$。$B_\sigma$ 的分布是圆周上的均匀分布，因为绕 $z$ 的旋转不改变路径的分布（@prop:bmc-rotation）。因此 $u$ 在所有这些圆上满足 @eq:harm-mean。对半径取平均，$u(z)$ 也是 $u$ 在圆盘上的均值。两个半径相同、圆心接近的圆盘只相差一小块面积，所以 $u$ 连续。由 @thm:harm-mean-value-converse，它是调和的。

*边界值可能不成立。* 设 $U = \{0 < \lvert z \rvert < 1\}$，在单位圆上取 $f(0) = 1$ 和 $f = 0$。由 @prop:ctm-recurrence，路径几乎必然从不访问 $0$。所以 $u = 0$ 在 $U$ 上成立，而 $u(z)$ 不趋于 $f(0)$。由第一部分，这个狄利克雷问题无解。称点 $\zeta \in \partial U$ 处边界值成立，如果从 $\zeta$ 出发的路径几乎必然在任意小的时刻 $t > 0$ 离开 $U$。这样的点称为正则点。此时当 $z \to \zeta$ 在 $U$ 中时，$u(z) \to f(\zeta)$。我们不在这里证明这一点，也不证明：若该点是 $U$ 外一个小三角形的顶点，则它是正则点。这两点都见 Mörters 与 Peres 的书的第 8.1 节 [@morters2010]。

这个联系是双向的。如果对圆盘 $D$，$v$ 在 $\bar D$ 附近调和，$\sigma$ 为退出时间，则 $v(B_{\sigma \wedge t})$ 由 @thm:ctm-dynkin 是鞅。如果 $v$ 在开集上连续，且对该开集中所有闭圆盘都成立，则 $v$ 具有平均值性质，因而调和。所以在开集上，沿布朗路径直到离开每个圆盘都是鞅的连续函数，正是调和函数。N5 中的最大值原理说，均值不超过最大值。
