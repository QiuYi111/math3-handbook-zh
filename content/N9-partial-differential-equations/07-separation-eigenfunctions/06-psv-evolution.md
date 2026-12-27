---
title: 任意有界开集上的热传导与波动现象
---

设$U$有界、开且非空，且具有@thm:psv-eigenfunctions中的$\lambda_k$和$\varphi_k$。我们把$U$放入冰中：$u_t = \Delta u$在$U$中，对$t > 0$成立，并在$\partial U$上有$u = 0$，初始为$g \in L^2(U)$。各项乘积为$e^{-\lambda_k t} \varphi_k(x)$，级数为
$$ u(x, t) = \sum_{k=1}^\infty c_k \, e^{-\lambda_k t} \varphi_k(x) , \qquad c_k = \langle g, \varphi_k \rangle . $$ {#eq:psv-heat-series}
我们需要对$\varphi_k$在$U$内的导数进行估计。步骤$U \times \mathbb{R}$提供了这个估计。

::: lemma lem:psv-interior (内部估计) {lean="none: Mathlib has no interior elliptic regularity for weak eigenfunctions"}
设$K \subset U$为紧集，$0 < \varepsilon < \mathrm{dist}(K, \partial U)$，并设$\partial^\alpha$为对$x$的导数。存在常数$C$，使得对每个有限和$f = \sum b_k \varphi_k$
$$ \max_K |\partial^\alpha f| \le C \Big( \sum b_k^2 \, e^{2\varepsilon\sqrt{\lambda_k}} \Big)^{1/2} . $$
:::

::: proof
函数$h(x, s) = \sum b_k e^{\sqrt{\lambda_k} s} \varphi_k(x)$在$U \times \mathbb{R}$内调和，且$h(x, 0) = f(x)$。设$\rho_\varepsilon$是$\mathbb{R}^{n+1}$上的径向磨光核，它在半径为$\varepsilon$的球外等于$0$。当$x$接近$K$时，有$f(x) = \int h(y, s) \rho_\varepsilon(x - y, -s) \, dy \, ds$，由@eq:plp-mollified可得。导数$\partial^\alpha$作用于$\rho_\varepsilon$。由柯西-施瓦茨不等式，$|\partial^\alpha f(x)|^2$至多为常数乘以$\int_{-\varepsilon}^{\varepsilon} \int_U h^2 \, dy \, ds$。内层积分是$\sum b_k^2 e^{2\sqrt{\lambda_k} s} \le \sum b_k^2 e^{2\varepsilon\sqrt{\lambda_k}}$。
:::

::: proposition prop:psv-heat-general (有界开集上的热传导) {lean="none: needs the Dirichlet eigenfunctions of a bounded open set, which Mathlib does not have"}
设 $g \in L^2(U)$。

1. 级数@eq:psv-heat-series及其所有逐项求导级数在$U \times (0, \infty)$的紧子集上一致收敛。因此，$u$在那里属于$C^\infty$类，且$u_t = \Delta u$。
2. 对每个$t > 0$，函数$u(\cdot, t)$属于$V(U)$，且$D(u, u) \le \frac{\lVert g \rVert^2}{2et}$。当$t \to 0$时，$u(\cdot, t) \to g$在$L^2(U)$中。
3. $\lVert u(\cdot, t) \rVert \le e^{-\lambda_1 t} \lVert g \rVert$ 对所有 $t > 0$。
4. 设$v \in C^2(U \times (0, \infty))$满足$v_t = \Delta v$，对$t > 0$有$v(\cdot, t) \in V(U)$，且当$t \to 0$时$v(\cdot, t) \to g$在$L^2(U)$中成立。设$D(v(\cdot, t), v(\cdot, t))$在$(0, \infty)$的紧子集上有界。则$v = u$。
:::

零边界值按$V(U)$的意义理解，初始值按$L^2(U)$的意义理解。对于粗糙的集合或含有跳跃的数据，我们无法要求更多。

::: proof
*第1部分*。含有$N < k \le M$的项的导数$\partial_t^j \partial^\alpha$是$b_k = c_k (-\lambda_k)^j e^{-\lambda_k t}$的有限和的$\partial^\alpha$。对于$t \ge \tau > 0$，该引理在$K$上给它一个界：
$$ C \Big( \sum_{k > N} c_k^2 \, \lambda_k^{2j} e^{-2\lambda_k \tau + 2\varepsilon\sqrt{\lambda_k}} \Big)^{1/2} . $$
$c_k^2$之后的因子是有界的，因为$\lambda_k \to \infty$且$\sum c_k^2 < \infty$。因此当$N \to \infty$时，该界趋于$0$，且允许逐项求导。

*第2和第3部分*。我们有$\lambda e^{-2\lambda t} \le \frac{1}{2et}$，对所有$\lambda > 0$成立。因此$\sum \lambda_k c_k^2 e^{-2\lambda_k t} \le \frac{1}{2et} \sum c_k^2$，且@thm:psv-eigenfunctions的第3部分适用。接下来，$\lVert u(\cdot, t) - g \rVert^2 = \sum c_k^2 (1 - e^{-\lambda_k t})^2$。每一项趋于$0$，且不超过$c_k^2$，所以和趋于$0$。最后，$\sum c_k^2 e^{-2\lambda_k t} \le e^{-2\lambda_1 t} \sum c_k^2$。

*第4部分*。设$a_k(t) = \langle v(\cdot, t), \varphi_k \rangle$。对于$U$上且在$0 < t_1 < t_2$中的测试函数$\psi$，我们可以在积分号下求导，因为$\psi$在紧集外等于$0$。由@eq:psv-gradient，我们得到
$$ \langle v(\cdot, t_2), \psi \rangle - \langle v(\cdot, t_1), \psi \rangle = \int_{t_1}^{t_2} \int_U v \, \Delta\psi \, dx \, dt = -\int_{t_1}^{t_2} D(v(\cdot, t), \psi) \, dt . $$
令$\psi$在$V(U)$中趋于$\varphi_k$。则$D(v(\cdot, t), \psi)$趋于$D(v(\cdot, t), \varphi_k) = \lambda_k a_k(t)$，对$t_1 \le t \le t_2$一致成立，因为$D(v, v)$在那里有界。因此$a_k(t_2) - a_k(t_1) = -\lambda_k \int_{t_1}^{t_2} a_k \, dt$，且$a_k(t) = a_k(0^+) e^{-\lambda_k t}$。当$t \to 0$时，有$a_k(t) \to \langle g, \varphi_k \rangle = c_k$。因此$v$和$u$对每个$t$有相同的系数。
:::

## 无限维线性系统

$\mathbb{R}^N$中的线性系统$c' = Ac$有解$e^{tA} c(0)$，在特征向量基下它分解为$c_k' = -\lambda_k c_k$。热方程也是同样，只是有无穷多个坐标。$u(\cdot, t)$在基$\varphi_1, \varphi_2, \dots$下的坐标为$c_k(t) = c_k e^{-\lambda_k t}$。因此写作
$$ u(\cdot, t) = e^{t\Delta} g , \qquad e^{t\Delta} \varphi_k = e^{-\lambda_k t} \varphi_k , \qquad e^{(s+t)\Delta} = e^{s\Delta} e^{t\Delta} \quad (s, t \ge 0) . $$ {#eq:psv-semigroup}
有一点是新的。数值$-\lambda_k$没有下界，因此$e^{t\Delta}$仅在$t \ge 0$时是有界的算子。热量无法逆向流动。

当$t$大时，第一项占优势。如果$U$连通且$c_1 \ne 0$，则$e^{\lambda_1 t} u(\cdot, t) \to c_1 \varphi_1$在$L^2(U)$中成立，无论初始值如何。因此$\lambda_1$是$U$冷却的速率。

波动也以同样的方式工作。设$c = 1$，$g \in V(U)$和$h \in L^2(U)$，系数为$a_k$和$b_k$。级数$u = \sum \big( a_k \cos \sqrt{\lambda_k} t + \frac{b_k}{\sqrt{\lambda_k}} \sin \sqrt{\lambda_k} t \big) \varphi_k$在$V(U)$中收敛，其逐项求导级数在$t$中收敛到$L^2(U)$，对每个$t$成立。每个坐标满足$a'' = -\lambda_k a$。能量
$$ \tfrac12 \lVert u_t \rVert^2 + \tfrac12 D(u, u) = \tfrac12 \sum_{k=1}^\infty ( \lambda_k a_k^2 + b_k^2 ) $$
不依赖于$t$。因此波不衰减，且$u$通常不会比它的数据更光滑。

::: check chk:psv-evolution
1. @eq:psv-heat-series中的哪一项给出$\langle g, \varphi_1 \rangle = 0$的衰减率？
2. @prop:psv-heat-general的第3部分是精确的吗？
3. 为什么第1部分的证明对$t = 0$不成立？
:::
