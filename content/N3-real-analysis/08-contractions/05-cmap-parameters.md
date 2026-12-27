---
title: 对数据的依赖
---

方程的数据很少能精确知道，所以一个有用的存在性定理还应说明：数据的小变化只会使解发生小变化。对压缩映射，这一点几乎可以直接从后验界得到。

::: proposition prop:cmap-parameter (依赖参数的不动点)
设$X$为非空完备度量空间，设$P$为度量空间，且设$f \colon X \times P \to X$。设$0 \le L < 1$，并假设：

1. 对所有$x, y \in X$和$\mu \in P$，$d(f(x, \mu), f(y, \mu)) \le L \, d(x, y)$；
2. 对每一个$x \in X$，映射$\mu \mapsto f(x, \mu)$是连续的。

对于每一个$\mu \in P$，设$p(\mu)$为$f(\cdot, \mu)$的不动点。则
$$ d(p(\mu), p(\nu)) \le \frac{d \big( f(p(\nu), \mu), f(p(\nu), \nu) \big)}{1 - L} , $$ {#eq:cmap-parameter}
并且映射$\mu \mapsto p(\mu)$是连续的。如果$d(f(x, \mu), f(x, \nu)) \le M \, d(\mu, \nu)$对所有$x$成立，则$p$是一个利普希茨映射，利普希茨常数为$M/(1 - L)$。
:::

::: proof
固定点$p(\mu)$由@thm:cmap-banach存在。将@eq:cmap-distance-bound应用于点$x = p(\nu)$处的压缩映射$f(\cdot, \mu)$。由于$p(\nu) = f(p(\nu), \nu)$，距离$d(x, f(x, \mu))$是@eq:cmap-parameter的分子。因为$\mu \to \nu$，该分子依条件2趋近于$0$，所以$p(\mu) \to p(\nu)$。最后的结论由@eq:cmap-parameter得出。
:::

::: lean prop:cmap-parameter
:::

没有一个适用于所有参数的常数$L$时，不动点会跳跃。在$[0, 1]$上，映射$x \mapsto \mu x$在$0 \le \mu < 1$时的不动点是$0$，而$\mu = 1$时每个点都是不动点。

## 初值与右端函数

对于初值问题，数据包括初始值和右端函数。设$f$和$g$在$[a, b] \times \mathbb{R}^n$上连续，且设$f$满足 Lipschitz 条件@eq:cmap-lipschitz，常数为$L$。设$y$满足$y' = f(t, y)$，$y(a) = y_0$，且设$z$满足$z' = g(t, z)$，$z(a) = z_0$。

加权范数和@prop:cmap-parameter同时比较$y$与$z$。函数$f$的皮卡算子以初值$y_0$为起点，在$\lVert \cdot \rVert_{2L}$下是收缩的，收缩常数为$\tfrac12$。它使$z$在最大范数下最多移动$|y_0 - z_0| + (b - a) \varepsilon$，其中$\varepsilon = \max |f - g|$。因此@eq:cmap-distance-bound得出$\lVert y - z \rVert_{2L} \le 2 \big( |y_0 - z_0| + (b - a) \varepsilon \big)$。N1型格罗沃尔不等式给出更紧的界，其中$e^{L(t - a)}$替代了$2 e^{2L(t - a)}$。

::: theorem thm:cmap-dependence (数据对的连续依赖性)
设$f$、$g$、$y$和$z$如上所述，对所有$(t, x)$有$|f(t, x) - g(t, x)| \le \varepsilon$。则
$$ |y(t) - z(t)| \le \big( |y_0 - z_0| + \varepsilon (t - a) \big) e^{L(t - a)} \qquad (a \le t \le b) . $$
:::

::: proof
固定 $c \in (a, b]$，并令 $u(t) = |y(t) - z(t)|$。由 @eq:cmap-ivp-integral 对 $y$ 及对 $z$，
$$ y(t) - z(t) = y_0 - z_0 + \int_a^t \big( f(s, y(s)) - f(s, z(s)) \big) \, ds + \int_a^t \big( f(s, z(s)) - g(s, z(s)) \big) \, ds . $$
第一个被积函数的大小至多为$L u(s)$，第二个被积函数的大小至多为$\varepsilon$。因此对于$a \le t \le c$，
$$ u(t) \le |y_0 - z_0| + \varepsilon (c - a) + L \int_a^t u(s) \, ds . $$
函数$u$连续且$u \ge 0$，因此由@thm:gronwall得：对$a \le t \le c$，有$u(t) \le \big( |y_0 - z_0| + \varepsilon (c - a) \big) e^{L(t - a)}$。取$t = c$。
:::

这个界是精确的。对于$y' = y$，满足$y(0) = 1$和$z(0) = 1 + \delta$的解分别是$e^t$和$(1 + \delta) e^t$，两者之差为$\delta e^t$。这正是$L = 1$和$\varepsilon = 0$时的界。初始值的误差最多可能放大到$e^{L(t - a)}$倍，且没有任何计算方法能避免这种增长。

该定理也控制方程中的一个参数。设$f(t, y, \mu)$在$[a, b] \times \mathbb{R}^n \times P$上连续，其中$P$是参数的紧度量空间，且在$y$中有同一个利普希茨常数$L$。在紧集上，$f$是一致连续的，结合$g = f(\cdot, \cdot, \nu)$使用该定理可知，解连续依赖于$\mu$（@exr:cmap-ode-dependence）。求解决关于参数的导数，需要$f$可导。格罗沃尔正是为这个问题证明了他的不等式[@gronwall1919]，N4对此进行了讨论。

::: check chk:cmap-parameters
1. 设$p(\mu)$为$x \mapsto \tfrac12 \cos x + \mu$在$\mathbb{R}$上的不动点。证明$|p(\mu) - p(\nu)| \le 2 |\mu - \nu|$。
2. 比较$y' = \sin y$满足$y(0) = 0$和满足$y(0) = 10^{-3}$的两个解在$[0, 5]$上的差，并估计其界。
3. 为什么@prop:cmap-parameter在$f(x, \mu) = \mu x$上、取$P = [0, 1]$时，对$[0, 1]$不成立？
:::
