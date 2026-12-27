---
title: 黎曼流形上的积分
---

半径为$r$的球在球坐标图中有诱导度量$g = r^2 \, d\varphi^2 + r^2 \sin^2\varphi \, d\theta^2$。一个小的坐标矩形两边长分别为$r \, d\varphi$和$r \sin\varphi \, d\theta$，互相垂直，因此其面积为$r^2 \sin\varphi \, d\varphi \, d\theta$，且$\sqrt{\det g} = r^2 \sin\varphi$。在定向黎曼流形上，这个因子给出一个体积形式，用它我们可以积分函数、测量体积，并证明无需坐标的散度定理。

## 黎曼体积形式

::: definition def:stk-riemannian-volume (黎曼体积形式) {lean="none: this library has orientations and volume forms, but not the Riemannian volume form"}
设$(M, g)$为$n \ge 1$维定向黎曼流形（@def:tlie-riemannian-metric）。它的**黎曼体积形式**$dV_g$是$n$形式，在每个切空间的每个正定向正交基上取$dV_g(e_1, \dots, e_n) = 1$。$M$的体积是$\operatorname{Vol}(M) = \int_M dV_g$，紧支集函数$f$的积分是$\int_M f \, dV_g$。
:::

该形式存在且唯一。两个正定向正交基相差一个行列式为$1$的正交矩阵，因此在一个基上的值$1$决定了在所有基上的值。在正向坐标图中，设$\partial_i = \sum_j A_{ji} e_j$，其中$(e_j)$是正定向正交基。则$g_{ij} = (A^{\mathsf T} A)_{ij}$，所以$\det(g_{ij}) = (\det A)^2$，且$dV_g(\partial_1, \dots, \partial_n) = \det A > 0$。因此
$$ dV_g = \sqrt{\det(g_{ij})} \, dx^1 \wedge \dots \wedge dx^n , $$ {#eq:stk-volume-chart}
这是光滑的。对于$\mathbb{R}^3$中带诱导度量的定向曲面，$dV_g$即为@lem:stk-dictionary的面积形式$dA$。半径为$r$的球面面积为$\int_0^{2\pi}\!\int_0^\pi r^2 \sin\varphi \, d\varphi \, d\theta = 4\pi r^2$，环面的面积为$4\pi^2 R r$，由@prop:stk-torus-area给出。

::: example ex:stk-so3-volume (旋转群的体积)
给$SO(3)$赋予由$\mathbb{R}^9$诱导的@ex:tlie-so3-metric双不变度量，其中$\langle A, B \rangle = \operatorname{tr}(A^{\mathsf T} B)$。由@prop:smf-so3-ball，绕轴$w/|w|$旋转角$t = |w|$的旋转$\exp(\hat w)$给出开球$|w| < \pi$上的坐标图，它遗漏了转角为$\pi$的旋转，这部分是$2$维集合。在此坐标图中，@eq:stk-volume-chart的密度为
$$ \sqrt{\det g} = 2\sqrt{2} \cdot \frac{2(1 - \cos t)}{t^2} . $$
在$w = 0$处为$2\sqrt{2}$，因为$\hat e_1, \hat e_2, \hat e_3$是$\mathbb{R}^9$中长度为$\sqrt{2}$的正交向量。因子$2(1 - \cos t)/t^2$来自$\exp$的微分，这里不予推导。我们改用数值方法验证：程序`SO3Density`由旋转的导数计算$\sqrt{\det g}$，与公式一致到$10^{-8}$。在$w$的球坐标中，由@lem:stk-null-sets得，
$$ \operatorname{Vol}(SO(3)) = 2\sqrt{2} \int_0^\pi \frac{2(1 - \cos t)}{t^2} \, 4\pi t^2 \, dt = 2\sqrt{2} \cdot 4\pi \cdot 2\pi = 16\sqrt{2} \, \pi^2 \approx 223.3 . $$
对于度量$\frac{1}{2} \operatorname{tr}(A^{\mathsf T} B)$，其中$\hat e_1, \hat e_2, \hat e_3$为正交归一基，体积为$8\pi^2$。
:::

## 散度与拉普拉斯算子

在$\mathbb{R}^n$中，散度衡量了流动如何改变体积：$\mathcal{L}_X \mathrm{vol} = (\operatorname{div} X) \, \mathrm{vol}$（@prop:dfm-divergence-free）。在黎曼流形上，我们以此作为定义。

::: definition def:stk-divergence (散度与拉普拉斯–贝尔特拉米算子) {lean="none: the definition uses the Lie derivative, which this library has not defined yet"}
设$(M, g)$为定向黎曼流形，$X$为$M$上的向量场。$X$的**黎曼流形上的散度**是函数$\operatorname{div} X$，满足
$$ \mathcal{L}_X dV_g = (\operatorname{div} X) \, dV_g . $$ {#eq:stk-divergence}
**拉普拉斯-贝尔特拉米算子**将一个函数$f$映射到$\Delta f = \operatorname{div}(\operatorname{grad} f)$。
:::

由嘉当公式（@thm:dfm-cartan），$\mathcal{L}_X dV_g = d(i_X dV_g) + i_X(d \, dV_g) = d(i_X dV_g)$，因为$d \, dV_g$是$n$维流形上的$(n + 1)$形式。在满足$\sqrt{g} = \sqrt{\det(g_{ij})}$的坐标图中，@eq:dfm-interior-covectors给出$i_X dV_g = \sum_i (-1)^{i-1} \sqrt{g} X^i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n$，再取$d$得到
$$ \operatorname{div} X = \frac{1}{\sqrt{g}} \sum_{i} \frac{\partial (\sqrt{g} X^i)}{\partial x^i} , \qquad \Delta f = \frac{1}{\sqrt{g}} \sum_{i, j} \frac{\partial}{\partial x^i} \Big( \sqrt{g} \, g^{ij} \frac{\partial f}{\partial x^j} \Big) . $$ {#eq:stk-divergence-chart}
在$\mathbb{R}^n$上，它们分别是N2中的散度和拉普拉斯算子。这些公式不依赖定向，因此散度和$\Delta$在每个黎曼流形上都有定义。

::: theorem thm:stk-divergence (黎曼流形上的散度定理) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
设$(M, g)$为带边界的紧致定向黎曼流形。设$\partial M$具有诱导度量、边界定向及向外单位法向量$N$。对定义在$M$上的每个向量场$X$，
$$ \int_M (\operatorname{div} X) \, dV_g = \int_{\partial M} \langle X, N \rangle \, dV_{\partial M} . $$ {#eq:stk-divergence-theorem}
:::

::: proof
由@eq:stk-divergence及嘉当公式$(\operatorname{div} X) \, dV_g = d(i_X dV_g)$，斯托克斯定理给出$\int_M (\operatorname{div} X) \, dV_g = \int_{\partial M} \iota^*(i_X dV_g)$。在$p \in \partial M$处写出$X = \langle X, N \rangle N + T$，其中$T$与$\partial M$相切。在$n - 1$上，$T_p\partial M$的向量$i_T dV_g$为$0$，因为$n$维空间中的$n - 1$个向量必线性相关。对$T_p\partial M$的一个正向标准正交基$(e_1, \dots, e_{n-1})$，$(N, e_1, \dots, e_{n-1})$是$T_pM$的正向标准正交基，所以$(i_N dV_g)(e_1, \dots, e_{n-1}) = 1$。因此$\iota^*(i_X dV_g) = \langle X, N \rangle \, dV_{\partial M}$。
:::

::: example ex:stk-cap (球面的球冠)
设$Y = \operatorname{grad} z = e_3 - z p$在$S^2$上（@eq:tlie-gradient-height）。由@eq:dfm-gradient-lie，$\mathcal{L}_Y \omega = -2z \, \omega$，所以$\operatorname{div} Y = -2z$，且$\Delta z = -2z$。设$D$为球冠$z \ge c$，其中$-1 < c < 1$。由阿基米德，高度$z$与$z + dz$之间的面积是$2\pi \, dz$，所以
$$ \int_D (\operatorname{div} Y) \, dA = \int_c^1 (-2z) \, 2\pi \, dz = -2\pi(1 - c^2) . $$
边界圆$z = c$的长度为$2\pi\sqrt{1 - c^2}$。球冠的外法向量$N$沿经线指向南，而$Y$指向北，长度为$\sqrt{1 - c^2}$，所以$\langle Y, N \rangle = -\sqrt{1 - c^2}$。通量为$-2\pi(1 - c^2)$，正如@thm:stk-divergence所述。@fig:stk-divergence画出了场和球冠。
:::

::: figure fig:stk-divergence {fig=g4-stk-divergence width=1.0}
$S^2$的一个球冠上的散度定理。(a) 球面上的场$\operatorname{grad} z$，它从南极流向北极，球冠$z \ge 0.3$用阴影标出，并画出了它的边界圆。(b) 沿一条经线的函数$\operatorname{div} Y = -2z$，以$z$为横轴。(c) @eq:stk-divergence-theorem的两边作为$c$的函数：$-2z$在球冠上的积分画成曲线，通过其边缘的通量画成点，两者都在$-2\pi(1 - c^2)$上。
:::

场通过帽缘流入，并在那里被压缩，因为其中$z > 0$处的散度为负。在整个球面上，该球面无边界，故$\int_{S^2} (-2z) \, dA = 0$，符合定理要求。

## 格林恒等式

::: proposition prop:stk-green-identities (格林恒等式) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
设$(M, g)$为带边界的紧致定向黎曼流形，$\partial M$上的向外单位法向量为$N$，并设$f$和$h$为光滑函数。则
$$ \int_M \big( f \, \Delta h + \langle \operatorname{grad} f, \operatorname{grad} h \rangle \big) \, dV_g = \int_{\partial M} f \, \langle \operatorname{grad} h, N \rangle \, dV_{\partial M} , $$ {#eq:stk-green-first}
$$ \int_M (f \, \Delta h - h \, \Delta f) \, dV_g = \int_{\partial M} \big( f \, \langle \operatorname{grad} h, N \rangle - h \, \langle \operatorname{grad} f, N \rangle \big) \, dV_{\partial M} . $$
如果$\partial M$为空，那么$\int_M \Delta f \, dV_g = 0$和$\int_M f \, \Delta f \, dV_g = -\int_M |\operatorname{grad} f|^2 \, dV_g$。
:::

::: proof
对向量场$X$，$d$的乘积法则给出$d(f \, i_X dV_g) = df \wedge i_X dV_g + f \, d(i_X dV_g)$。由于$df \wedge dV_g = 0$，$i_X$的反导子法则给出$df \wedge i_X dV_g = (Xf) \, dV_g$。因此$\operatorname{div}(fX) = Xf + f \operatorname{div} X$。取$X = \operatorname{grad} h$和$Xf = \langle \operatorname{grad} f, \operatorname{grad} h \rangle$，由@thm:stk-divergence得到第一个恒等式。交换$f$与$h$并相减，得到第二个。当$\partial M$为空时，在第一个恒等式中取$f = 1$，则$h = f$。
:::

在无边的紧致连通流形上，满足$\Delta f = 0$的函数由最后一个恒等式得$\operatorname{grad} f = 0$，因而是常数。在$S^2$上，$\Delta z = -2z$给出$\int_{S^2} z \, dA = 0$和$\int_{S^2} |\operatorname{grad} z|^2 \, dA = 2 \int_{S^2} z^2 \, dA$（@exr:stk-green-sphere）。黎曼流形上的拉普拉斯算子及其特征值是G8的内容。

::: check chk:stk-riemannian
1. 求$g = du^2 + \cosh^2 u \, dv^2$在$\mathbb{R}^2$上的度量所对应的$dV_g$。
2. 用@eq:stk-divergence-chart计算单位球面上$f(\varphi, \theta) = \cos\varphi$的$\Delta f$，并与@ex:stk-cap比较。
3. 在无边的紧致定向$M$上，证明对每个向量场$X$都有$\int_M \operatorname{div} X \, dV_g = 0$。
:::
