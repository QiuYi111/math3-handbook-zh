---
title: 时间倒流
---

你发现一个物体，它处处温度为$0$，而它的表面始终保持为$0$。一小时前它可能是热的吗？热流的过去并不连续依赖于现在（@ex:pht-backward）。现在的微小误差在当时会变成很大的误差。但这里问的是唯一性，答案是好的一面。

::: definition def:pne-backward (时间倒向唯一性)
如果演化问题在$[0, T]$上的两个解在时刻$T$相等，它们就在所有时间$0 \le t \le T$都相等，那么该问题具有**时间倒向唯一性**。
:::

::: lean def:pne-backward
:::

::: theorem thm:pne-backward (热方程的时间倒向唯一性) {lean="none: needs the log-convexity of the L2 norm along the heat flow on a bounded domain with the Green identity, which Mathlib does not have"}
设$U$有界且边界光滑，设$T > 0$，并设$u_1$和$u_2$在$\bar U \times [0, T]$上属于$C^2$类。设$\partial_t u_1 - \Delta u_1 = \partial_t u_2 - \Delta u_2$在$U \times [0, T]$中，且在$\partial U \times [0, T]$上$u_1 = u_2$。若在$t = T$时$u_1 = u_2$，则在$\bar U \times [0, T]$上$u_1 = u_2$。
:::

::: proof
思路：对差值$w = u_1 - u_2$，令$y(t) = \int_U w(x, t)^2 \, dx$。我们证明在$y > 0$处$\log y$是凸函数。凸函数不可能在有限时间内降到$-\infty$。

*第 1 步：两个导数。* 在$U$中有$w_t = \Delta w$，并且对所有$t$，在$\partial U$上$w = 0$，因此在$\partial U$上也有$w_t = 0$。由@eq:pne-heat-energy，
$$ y' = 2 \int_U w \, \Delta w \, dx = -2 \int_U |\nabla w|^2 \, dx . $$ {#eq:pne-first-derivative}
函数$w$在$\bar U \times [0, T]$上属于$C^2$类，因此最后一个积分有连续导数，由@eq:pne-by-ut得
$$ y'' = 4 \int_U w_t \, \Delta w \, dx = 4 \int_U (\Delta w)^2 \, dx . $$ {#eq:pne-second-derivative}

*第 2 步：凸性。* 由$y'$的第一种形式和柯西—施瓦茨不等式，
$$ (y')^2 = 4 \Big( \int_U w \, \Delta w \, dx \Big)^2 \le 4 \int_U w^2 \, dx \int_U (\Delta w)^2 \, dx = y \, y'' . $$ {#eq:pne-log-convex}
所以在每个使$y > 0$的区间上，函数$L = \log y$满足$L'' = \frac{y y'' - (y')^2}{y^2} \ge 0$。

*第 3 步：第一个零点。* 假设对某个$t_1 \in [0, T)$有$y(t_1) > 0$。函数$y$在$[t_1, T]$中的零点集是闭集，且包含$T$。设$t_2 > t_1$是其中最小的。在$[t_1, t_2)$上$y > 0$，所以$L$在这是凸的，且位于它在$t_1$处的切线之上：
$$ \log y(t) \ge \log y(t_1) + \frac{y'(t_1)}{y(t_1)} (t - t_1) , \qquad t_1 \le t < t_2 . $$ {#eq:pne-tangent}
当$t \to t_2$时，右边有有限极限。但$y(t) \to y(t_2) = 0$，所以左边趋于$-\infty$。这矛盾。所以$y = 0$在$[0, T]$上成立，从而$w = 0$。
:::

证明用到了边界上的$\partial_\nu w$和$U$中的$\nabla w_t$，这就是为什么要假设函数$C^2$类，一直到$\partial U$和$t = 0$。如果只在$t > 0$上给出该类，且在$t = 0$处连续，就对$[\varepsilon, T]$应用这个定理。

切线@eq:pne-tangent给出的结论比唯一性更多。由@eq:pne-first-derivative，它在$t_1 = 0$处的斜率为$-2Q$，其中$Q = D(w) / \lVert w \rVert^2$是初始数据的雷利商。所以热流衰减得不会比$e^{-Qt}$更快：
$$ e^{-Qt} \, \lVert w(\cdot, 0) \rVert \le \lVert w(\cdot, t) \rVert \le e^{-\lambda_1 t} \, \lVert w(\cdot, 0) \rVert . $$ {#eq:pne-two-sided}
由于$L' = -2 D(w)/\lVert w \rVert^2$增大，雷利商随时间减小（@fig:pne-log-convex）。

::: figure fig:pne-log-convex {fig=n9-pne-log-convex width=0.8}
$(0, 1)$上热方程的三个解的$\lVert u(\cdot, t) \rVert$的对数，端点处取值为$0$。每个初始条件的范数都是$1$：$\sqrt2 \sin \pi x$、$\sqrt2 \sin 3\pi x$，以及混合情形$\sqrt2 \, (0.1 \sin \pi x + \sqrt{0.99} \sin 3\pi x)$。各条直线的斜率为$-\pi^2$和$-9\pi^2$。
:::

凸性还把$L$放在从$t = 0$到$t = T$的弦之下，即
$$ \lVert w(\cdot, t) \rVert \le \lVert w(\cdot, 0) \rVert^{1 - t/T} \, \lVert w(\cdot, T) \rVert^{t/T} . $$ {#eq:pne-interpolation}
假设已知一个界$\lVert w(\cdot, 0) \rVert \le M$，并以误差$\lVert w(\cdot, T) \rVert \le \delta$测量当前状态。那么在时刻$t > 0$的过去状态，只能确定到$M^{1 - t/T} \delta^{t/T}$以内。它随$\delta$趋于$0$，但对小的$t$很慢，到$t = 0$时就没有信息了。所以只要我们大致知道物体过去可能有多热，反问题在弱意义下就是稳定的。这不与@ex:pht-backward矛盾：一个现在很小、当时却很大的短波会突破界$M$。

::: check chk:pne-backward
1. 设$w = e^{-\pi^2 t} \sin \pi x$在$(0, 1)$上。计算$y$、$y'$和$y''$，并验证@eq:pne-log-convex。
2. 把$u_1 = u_2$换成$\partial_\nu u_1 = \partial_\nu u_2$后，在$\partial U$上的证明还成立吗？
3. 设$M = 1$、$T = 1$和$\delta = 10^{-6}$。在$t = \frac12$和$t = \frac{1}{10}$处，过去的情况了解得多清楚？
:::
