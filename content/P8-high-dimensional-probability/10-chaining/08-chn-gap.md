---
title: 积分过大时
---

熵积分也是高斯过程的下界吗？@thm:gcp-sudakov用一个尺度从下方界定上确界，而积分累加了所有尺度。对于下一组，差为无穷大。

::: proposition prop:chn-gap (积分无穷的有界过程) {lean="none: not in Mathlib"}
设$g_1, g_2, \ldots$为相互独立的标准高斯变量，并令
$$ X_k = \frac{g_k}{\sqrt{1 + \log k}} \qquad (k = 1, 2, 3, \ldots) . $$
则$\mathbb{E} \sup_k \lvert X_k \rvert \le 2.1$，但对于规范度量$d$，有$\int_0^\infty \sqrt{\log N(\mathbb{N}, d, \varepsilon)} \, d\varepsilon = \infty$。
:::

这里$X_k = \langle g, t_k \rangle$，其中$t_k = e_k/\sqrt{1 + \log k}$是希尔伯特空间中的点（@fig:chn-gap）。

::: proof
*上确界。* 标准高斯变量满足$\mathbb{P}(\lvert g_1 \rvert \ge x) \le e^{-x^2/2}$。对于$u \ge 2$，联合界给出
$$ \mathbb{P}\big( \sup_k \lvert X_k \rvert \ge u \big) \le \sum_{k=1}^\infty e^{-u^2(1 + \log k)/2} = e^{-u^2/2} \sum_{k=1}^\infty k^{-u^2/2} \le \frac{\pi^2}{6} e^{-u^2/2} . $$
这一概率在$u > 0$上的积分至多为$2 + \frac{\pi^2}{6} \int_2^\infty e^{-u^2/2} \, du < 2.1$。

*积分。* 令$a_k = 1/\sqrt{1 + \log k}$。对于$j \ne k$，有$d(j, k) = \sqrt{a_j^2 + a_k^2} > a_k$。因此对于$\varepsilon \le a_k$，点$k$不在以任何其他点为中心、半径为$\varepsilon$的球内，所以它本身必须是中心。因此$N(\mathbb{N}, d, \varepsilon)$至少等于满足$a_k \ge \varepsilon$的$k$的个数，即满足$k \le e^{\varepsilon^{-2} - 1}$的个数。对于$\varepsilon \le \frac12$，这给出$\log N(\mathbb{N}, d, \varepsilon) \ge \varepsilon^{-2} - 1 - \log 2 \ge \frac12 \varepsilon^{-2}$，而$\frac{1}{\sqrt 2 \, \varepsilon}$在$(0, \frac12)$上的积分是无穷大。
:::

这里对所有点的联合界很好用，因为它允许小方差出现大偏差。链式方法对所有满足$a_k \approx \varepsilon$的点一视同仁，并且对每个尺度都要再付一次代价。

::: figure fig:chn-gap {fig=p8-chn-gap width=1.0 panels=2}
(a) $\mathbb{R}^3$的坐标轴上的一点$t_1$、$t_2$和$t_3$。(b) 前$n$个点：熵积分（上方点）与上确界的均值（下方点）。$n$的坐标轴是对数刻度。
:::

::: example ex:chn-gap-numbers (有限个点)
对于前$n$个点，这两个数都有限，并且可以计算（@exr:chn-compute）。

| $n$ | $\mathbb{E} \max_{k \le n} X_k$ | 熵积分 |
|---|---|---|
| $10$ | $1.043$ | $1.547$ |
| $10^3$ | $1.376$ | $2.037$ |
| $10^6$ | $1.460$ | $2.360$ |

均值有界，而积分无界增长：当$a_n \le \varepsilon \le \frac12$时，界$\frac{1}{\sqrt2 \, \varepsilon}$成立，因此积分至少为$\log \log n$的阶。
:::

## $\mathbb{R}^n$中的集合

对于椭球，差距是对数的一个幂。设$\mathcal{E} = \{ x \in \mathbb{R}^n : \sum_k k \, x_k^2 \le 1 \}$，其半轴为$1/\sqrt k$。由 Cauchy–Schwarz 不等式，$\sup_{x \in \mathcal{E}} \langle g, x \rangle = \big( \sum_k g_k^2/k \big)^{1/2}$，所以
$$ w(\mathcal{E}) \le \Big( \sum_{k=1}^n \frac1k \Big)^{1/2} \le \sqrt{1 + \log n} . $$ {#eq:chn-ellipsoid}
但$\mathcal{E}$的熵积分至少为$c \log n$（@exr:chn-ellipsoid）。它至少比实际值大$c \sqrt{\log n}$倍。沿短轴方向，椭球很薄，而只用一种半径的网无法利用这一点（@fig:chn-ellipsoid）。

::: figure fig:chn-ellipsoid {fig=p8-chn-ellipsoid width=1.0 panels=2}
半轴为$1$和$1/\sqrt2$的椭圆，以及半径为$\frac12$（a）和$\frac14$（b）的网。圆与网具有相同的半径。
:::

损失从来不会大很多。

::: proposition prop:chn-two-sided (Dudley 与 Sudakov 结合) {lean="none: it rests on thm:chn-dudley and thm:gcp-sudakov"}
设$n \ge 2$，设$T \subset \mathbb{R}^n$非空且有界，并令$S = \sup_{\varepsilon > 0} \varepsilon \sqrt{\log N(T, \varepsilon)}$。存在通用常数$c, C > 0$，使得
$$ c \, S \le w(T) \le C \, S \log n . $$ {#eq:chn-two-sided}
:::

左端的不等式是@thm:gcp-sudakov。右端的不等式是@exr:chn-two-sided。

要缩小差距，网在集合较大处必须更细，在集合较薄处可以更粗。第12章正是这样做的，并得到$w(T)$，只差一个常数因子。

::: check chk:chn-gap
1. 求由两点$t_1$和$t_2$组成的集合的熵积分。
2. $X_k \to 0$是否几乎必然属于@prop:chn-gap？
3. 对于哪些@prop:gcp-width-table中的子集，$S$和$w(T)$具有相同的阶？
:::
