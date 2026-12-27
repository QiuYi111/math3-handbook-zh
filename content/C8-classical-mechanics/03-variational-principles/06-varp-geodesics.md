---
title: 自由运动与测地线
---

一个在表面上滑动的点，若所受的力仅有表面的支撑力，则其作用为$\int \frac12\lvert v \rvert^2 \, dt$。本节说明它遵循长度的驻曲线。然后通过度量的变换引入势能[@arnold1989, §45]。

## 自由运动

设$(Q, g)$为一个黎曼流形。自由运动是自然系统的具有$U = 0$的运动，即为$L = \frac12\lvert v \rvert_g^2$。在局部坐标系中，拉格朗日方程为$\sum_j \frac{d}{dt}\big(g_{ij}\,(q^j)'\big) = \frac12\sum_{j,k} \partial_i g_{jk}\,(q^j)'(q^k)'$。对导数进行运算，并乘以逆矩阵$(g^{ij})$：
$$ (q^k)'' + \sum_{i,j} \Gamma^k_{ij}\,(q^i)'(q^j)' = 0 , \qquad \Gamma^k_{ij} = \frac12\sum_l g^{kl} \big( \partial_i g_{jl} + \partial_j g_{il} - \partial_l g_{ij} \big) . $$ {#eq:varp-geodesic-equation}

@eq:tlie-length的长度$L_g(\gamma) = \int \lvert\gamma'\rvert_g \, dt$具有拉格朗日量$\lvert v \rvert_g$，在$v \ne 0$处光滑。因此我们可以问，一条正则曲线在@def:varp-action的变分下对长度是否驻定。长度不依赖于参数，而作用量依赖于参数。

::: proposition prop:varp-free-motion (自由运动是测地线运动) {lean="none: Mathlib has no geodesics of a Riemannian metric"}
设$\gamma \colon [a, b] \to Q$为光滑的。

1. 如果$\gamma$是自由运动，那么它的速度$\lvert\gamma'\rvert_g$是恒定的。
2. 如果$\gamma$具有恒定速度$c > 0$，那么它是自由运动当且仅当它对长度是驻定的。
3. 一条正则曲线对长度驻定，当且仅当它按恒定速度走过时成为自由运动。
:::

::: proof
*第一部分.* 能量$\frac12\lvert\gamma'\rvert_g^2$由@prop:varp-beltrami可知是常数，这在每张坐标图中都成立，因而在整个$[a, b]$上成立。

*第二部分.* 设$\gamma_s$为端点固定的变分问题。对于小的$\lvert s \rvert$，速度$B(s, t) = \lvert\gamma_s'(t)\rvert_g$为正，因此$B$是光滑的。在$s = 0$处有$B = c$，所以$\partial_s(\frac12 B^2) = c \, \partial_s B$。对$[a, b]$积分。作用量在$s = 0$处的导数是$c$乘以长度的导数。因此二者相等当且仅当$0$，而@thm:varp-hamilton-principle得出结论。

*第三部分.* 设$\sigma = \gamma \circ \varphi$具有恒定速度，其中$\varphi$是光滑的，且满足$\varphi' > 0$。若$\gamma_s$是$\gamma$的一个变分，则$\gamma_s \circ \varphi$是具有相同长度的$\sigma$之一。因此，$\gamma$在长度上为驻值当且仅当$\sigma$为驻值。利用第2部分。
:::

第2部分的曲线称为测地线。常数曲线也是一种自由运动。方程 @eq:varp-geodesic-equation 称为测地线方程。

::: example ex:varp-great-circles (大圆)
设$Q$为$\mathbb{R}^3$中的单位球面，配备诱导度量（@prop:tlie-induced-metric）。曲线$\mathbf{x}(t)$在球面上的变分具有一个切于球面的向量场$\mathbf{h}(t)$，因此$\mathbf{h} \cdot \mathbf{x} = 0$。分部积分得
$$ \delta S = \int_a^b \mathbf{x}' \cdot \mathbf{h}' \, dt = -\int_a^b \mathbf{x}'' \cdot \mathbf{h} \, dt . $$
设$\mathbf{p}$和$\mathbf{w}$为正交单位向量，且$c > 0$。曲线$\mathbf{x} = \cos(ct)\,\mathbf{p} + \sin(ct)\,\mathbf{w}$满足$\mathbf{x}'' = -c^2\mathbf{x}$，因此$\delta S = 0$。它是$\mathbf{p}$与$\mathbf{w}$所在平面内大圆上的自由运动。在$t = 0$处，它的位置是$\mathbf{p}$，速度是$c\mathbf{w}$。运动由初始状态唯一确定。所以，以恒定速度运动的大圆，都是非静止的自由运动。@fig:varp-great-circles展示了其中三条。长度大于$\pi$的大圆弧是驻定的，但它不是其两端点之间的最短路径。
:::

::: figure fig:varp-great-circles {fig=c8-varp-great-circles width=0.6}
单位球面上从同一点出发、速度相同的三个自由运动，是用经纬度坐标由@eq:varp-geodesic-equation计算得到的。这些点表示等间隔时刻的位置。每个运动都始终位于一个过球心的平面内。
:::

## 雅可比度量

现在设$L = \frac12\lvert v \rvert_g^2 - U$是定义在$Q$上的自然系统。能量$E$的运动具有$\frac12\lvert v \rvert_g^2 = E - U \ge 0$，因此它保持在区域$U \le E$内。

::: definition def:varp-jacobi-metric (雅可比度量)
设$E$为数，$Q_E = \{p \in Q : U(p) < E\}$为$Q$的开子集。能量$E$的**雅可比度量**是定义在$Q_E$上的黎曼度量：
$$ g_E = 2(E - U)\,g . $$ {#eq:varp-jacobi-metric}
:::

::: lean def:varp-jacobi-metric
:::

::: theorem thm:varp-jacobi-metric (同一能量的运动是测地线) {lean="none: Mathlib has no geodesics of a Riemannian metric"}
设$\gamma \colon [a, b] \to Q_E$是一条光滑曲线，且对所有$t$都有$\frac12\lvert\gamma'(t)\rvert_g^2 + U(\gamma(t)) = E$。则$\gamma$是自然系统的运动，当且仅当$\gamma$使雅可比度量$g_E$的长度取驻值。
:::

证明见@exr:varp-jacobi-metric。它比较了$\sqrt{2(E - U)}$和$\lvert\gamma'\rvert_g$：二者沿$\gamma$相等，但沿其变分不相等。当$U = 0$时，度量$g_E$是$g$的常数倍，该定理由@prop:varp-free-motion第2部分给出。该定理把力学问题分成两部分。$g_E$的几何给出轨道，$dt = \lvert d\gamma\rvert_g/\sqrt{2(E - U)}$再给出时间。@fig:varp-jacobi展示了同一能量下的四种运动。

::: figure fig:varp-jacobi {fig=c8-varp-jacobi width=0.6}
具有能量$E = 1$的运动，在势阱$U = \frac12(x^2 + 2y^2)$中从同一点沿四个方向出发。它们都留在椭圆内满足$U \le 1$的区域内。雅可比度量定义在这个区域上。当运动触及椭圆时，它就静止并转向。
:::

::: pitfall pit:varp-jacobi-boundary (度量在运动停止处结束)
度量$g_E$需要沿整条曲线满足$U < E$。在$U = E$处，速度为$0$，$g_E$等于$0$，不再是度量。摆动的单摆在其两个转折点（@eq:nwtn-pendulum）会到达这样的位置。对于单摆，该定理只在转折点之间的各段（@fig:varp-jacobi）上成立。
:::

::: example ex:varp-jacobi-kepler (运行轨道能量下的开普勒问题)
设$m = k = 1$、$U = -1/r$、$E = -0.28$，与第1章的运行轨道相同。雅可比度量为$g_E = 2(1/r - 0.28)(dx^2 + dy^2)$，定义在去心圆盘$0 < r < 1/0.28 = 3.571429$上。运行轨道满足$r \le 18/7 = 2.571429$，因此始终在其内部。它在一个周期内的$g_E$长度为$\int \lvert\mathbf{x}'\rvert^2 \, dt$，是动能积分的两倍。由@exr:nwtn-virial可知，动能的平均值为$-E$。周期为$14.993321$，由此得到
$$ 0.56 \cdot 14.993321 = 8.396260 = 2\pi\sqrt a , \qquad a = \tfrac{25}{14} . $$
该值仅取决于$a$。所有能量为$E$的椭圆都是$g_E$的闭测地线，且长度相同。
:::

::: check chk:varp-geodesics
1. 写出平面自由运动的极坐标方程，其中$g = dr^2 + r^2 d\theta^2$。哪些$\Gamma^k_{ij}$不等于$0$？
2. 在$\mathbb{R}^3$中求圆柱面$x^2 + y^2 = 1$上的自由运动。有多少条测地线连接$(1, 0, 0)$到$(1, 0, 1)$？
3. 取$y$向下，在半平面$y > 0$上设$U = -gy$、$E = 0$，质量为单位质量。把雅可比度量与以下降时间为长度的度量进行比较。
:::
