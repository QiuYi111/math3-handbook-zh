---
title: 测地线与最短曲线
---

直线段是连接其两端点的最短曲线。在曲面上，测地线起着这样的作用，但只在局部成立：大圆的长弧是测地线，却不是最短曲线。本节证明这一命题的两个部分。在正规邻域中，径向测地线比任何具有相同端点的其他曲线都短；以恒定速度走出的最短曲线是测地线。

我们允许曲线有角点。若曲线$\boldsymbol{\alpha} \colon [a, b] \to S$连续，且存在点$a = t_0 < t_1 < \dots < t_k = b$，使得$\boldsymbol{\alpha}$在每个$[t_{i-1}, t_i]$上光滑，则称它是分段光滑的。它的长度是各段长度之和，如@def:ffm-length所示。

## 曲面上的距离

::: definition def:geo-distance (内蕴距离)
设$S$是连通曲面。$S$上两点之间的**内蕴距离**$d(\mathbf{p}, \mathbf{q})$，是从$\mathbf{p}$到$\mathbf{q}$的$S$上所有分段光滑曲线长度的下确界。
:::

::: lean def:geo-distance
:::

$S$上的每条曲线都是空间中的曲线，因此$d(\mathbf{p}, \mathbf{q}) \ge \lVert \mathbf{p} - \mathbf{q} \rVert$。距离只依赖于第一基本形式，所以局部等距不会增大距离，等距则保持距离不变。下确界未必能达到。在去掉原点的平面上，点$(-1, 0)$与点$(1, 0)$的距离为$2$，且该曲面上连接它们的最短曲线长于$2$。

::: theorem thm:geo-locally-shortest (径向测地线是最短曲线)
设$V$是$\mathbf{p}$的半径为$\varepsilon$的规范邻域，并设$\mathbf{q} = \exp_{\mathbf{p}}(\mathbf{w})$，其中$0 < \lVert \mathbf{w} \rVert = r < \varepsilon$。从$\mathbf{p}$到$\mathbf{q}$的径向测地线$\boldsymbol{\gamma}(t) = \exp_{\mathbf{p}}(t\mathbf{w}/r)$（$0 \le t \le r$）长度为$r$。$S$上从$\mathbf{p}$到$\mathbf{q}$的每条分段光滑曲线长度至少为$r$。若长度为$r$，则该曲线沿$\boldsymbol{\gamma}$行进，其参数是$\boldsymbol{\gamma}$的参数的单调函数。特别地，$d(\mathbf{p}, \mathbf{q}) = r$。
:::

::: proof
在$V$上令$\rho(\mathbf{y}) = \lVert \exp_{\mathbf{p}}^{-1}(\mathbf{y}) \rVert$。它在$V$上连续，在$V \setminus \{\mathbf{p}\}$上光滑，且在每张测地极坐标卡中，它是坐标$\rho$。设$\boldsymbol{\alpha} \colon [a, b] \to S$分段光滑，满足$\boldsymbol{\alpha}(a) = \mathbf{p}$和$\boldsymbol{\alpha}(b) = \mathbf{q}$。

先设$\boldsymbol{\alpha}$位于$V$中。设$a_0$是满足$\boldsymbol{\alpha}(a_0) = \mathbf{p}$的最后时刻。在$(a_0, b]$上，点$\boldsymbol{\alpha}(t)$位于某张极坐标卡的像中，并且在每一段上$\boldsymbol{\alpha}' = \rho'\,\mathbf{x}_\rho + \theta'\,\mathbf{x}_\theta$，其中$\rho' = (\rho \circ \boldsymbol{\alpha})'$。由@thm:geo-gauss-lemma，向量$\mathbf{x}_\rho$与$\mathbf{x}_\theta$正交，且$\lVert \mathbf{x}_\rho \rVert = 1$，因此
$$ \lVert \boldsymbol{\alpha}' \rVert = \sqrt{\rho'^2 + G\,\theta'^2} \ge \lvert \rho' \rvert \ge \rho' . $$ {#eq:geo-radial-bound}
对$a_0 < c < b$，$\boldsymbol{\alpha}$在$[c, b]$上的长度至少为$\int_c^b \rho'\,dt = r - \rho(\boldsymbol{\alpha}(c))$。当$c \to a_0$时，$\rho(\boldsymbol{\alpha}(c)) \to 0$，所以$\boldsymbol{\alpha}$的长度至少为$r$。

若长度为$r$，则所有不等式都取等号。曲线在$[a, a_0]$上的长度为$0$，因此在那里它停在$\mathbf{p}$处。在$(a_0, b]$上，$\theta' = 0$，因为$G > 0$，且$\rho' \ge 0$。所以$\theta$是常数，曲线沿一条径向测地线向外行进，其中$\rho$递增；这条测地线必定终止于$\mathbf{q}$。

现在让$\boldsymbol{\alpha}$离开$V$，并设$r < r' < \varepsilon$。集合$\exp_{\mathbf{p}}(\overline{B}_{r'}(\mathbf{0}))$是紧集，因此它在$S$中是闭集，且包含开集$\exp_{\mathbf{p}}(B_{r'}(\mathbf{0}))$。设$t_1$是满足$\boldsymbol{\alpha}(t_1) \notin \exp_{\mathbf{p}}(B_{r'}(\mathbf{0}))$的第一个时刻。则$\boldsymbol{\alpha}(t_1)$位于半径为$r'$的测地圆上，并且由第一种情形，$\boldsymbol{\alpha}$在$[a, t_1]$上的部分长度至少为$r' > r$。
:::

一条测地线是连接其上任意两个足够接近的点的最短曲线。在球面上，每一个$\varepsilon \le \pi$都构成一个正常邻域，因此距离为$r < \pi$的两个点之间的大圆短弧是它们之间唯一的最短曲线（参数可不同）。@exr:geo-sphere-shortest以另一种方式证明了这一点。

## 第一变分

为证明逆命题，我们对曲线进行变形，并计算其长度如何变化。设$\boldsymbol{\alpha} \colon [a, b] \to S$为分段光滑，每段$[t_{i-1}, t_i]$上光滑，满足$\boldsymbol{\alpha}(a) = \mathbf{p}$和$\boldsymbol{\alpha}(b) = \mathbf{q}$。曲线$\boldsymbol{\alpha}$的变分是指一个连续映射$\mathbf{H} \colon [a, b] \times (-\delta, \delta) \to S$，在每段$[t_{i-1}, t_i] \times (-\delta, \delta)$上光滑，且满足$\mathbf{H}(t, 0) = \boldsymbol{\alpha}(t)$、$\mathbf{H}(a, s) = \mathbf{p}$和$\mathbf{H}(b, s) = \mathbf{q}$。其变分场为$\mathbf{W}(t) = \mathbf{H}_s(t, 0)$，是沿曲线$\boldsymbol{\alpha}$的分段光滑切向量场，满足$\mathbf{W}(a) = \mathbf{W}(b) = \mathbf{0}$。设$L(s)$为曲线$t \mapsto \mathbf{H}(t, s)$的长度。在拐点$t_i$处，我们记速度的跃变量为$\Delta\boldsymbol{\alpha}'(t_i) = \boldsymbol{\alpha}'(t_i^+) - \boldsymbol{\alpha}'(t_i^-)$。

::: definition def:geo-energy (曲线的能量)
分段光滑曲线$\boldsymbol{\alpha} \colon [a, b] \to S$的**能量**是
$$ \mathcal{E}(\boldsymbol{\alpha}) = \frac12 \int_a^b \lVert \boldsymbol{\alpha}'(t) \rVert^2\,dt . $$ {#eq:geo-energy}
:::

::: lean def:geo-energy
:::

由柯西-施瓦茨不等式，$L(\boldsymbol{\alpha})^2 \le 2(b - a)\,\mathcal{E}(\boldsymbol{\alpha})$成立，当且仅当速度为常数时取等（@exr:geo-energy-length）。能量不同于长度，它依赖于参数，且其被积函数不含根号。我们在练习中用到它。这里我们计算长度本身的第一变分。

::: theorem thm:geo-first-variation (长度的一阶变分)
设$\boldsymbol{\alpha}$在每一段上具有常速$c > 0$，设$\mathbf{H}$为端点固定且变分场为$\mathbf{W}$的变分。则$L$在$0$处可导，且
$$ L'(0) = -\frac{1}{c} \Big( \int_a^b \Big\langle \frac{D\boldsymbol{\alpha}'}{dt}, \mathbf{W} \Big\rangle\,dt + \sum_{i=1}^{k-1} \big\langle \mathbf{W}(t_i), \Delta\boldsymbol{\alpha}'(t_i) \big\rangle \Big) . $$ {#eq:geo-first-variation}
这个公式是**长度的一阶变分**。
:::

::: proof
在每个矩形$[t_{i-1}, t_i] \times (-\delta, \delta)$上，映射$\mathbf{H}$是光滑的，且$\lVert \mathbf{H}_t(t, 0) \rVert = c > 0$。由紧致性可知，当$\lvert s \rvert$很小时，$\mathbf{H}_t \ne \mathbf{0}$成立，因此$\lVert \mathbf{H}_t \rVert$在那里是光滑的，可以在积分号下求导。由于$\mathbf{H}_{ts} = \mathbf{H}_{st}$，且$\mathbf{H}_t$是切向量，
$$ \frac{\partial}{\partial s} \lVert \mathbf{H}_t \rVert = \frac{\langle \mathbf{H}_{st}, \mathbf{H}_t \rangle}{\lVert \mathbf{H}_t \rVert} = \frac{1}{\lVert \mathbf{H}_t \rVert} \Big\langle \frac{D\mathbf{H}_s}{\partial t}, \mathbf{H}_t \Big\rangle , $$
其中$D/\partial t$是沿曲线$s = \text{const}$的协变导数。在$s = 0$处，它等于$\frac1c \langle D\mathbf{W}/dt, \boldsymbol{\alpha}' \rangle$，由@eq:geo-covariant-rules可得。
$$ \Big\langle \frac{D\mathbf{W}}{dt}, \boldsymbol{\alpha}' \Big\rangle = \frac{d}{dt} \langle \mathbf{W}, \boldsymbol{\alpha}' \rangle - \Big\langle \mathbf{W}, \frac{D\boldsymbol{\alpha}'}{dt} \Big\rangle . $$
分段积分并相加。第一项得到$\sum_{i=1}^{k} \big( \langle \mathbf{W}(t_i), \boldsymbol{\alpha}'(t_i^-) \rangle - \langle \mathbf{W}(t_{i-1}), \boldsymbol{\alpha}'(t_{i-1}^+) \rangle \big)$。由于$\mathbf{W}(t_0) = \mathbf{W}(t_k) = \mathbf{0}$，此和为$-\sum_{i=1}^{k-1} \langle \mathbf{W}(t_i), \Delta\boldsymbol{\alpha}'(t_i) \rangle$。
:::

每一个切向场都是一个变分场。设$\mathbf{W}$是沿$\boldsymbol{\alpha}$的分段光滑切向场，具有$\mathbf{W}(a) = \mathbf{W}(b) = \mathbf{0}$，并定义
$$ \mathbf{H}(t, s) = \exp_{\boldsymbol{\alpha}(t)}\big(s\,\mathbf{W}(t)\big) . $$ {#eq:geo-variation-exp}
紧集$\boldsymbol{\alpha}([a, b])$被@thm:geo-existence第3部分中的有限个集合$V$覆盖，因此存在一个$\delta > 0$，使得$\mathbf{H}$在每个矩形上都有定义且光滑。它具有$\mathbf{H}(t, 0) = \boldsymbol{\alpha}(t)$，固定端点，并由@thm:geo-exp-diffeo所决定$\mathbf{H}_s(t, 0) = \mathbf{W}(t)$。

::: proposition prop:geo-shortest-is-geodesic (最短的曲线是测地线。)
设$\boldsymbol{\alpha} \colon [a, b] \to S$是一段从$\mathbf{p}$到$\mathbf{q}$、速度恒定的分段光滑曲线，其长度为$d(\mathbf{p}, \mathbf{q})$。则$\boldsymbol{\alpha}$是光滑的，并且是一条测地线。
:::

::: proof
若$\mathbf{p} = \mathbf{q}$，则$\boldsymbol{\alpha}$的长度为$0$且为常数。否则速度$c$为正。对于每一条固定端点的变分，$L(s) \ge d(\mathbf{p}, \mathbf{q}) = L(0)$，因此$L$在$0$处取得最小值，且$L'(0) = 0$。

设$f \colon [a, b] \to \mathbb{R}$在每段$(t_{i-1}, t_i)$上光滑、正值，并在每点$t_i$处为零，例如$f(t) = \prod_i (t - t_i)^2$。取变分@eq:geo-variation-exp，其中$\mathbf{W} = f\,D\boldsymbol{\alpha}'/dt$。其场在所有$t_i$处消失，且@eq:geo-first-variation得出$\int_a^b f\,\lVert D\boldsymbol{\alpha}'/dt \rVert^2\,dt = 0$。因此$D\boldsymbol{\alpha}'/dt = \mathbf{0}$在每一段上成立，且每一段都是测地线。

现在固定一个角点$t_j$。设$\mathbf{P}$是沿$\boldsymbol{\alpha}$在$t_j$附近的平行场，满足$\mathbf{P}(t_j) = \Delta\boldsymbol{\alpha}'(t_j)$；设$g$是光滑函数，满足$g(t_j) = 1$，且在$t_j$附近的一个小开区间外为零，该区间内不含其他$t_i$。取$\mathbf{W} = g\,\mathbf{P}$时，由第一步，@eq:geo-first-variation中的积分为$0$，而求和为$\lVert \Delta\boldsymbol{\alpha}'(t_j) \rVert^2$。因此$\boldsymbol{\alpha}'$在$t_j$处没有跳跃。在$t_j$处相接的两段都是测地线，且在$t_j$处有相同的点和速度，所以由@thm:geo-existence可知，它们是同一条测地线的两部分。
:::

等速条件不需付出任何代价：长度最短的曲线可以用弧长重新参数化，这不会改变其长度。所以每条最短曲线都沿着测地线走。最短曲线不一定存在，平面去掉一个点的例子说明了这一点；也不一定唯一，球面上两个对径点的例子说明了这一点。G8中的霍普夫-林诺定理给出了存在性的一个条件：如果每条测地线都能定义在整个$t$上，那么任意两点之间都由一条最短的测地线相连。

::: check chk:geo-shortest
1. 在单位球面上，$d(\mathbf{p}, -\mathbf{p})$是什么？有多少条最短曲线连接$\mathbf{p}$和$-\mathbf{p}$？
2. 平面曲线在$1$处的速度为$[0, 1]$，在$2$处的速度为$[1, 2]$。计算其长度和能量，并比较$L^2$与$2(b - a)\mathcal{E}$。
3. 为什么@thm:geo-first-variation需要变分的两端固定？
:::
