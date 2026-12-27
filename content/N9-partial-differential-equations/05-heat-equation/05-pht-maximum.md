---
title: 最大原理
---

## 最大值在何处取到

一块板的形状是$U$。在边界上和初始时刻，其温度至多为$M$，且没有热源。内部某点的温度会超过$M$吗？不会：在内部的最热点处，$\Delta u \le 0$，因此该点的温度不会升高。要使这一结论精确，我们需要明确在空间和时间中哪些边界部分给出了数据。

::: definition def:pht-cylinder (时空柱体)
设$U \subset \mathbb{R}^n$为开的有界集，并设$T > 0$。$U$上的**时空柱体**是集合$U_T = U \times (0, T]$。其闭包为$\overline U \times [0, T]$。
:::

::: lean def:pht-cylinder
:::

::: definition def:pht-parabolic-boundary (抛物线边界)
$U_T$的**抛物型边界**是
$$ \Gamma_T = \overline{U_T} \setminus U_T = \big( \overline U \times \{0\} \big) \cup \big( \partial U \times [0, T] \big) . $$ {#eq:pht-parabolic-boundary}
:::

::: lean def:pht-parabolic-boundary
:::

顶部$U \times \{T\}$属于$U_T$：在最后一个时刻，方程仍然成立（@fig:pht-boundary）。

::: figure fig:pht-boundary {fig=n9-pht-boundary width=0.7}
区间$U = (0, 1)$上的时空柱体$U_T$，其中$T = 1$。抛物型边界$\Gamma_T$是粗线：底部和两侧。开口的顶部（虚线）属于$U_T$。在柱体内部$u_t = 0$的最大值点$P$处，【?】；在顶部$u_t \ge 0$的最大值点$Q$处，【?】。
:::

::: theorem thm:pht-maximum (弱最大值原理) {lean="none: Mathlib has no weak maximum principle for the heat equation on a cylinder"}
设$U$为有界且开集，设$u$在$\overline{U_T}$上连续。假设$u_t$、$u_{x_i}$和$u_{x_i x_j}$在$U_T$上存在且连续，其中$u_t$在上端$t = T$处为左导数。若$u_t \le \Delta u$在$U_T$上成立，则
$$ \max_{\overline{U_T}} u = \max_{\Gamma_T} u . $$ {#eq:pht-maximum}
若$u_t \ge \Delta u$，则把最大值换成最小值，结论也成立。
:::

::: proof
两个最大值都存在，因为$\overline{U_T}$和$\Gamma_T$是紧集。思路：对$u$作微小改动，使不等式严格成立；考察最大值点，然后撤销这一改动。

设$\varepsilon > 0$，并令$v(x, t) = u(x, t) - \varepsilon t$。则在$U_T$上有$v_t - \Delta v = u_t - \Delta u - \varepsilon < 0$。假设$v$在$\overline{U_T}$上的最大值在点$(x_0, t_0) \in U_T$处取得。函数$v(\cdot, t_0)$在开集$U$上的最大值在$x_0$处取得，因此对每个$v_{x_i x_i}(x_0, t_0) \le 0$，有$\Delta v(x_0, t_0) \le 0$。当$t < t_0$时，有$v(x_0, t) \le v(x_0, t_0)$，所以左差商为$\ge 0$，且$v_t(x_0, t_0) \ge 0$。综上，在该点$v_t - \Delta v \ge 0$，矛盾。

所以$v$在$\Gamma_T$上取得最大值。在$\overline{U_T}$上得到$u \le v + \varepsilon T \le \max_{\Gamma_T} v + \varepsilon T \le \max_{\Gamma_T} u + \varepsilon T$。令$\varepsilon \to 0$。这给出$\le$在@eq:pht-maximum上成立，而$\ge$是显然的。对于最小值，用$-u$。
:::

::: corollary cor:pht-uniqueness-bounded (有界集上的唯一性与稳定性) {lean="none: needs the weak maximum principle for the heat equation, which Mathlib does not have"}
设$u_1, u_2$具有@thm:pht-maximum的正则性。假设$\partial_t u_i = \Delta u_i + f_i$在$U_T$上成立，且$u_i = g_i$在$\Gamma_T$上成立，满足$|f_1 - f_2| \le F$。

1. $\displaystyle \max_{\overline{U_T}} |u_1 - u_2| \le \max_{\Gamma_T} |g_1 - g_2| + T F$.
2. 如果$f_1 = f_2$和$g_1 = g_2$，那么$u_1 = u_2$。
3. 如果$f_1 \le f_2$和$g_1 \le g_2$，那么$u_1 \le u_2$。
:::

::: proof
令$w = u_1 - u_2$，则$w_t - \Delta w = f_1 - f_2$。函数$w - Ft$满足$(w - Ft)_t - \Delta (w - Ft) \le 0$。由定理$w - Ft \le \max_{\Gamma_T} (w - Ft) \le \max_{\Gamma_T} |g_1 - g_2|$，得$w \le \max_{\Gamma_T} |g_1 - g_2| + TF$。对$-w$也有同样结论，由此得到第1部分。第2部分是$F = 0$且数据相等的情形。在第3部分，$\Gamma_T$上有$w_t \le \Delta w$和$w \le 0$，所以处处有$w \le 0$。
:::

一般$U$上解的存在性需要其他工具，第7章会介绍这些工具。由第3部分，我们可以把未知解与一个已知解作比较。

::: example ex:pht-rod (两端保持冷却的杆)
一根长为 1 的杆（即$0 < x < 1$），初始分布为$g$，满足$0 \le g \le M$和$g(0) = g(1) = 0$，两端温度始终为$0$。它冷却得多快？函数
$$ w(x, t) = \sqrt2 \, M e^{-\pi^2 t/4} \cos\Big( \frac\pi2 \Big( x - \frac12 \Big) \Big) $$
求解 $w_t = w_{xx}$。在 $[0, 1]$ 中，角度最多为 $\frac\pi4$，因此余弦至少为 $\frac{1}{\sqrt2}$。所以 $w \ge M \ge g$ 在 $t = 0$ 处，且 $w \ge 0$ 在两端。由第3部分可知，$0 \le u \le w \le \sqrt2 \, M e^{-\pi^2 t/4}$ 对每个解 $u$ 成立。对于 $M = 1$，杆在任何地方都比 $0.01$ 冷，当 $t \ge 2.01$ 时，我们无需求解方程。

真实速率更优。起点$\sin \pi x$给出$e^{-\pi^2 t} \sin \pi x$，其中指数$\pi^2$替代了$\frac{\pi^2}{4}$。较慢的比较函数是以两端取得正值为代价。
:::

## 强形式

强形式指出，当$\Gamma_T$在内部也取到最大值时。我们不加证明地陈述这一点。证明见[@evans2010, 第2.3节]，其中包含@exr:pht-mean-value的平均值性质。

*强最大值原理.* 设$U$为有界、开且连通的区域，设$u$如@thm:pht-maximum所述，且$u_t = \Delta u$在$U_T$上成立。若$u$在其定义域$\overline{U_T}$内最大值在点$(x_0, t_0) \in U_T$处取得，则$u$在$\overline U \times [0, t_0]$上为常数。

具有内部最大值的调和函数是常数（@thm:plp-strong-maximum）。这里$u$仅在时间$t_0$之前为常数，因为边缘处的温度可能稍后下降。路易斯·尼伦伯格于1953年证明了该命题对一大类抛物型方程成立[@nirenberg1953]。

::: check chk:pht-maximum
1. 函数$u(x, t) = 1 - x^2 - 2t$解$u_t = u_{xx}$。求其在$[-1, 1] \times [0, 1]$上的最大值和最小值，以及这些极值取到的$\Gamma_T$点。
2. 假设$u$在$\overline{U_T}$上连续，但$u_t = \Delta u$仅对$0 < t < T$成立。@eq:pht-maximum仍然成立吗？
3. 设$u_t = u_{xx} + 1$在$(0, 1) \times (0, T]$上，$u = 0$在$\Gamma_T$上。证明对所有$t$有$u \le \frac{x(1 - x)}{2}$。
:::
