---
title: 当唯一性不成立时
---

利普希茨条件同时给出了存在性和唯一性。这两个结论需要不同的条件。N3 中的佩亚诺定理表明，每个连续的右端项都有解；本节则说明，连续性并不能保证唯一性。然后证明奥斯古德定理，它在比利的普希茨条件更弱的条件下给出唯一性。

## 无利普希茨条件下的存在性

在 N3 中，佩亚诺定理对矩形上每个连续的 $f$ 给出了 $y' = f(t, y)$、$y(a) = y_0$ 在 $[a, a + h]$ 上的一个解，其中 $h = \min(\alpha, r/M)$ 与皮卡-林德勒夫定理中的相同（@thm:asc-peano）。其证明由阿泽拉-阿斯科利定理取欧拉折线的极限得到。对于 $[a, a + \alpha] \times \bar B(\mathbf{x}_0, r)$ 上的方程组，这个证明无需改动即可适用。这些折线的速度至多为 $M$，它们构成一族有界且等度连续的、映入 $\mathbb{R}^n$ 的映射，其中一个子列一致收敛到一个解。@thm:exu-picard-lindelof 的反射给出左侧的情形。因此，开集 $U$ 上连续的 $\mathbf{f}$ 经过 $U$ 的每一点都有一个解。

该定理并没有说明哪些折线会收敛，只说明某个子列会收敛。当有多个解时，不同的子列可以选出不同的解。

## 许多解法

::: example ex:exu-cube-root (方程 $y' = 3y^{2/3}$)
右端 $f(t, y) = 3y^{2/3} = 3 (y^2)^{1/3}$ 在 $\mathbb{R}^2$ 上连续；由 @prop:exu-c1-lipschitz，它在半平面 $y > 0$ 和 $y < 0$ 上各自局部利普希茨连续。它在 $y = 0$ 附近不是局部利普希茨的。经过点 $(0, 0)$ 的解有 $y = 0$ 和 $y = t^3$。对每个 $a \le 0 \le b$，函数
$$ y(t) = \begin{cases} (t - a)^3 & t < a , \\ 0 & a \le t \le b , \\ (t - b)^3 & t > b \end{cases} $$
在 $\mathbb{R}$ 上也是一个解：在三段中的每一段上，这个函数都满足方程；并且在 $a$ 和 $b$ 处，相邻两段在该点的值都是 $0$，导数都是 $0$。在 $a = -\infty$ 或 $b = \infty$ 时，会缺少一段，这时还会得到更多的解。因此，经过 $(0, 0)$ 的解有无穷多个，并且每个解都在整个 $\mathbb{R}$ 上成立。
:::

@fig:exu-nonunique展示了通过$(0, 0)$的解。它们填充了轴$y = 0$与三次曲线$y = t^3$之间的区域：该区域内每一个点都位于其中一条曲线上。具有坐标$(t_1, y_1)$且满足$y_1 \ne 0$的点，在$t_1$附近有唯一解，依据@thm:exu-picard-lindelof在半平面内成立。唯一性仅在解接触直线$y = 0$时失效，而在这些点上，解可以无限期地停留在该直线上而不离开。

::: figure fig:exu-nonunique {fig=n4-exu-nonunique width=0.75}
经过 $(0, 0)$ 的 $y' = 3y^{2/3}$ 的解。每个解先在坐标轴 $y = 0$ 上停留一段时间，停留区间是满足 $a \le 0 \le b$ 的 $[a, b]$，然后分别沿向右平移的三次曲线 $(t - b)^3$ 和向左平移的三次曲线 $(t - a)^3$ 离开该轴。加粗的曲线是 $y = t^3$，其中 $a = b = 0$。坐标轴与三次曲线之间的阴影区域内的每一点，都位于一条经过原点的解上。
:::

::: pitfall pit:exu-numerics-nonunique (一个程序选择一个解)
从 $y(0) = 0$ 出发，对 $y' = 3y^{2/3}$ 使用欧拉法，得到对一切 $k$ 都成立的 $y_k = 0$，因为 $f(t, 0) = 0$。龙格-库塔法的每种格式也有同样的性质。该程序只返回一个解，并不提示还有其他解存在。初始值中 $10^{-16}$ 的舍入误差会给出解 $(t + 10^{-16/3})^3$，它在开始时立即离开坐标轴。程序无法判断唯一性问题，只有对 $f$ 的分析才能做出判断。
:::

## 奥斯古德条件

利普希茨条件用距离的线性函数来界定 $\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert$。对于 $y' = 3y^{2/3}$，在 $0$ 附近的界是 $3|y - z|^{2/3}$，在距离很小时它远大于线性函数。奥斯古德找出了区分这两种情形的精确边界：它是 $1/\omega$ 在 $0$ 附近的积分所具有的性质。

::: definition def:exu-osgood-condition (奥斯古德条件)
设 $\omega \colon [0, \infty) \to [0, \infty)$ 连续且递增，满足 $\omega(0) = 0$，且对 $r > 0$ 有 $\omega(r) > 0$，并且
$$ \int_0^{1} \frac{dr}{\omega(r)} = \infty . $$ {#eq:exu-osgood-integral}
映射$\mathbf{f} \colon U \to \mathbb{R}^n$若满足**Osgood条件**，其模为$\omega$，则
$$ \lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le \omega(\lVert \mathbf{x} - \mathbf{y} \rVert) \qquad \text{for all } (t, \mathbf{x}), (t, \mathbf{y}) \in U . $$
:::

::: lean def:exu-osgood-condition
:::

利普希茨条件是情形 $\omega(r) = Lr$，此时积分为 $\int_0^1 dr/(Lr) = \infty$。在 $0 < r \le e^{-1}$ 上取 $\omega(r) = r \log(1/r)$、在 $r > e^{-1}$ 上取常值 $e^{-1}$ 延拓所得的模，也满足 @eq:exu-osgood-integral，因为 $\int_\varepsilon^{1/e} dr/(r \log(1/r)) = \log \log(1/\varepsilon)$。该例中的模 $\omega(r) = 3r^{2/3}$ 不满足：$\int_0^1 dr/(3r^{2/3}) = 1$。@fig:exu-osgood 比较了这三个积分。

::: figure fig:exu-osgood {fig=n4-exu-osgood width=0.75}
积分$G(\varepsilon) = \int_\varepsilon^{1/e} dr/\omega(r)$对$\log_{10}(1/\varepsilon)$在三个模下的值。对于$\omega(r) = r$，它呈线性增长。对于$\omega(r) = r \log(1/r)$，它按$\log \log (1/\varepsilon)$增长，增长缓慢但无界：凹曲线。对于$\omega(r) = 3r^{2/3}$，它始终低于$e^{-1/3} \approx 0.72$（虚线）。前两个模保证唯一性，第三个则不然。
:::

::: theorem thm:exu-osgood (奥斯古德唯一性定理)
设 $\mathbf{f}$ 在 $U$ 上连续，并满足以 $\omega$ 为模的 Osgood 条件。设 $\mathbf{x}$ 和 $\mathbf{y}$ 是 @eq:exu-system 在区间 $J$ 上的解，且对某个 $t_0 \in J$ 有 $\mathbf{x}(t_0) = \mathbf{y}(t_0)$。则 $\mathbf{x} = \mathbf{y}$ 在 $J$ 上成立。
:::

::: proof
设 $u(t) = \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert$。我们证明当 $t > t_0$ 时 $u = 0$ 成立；反射 $t \mapsto 2t_0 - t$ 给出另一侧，因为反射后的场满足同样的条件。假设对某个 $t_1 > t_0$ ∈ $J$ 有 $u(t_1) > 0$。则由积分方程，对 $t_0 \le t \le t_1$，
$$ u(t) \le \int_{t_0}^t \omega(u(s)) \, ds . $$
对$\varepsilon > 0$令$U_\varepsilon(t) = \varepsilon + \int_{t_0}^t \omega(u(s)) \, ds$。则$U_\varepsilon$是$C^1$类函数，满足$U_\varepsilon \ge \varepsilon > 0$，并且$u < U_\varepsilon$。由于$\omega$递增，所以$U_\varepsilon' = \omega(u) \le \omega(U_\varepsilon)$。

设 $G(r) = \int_r^1 ds/\omega(s)$，其中 $r > 0$。它是递减的$C^1$函数，满足$G' = -1/\omega$，且由@eq:exu-osgood-integral，当$r \to 0$时$G(r) \to \infty$。由链式法则，
$$ \frac{d}{dt} G(U_\varepsilon(t)) = -\frac{U_\varepsilon'(t)}{\omega(U_\varepsilon(t))} \ge -1 , $$
因此 $G(U_\varepsilon(t_1)) \ge G(\varepsilon) - (t_1 - t_0)$。又$U_\varepsilon(t_1) > u(t_1)$，且$G$递减，所以$G(u(t_1)) \ge G(U_\varepsilon(t_1)) \ge G(\varepsilon) - (t_1 - t_0)$。取$\varepsilon \to 0$：右边趋于$\infty$，而左边是一个固定数。矛盾，因此$u = 0$。
:::

这个证明就是 Gronwall 不等式的证明，只是用$\omega$代替了线性函数 $Lu$。在利普希茨情形$\omega(r) = Lr$下，函数$G$为$-\log(r)/L$，而不等式$G(U_\varepsilon(t_1)) \ge G(\varepsilon) - (t_1 - t_0)$表明$U_\varepsilon(t_1) \le \varepsilon e^{L(t_1 - t_0)}$，这正是取$C = \varepsilon$时的 Gronwall 界。

函数$f(y) = -y \log|y|$（其中$f(0) = 0$）在$0$附近不满足利普希茨条件，因为$f'(y) = -\log|y| - 1$无界。在$\delta$很小的带状区域$|y| < \delta$上，它满足以$3r\log(1/r)$为模的 Osgood 条件。因此定理对$y' = -y\log|y|$给出唯一性，而@exr:exu-log-lipschitz证明了界并求出了解。

::: check chk:exu-peano
1. 求$y' = \sqrt{|y|}$在$y(0) = 0$条件下的两个解。
2. $\omega(r) = r^2$是否满足@eq:exu-osgood-integral？哪些函数$\mathbf{f}$以这个模满足 Osgood 条件？
3. 为什么欧拉法以及$y' = 3y^{2/3}$、$y(0) = 1$的精确解没有体现出@pit:exu-numerics-nonunique的问题？
:::
