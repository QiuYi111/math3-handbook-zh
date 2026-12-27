---
title: 用球计数
---

一个集合 $T$ 在度量空间中的 $\varepsilon$ 网，是指其半径为 $\varepsilon$ 的开球覆盖 $T$ 的集合。该集合的点可能位于 $T$ 之外（N3, @def:cpt-epsilon-net）。在本章中，我们关注位于 $T$ 内部的网，并对其点的数量进行计数。

::: definition def:rmn-covering (覆盖数与填充数) {lean="none: Mathlib's Metric.coveringNumber and Metric.packingNumber use closed balls"}
设$T$是度量空间中带有距离$d$的非空子集，且设$\varepsilon > 0$。

1. **覆盖数** $N(T, d, \varepsilon)$是$T$中点的最少个数，使得$T$中的每一个点到其中某个点的距离都小于$\varepsilon$。
2. **填充数** $P(T, d, \varepsilon)$是$T$中有限点集大小的上确界，要求其中任意两点间的距离至少为$\varepsilon$。

每个数若无有限上界，则称为$\infty$。若为欧几里得距离，则省略$d$。
:::

::: proposition prop:rmn-packing (覆盖与打包) {lean="none: Mathlib has it for closed balls, as Metric.coveringNumber_le_packingNumber"}
对每个$\varepsilon > 0$
$$ P(T, d, 2 \varepsilon) \le N(T, d, \varepsilon) \le P(T, d, \varepsilon) . $$ {#eq:rmn-packing}
:::

对于第一个不等式，网中的一个球至多包含一个点，这些点之间的距离至少为 $2 \varepsilon$。对于第二个不等式，距离至少为 $\varepsilon$ 且不能再添加任何点的集合是一个网。@exr:rmn-packing 要求给出详细说明。在 Mathlib 中，网的球是闭球，填充集中的点之间的距离大于 $\varepsilon$ [@mathlib2026]。做这两项修改后，@eq:rmn-packing 仍然成立。

在$\mathbb{R}^n$中，体积给出了这两个数的界。@fig:rmn-net说明了上界的原因：填充点周围存在半径为其一半的互不相交的球。

::: figure fig:rmn-net {fig=p8-rmn-net width=0.85 panels=2}
单位圆盘中一组 $12$ 个点，两两距离至少为 $\varepsilon = 0.5$，且不能再添加任何点。(a) 这些点周围半径为 $\varepsilon$ 的圆盘覆盖单位圆盘，单位圆盘用粗线画出。(b) 半径为 $\varepsilon/2$ 的圆盘互不相交，且位于半径为 $1 + \varepsilon/2$ 的圆盘内，后者用虚线画出。
:::

::: proposition prop:rmn-volume (球与球面的网) {lean="none: a tie would need a proof from MeasureTheory.Measure.addHaar_ball"}
设$B$为$\mathbb{R}^n$中的闭单位球，且$\varepsilon > 0$。

1. 对于每一个非空$T \subseteq B$，同样地对于$T = B$和$T = S^{n-1}$，
$$ N(T, \varepsilon) \le P(T, \varepsilon) \le \Big( 1 + \frac2\varepsilon \Big)^n . $$ {#eq:rmn-volume}
2. $N(B, \varepsilon) \ge \varepsilon^{-n}$.
:::

::: proof
设$v$为$B$的体积，因此半径为$r$的球的体积为$r^n v$。设$x_1, \ldots, x_k \in T$中的点两两距离至少为$\varepsilon$。以这些点为中心、半径为$\varepsilon/2$的开球互不相交，且位于以$0$为中心、半径为$1 + \varepsilon/2$的球内。所以$k (\varepsilon/2)^n v \le (1 + \varepsilon/2)^n v$，这是第一部分。若$k$个半径为$\varepsilon$的球覆盖了$B$，则$k \varepsilon^n v \ge v$，这是第二部分。
:::

对球来说，这两个界相差因子$(2 + \varepsilon)^n$。@fig:rmn-volume展示了$n = 2$时的情形。

::: figure fig:rmn-volume {fig=p8-rmn-volume width=0.72}
@prop:rmn-volume对单位圆盘的界：$(1 + 2/\varepsilon)^2$为上界，$\varepsilon^{-2}$为下界。点是贪心选取的距离至少为$\varepsilon$的集合的大小。两轴均为对数刻度。
:::

所以当$\varepsilon \le \frac12$时，$\log N(B, \varepsilon)$的阶为$n \log(1/\varepsilon)$。当$\varepsilon = \frac14$时，球面有一个至多含$9^n$个点的网，这个网足以应对整章内容。

同样的计数也适用于立方体 $\{-1, 1\}^n$，或 $\{0, 1\}^n$，其中使用汉明距离 $d_H$，即两个点不同的位置个数。半径为 $r$ 的闭球包含 $V(n, r) = \sum_{j \le r} \binom nj$ 个点。

::: example ex:rmn-cube (十个符号)
设 $n = 10$，并找出两两距离至少为 $3$ 的点。以这组点为中心、半径为 $2$ 的闭球覆盖整个立方体，所以 $P(\{-1, 1\}^{10}, d_H, 3) \ge 1{,}024/V(10, 2) = 1{,}024/56 > 18$。半径为 $1$ 的球互不相交，所以点数至多为 $1{,}024/V(10, 1) = 1{,}024/11 < 94$。点数介于 $19$ 与 $93$ 之间。
:::

下界由吉尔伯特得出 [@gilbert1952]。@exr:rmn-cube找到了指数级多的点，这些点之间的距离至少为 $n/4$。

::: check chk:rmn-covering
1. 求一组$T$个$k$点，其所有距离均为$1$的集合的$N(T, d, \varepsilon)$和$P(T, d, \varepsilon)$。区分$\varepsilon \le 1$与$\varepsilon > 1$。
2. @prop:rmn-volume允许 $S^{99}$ 的网的$\varepsilon = \frac14$点数是多少？把该数写成$10$的幂。
3. $N(T, \varepsilon) \le N(B, \varepsilon)$对每个$T \subseteq B$都成立吗？试一下一条直径的两个端点。
:::
