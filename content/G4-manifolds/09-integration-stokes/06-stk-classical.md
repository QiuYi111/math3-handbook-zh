---
title: 经典定理
---

取$S^2$的上半球面$H$，取外法向，并取绕$z$轴旋转的场$\mathbf{F} = (-y, x, 0)$。它的旋度是$(0, 0, 2)$。旋度穿过$H$的通量是$\iint_H 2 N_z \, dA$，而$N_z \, dA$是$H$在$xy$平面上的投影面积，所以通量是$2\pi$。沿赤道从上往下看逆时针行进，$\mathbf{F} \cdot d\mathbf{r} = (\sin^2 t + \cos^2 t) \, dt$，线积分也是$2\pi$。这就是N2中的斯托克斯定理，本节表明它是@thm:stk-stokes，格林定理和高斯定理也一样。

## 对照表

在$\mathbb{R}^3$的开集上，第8章把向量场$\mathbf{F}$与$1$形式$\omega_{\mathbf{F}} = F_1 \, dx + F_2 \, dy + F_3 \, dz$以及$2$形式$\Phi_{\mathbf{F}} = i_{\mathbf{F}} \, \mathrm{vol}$对应起来，并把函数$g$与$3$形式$g \, \mathrm{vol}$对应起来。这样，$d$就是梯度、旋度和散度（@prop:dfm-grad-curl-div）。这些形式的积分就是向量微积分中的积分。

::: lemma lem:stk-dictionary (线积分与通量) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
1. 对于定向紧致曲线$C$及其单位切向量$\mathbf{T}$，有$\int_C \omega_{\mathbf{F}} = \int_C \mathbf{F} \cdot \mathbf{T} \, ds$。
2. 对于定向紧致曲面$S$，其单位法向量$\mathbf{N}$确定了定向，且$\iota^*\Phi_{\mathbf{F}} = (\mathbf{F} \cdot \mathbf{N}) \, dA$，其中$dA = \iota^*(i_{\mathbf{N}} \mathrm{vol})$是面积形式。因此$\int_S \Phi_{\mathbf{F}} = \iint_S \mathbf{F} \cdot \mathbf{N} \, dA$，即通量。
:::

::: proof
1. 在正向坐标图中，$c(t)$，$c^*\omega_{\mathbf{F}} = \mathbf{F}(c) \cdot c' \, dt$，且$c' = |c'| \mathbf{T}$，其中$|c'| \, dt$是弧长。
2. 在$p \in S$处，写为$\mathbf{F} = (\mathbf{F} \cdot \mathbf{N}) \mathbf{N} + \mathbf{T}$，其中$\mathbf{T} \in T_pS$。对于$v, w \in T_pS$，$(i_{\mathbf{T}} \mathrm{vol})(v, w) = \det(\mathbf{T}, v, w) = 0$，因为平面上的三个向量线性相关。因此$\iota^*\Phi_{\mathbf{F}} = (\mathbf{F} \cdot \mathbf{N}) \, \iota^*(i_{\mathbf{N}} \mathrm{vol})$。形式$\iota^*(i_{\mathbf{N}}\mathrm{vol})$是@prop:stk-level-set-orientable的面积形式，在正向坐标图$\psi$中为$|\psi_u \times \psi_v| \, du \wedge dv$，即N2的面积微元。
:::

## 三个定理

$\mathbb{R}^n$中带光滑边界的紧致区域，是指紧集$D$，它是$\mathbb{R}^n$中带边界的$n$维流形，例如闭球、圆环或实心环面。它具有$\mathbb{R}^n$的定向，其边界是紧超曲面。@fig:stk-classical并排展示这三种情形。

::: figure fig:stk-classical {fig=g4-stk-classical width=1.0}
三维空间中的一个定理。（a）一条从$a$到$b$的曲线，其中$\int_C df = f(b) - f(a)$。（b）一个带孔的平面区域，外边界取逆时针方向，内边界取顺时针方向，用于格林定理。（c）一个立体区域，其边界取向外法向量，用于散度定理。每个子图中，边界都取@def:stk-boundary-orientation的定向。
:::

::: proposition prop:stk-green (格林定理) {lean="none: Mathlib has the divergence theorem only for rectangles and boxes"}
设$D \subseteq \mathbb{R}^2$为一个带光滑边界的紧致区域，且$P$和$Q$在$D$附近光滑。则
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dx \, dy , $$
其中$\partial D$取边界定向：每条边界曲线行进时，$D$位于其左侧。
:::

::: proof
将@thm:stk-stokes应用于$\omega = P \, dx + Q \, dy$，其中$d\omega = (Q_x - P_y) \, dx \wedge dy$。在具有向外法向量$N$的边界点处，切向量$v$为正，如果$(N, v)$逆时针转向。则$v$是$N$逆时针旋转$\pi/2$所得，它沿边界指向，且$D$位于其左侧。
:::

这是N2中针对光滑边界的@thm:green-general：外曲线取逆时针方向，内曲线取顺时针方向，如@fig:stk-boundary所示。

::: proposition prop:stk-gauss (高斯散度定理) {lean="none: Mathlib has the divergence theorem only for rectangles and boxes"}
设$D \subseteq \mathbb{R}^3$为一个带光滑边界的紧致区域，其向外单位法向量为$\mathbf{N}$，且$\mathbf{F}$在$D$附近为一个光滑向量场。则
$$ \iiint_D \operatorname{div} \mathbf{F} \, dV = \iint_{\partial D} \mathbf{F} \cdot \mathbf{N} \, dA . $$ {#eq:stk-gauss}
:::

::: proof
将@thm:stk-stokes应用于$\Phi_{\mathbf{F}}$，其中$d\Phi_{\mathbf{F}} = (\operatorname{div} \mathbf{F}) \, \mathrm{vol}$。边界定向把向外法向量放在首位，因此它是$\partial D$按$\mathbf{N}$确定的定向，而@lem:stk-dictionary使$\int_{\partial D} \Phi_{\mathbf{F}}$转化为通量。
:::

这恢复了N2中光滑边界情形下的@thm:gauss-general。带棱的区域，如立方体，是带角的流形，见@sec:stk-stokes。

::: proposition prop:stk-classical-stokes (曲面的斯托克斯定理) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
设$S \subseteq \mathbb{R}^3$为带边界的紧致定向曲面，其定向的单位法向量为$\mathbf{N}$，设$\mathbf{F}$为在$S$附近的一个光滑向量场。则
$$ \iint_S (\operatorname{curl} \mathbf{F}) \cdot \mathbf{N} \, dA = \int_{\partial S} \mathbf{F} \cdot \mathbf{T} \, ds , $$
其中$\mathbf{T}$是边界定向的单位切向量：$\mathbf{N} \times \mathbf{T}$指向$S$内部。
:::

::: proof
将@thm:stk-stokes应用于$S$上的$\iota^*\omega_{\mathbf{F}}$，其中$d\omega_{\mathbf{F}} = \Phi_{\operatorname{curl} \mathbf{F}}$，并在两边使用@lem:stk-dictionary。在$p \in \partial S$处，设$\mathbf{n}$为$S$的向外向量，且与$S$相切。若$(\mathbf{n}, \mathbf{T})$在$T_pS$中为正，即$\det(\mathbf{N}, \mathbf{n}, \mathbf{T}) > 0$，则$\mathbf{T}$为正，因此$\mathbf{T} = \mathbf{N} \times \mathbf{n}$。于是$\mathbf{N} \times \mathbf{T} = -\mathbf{n}$指向$S$内部。
:::

这是N2的@thm:stokes-surface，即右手定则：沿$\partial S$行走，头部朝向$\mathbf{N}$，则$S$位于左侧。格林定理、高斯定理、斯托克斯定理和梯度的线积分基本定理，都是关于微分形式的同一个定理。

## 用计算机计算两边

::: algorithm alg:stk-stokes-check (斯托克斯定理的两边)
输入：一个多项式向量场$\mathbf{F}$（定义在$\mathbb{R}^3$上）；一个区域：上半球面、柱面$x^2 + y^2 = 1$的侧面（$0 \le z \le h$），或半径满足$R > r$的实心环面。

1. 精确计算$\operatorname{curl} \mathbf{F}$和$\operatorname{div} \mathbf{F}$，结果为多项式。
2. 左边：在避开零测集（@lem:stk-null-sets）的坐标图中，对$d\omega$的拉回进行积分。对于半球面和圆柱面，在球坐标图和柱坐标图中，$d\omega_{\mathbf{F}} = \Phi_{\operatorname{curl} \mathbf{F}}$。对于实心环面，在坐标图$(\rho, u, v)$中，$d\Phi_{\mathbf{F}} = (\operatorname{div} \mathbf{F}) \, \mathrm{vol}$，雅可比行列式为$\rho(R + \rho \cos v)$。
3. 右边：沿每个边界分支按边界定向积分$\omega$。从上方看，赤道逆时针行进。圆柱的下底圆逆时针行进，上底圆顺时针行进。对于环面，取$\mathbf{F}$关于向外法向量的通量。

输出：两边结果一致，差异在数值积分误差范围内。
:::

```go file=examples/G4/integrate/integrate.go region=stokes
// HemisphereStokes returns both sides of Stokes's theorem for the 1-form F . dx on the upper hemisphere z >= 0 of
// S^2 with the outward normal (alg:stk-stokes-check): the integral of d(F . dx) = Phi_{curl F} over the hemisphere,
// in spherical coordinates, and the integral of F . dx along the equator run counterclockwise seen from above.
func HemisphereStokes(F PolyField, m, n int) (lhs, rhs float64) {
    G := F.Curl().Field()
    lhs = Quad2(func(phi, th float64) float64 {
        p := Vec{math.Sin(phi) * math.Cos(th), math.Sin(phi) * math.Sin(th), math.Cos(phi)}
        return G(p).Dot(p) * math.Sin(phi)
    }, 0, math.Pi/2, 0, 2*math.Pi, m, n)
    c, dc := circle(1, 0)
    rhs = LineIntegral(F.Field(), c, dc, 0, 2*math.Pi, m, n)
    return
}
```

对于三个随机场（各分量为次数至多$4$的多项式），在三个区域上两边都一致到$10^{-10}$，在挖去一个圆盘的环面上也一致（@exr:stk-compute）。对于半球面上的场$(-y, x, 0)$，两边都为$2\pi$。

::: check chk:stk-classical
1. 使用@prop:stk-gauss求$\mathbf{F} = (x, y, z)$通过单位球面的通量。
2. 在@alg:stk-stokes-check的圆柱侧面上取向外法向量，为什么从上方看顶部圆圈是顺时针方向？
3. 由$\frac{1}{2}(x \, dy - y \, dx)$的边界积分，计算单位圆盘$D$的$\iint_D dx \, dy$。
:::
