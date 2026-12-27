---
title: 黎曼度量
---

一个向量空间上的内积可以度量长度和角度。黎曼度量在流形的每一点处定义一个切空间上的内积，并要求这个内积随点的变化是光滑的。

::: definition def:tlie-riemannian-metric (黎曼度量)
一个光滑流形上的**黎曼度量**$M$是定义在该流形上的光滑对称协变$2$-张量场$g$$M$，在每一点处均为正定：$g_p(v, v) > 0$对于每一个$p \in M$和每一个$v \ne 0$在$T_pM$中。
:::

::: lean def:tlie-riemannian-metric
:::

::: definition def:tlie-riemannian-manifold (黎曼流形)
**黎曼流形**是由光滑流形$M$与$M$上的黎曼度量$g$组成的一对$(M, g)$。
:::

::: lean def:tlie-riemannian-manifold
:::

我们记$\langle v, w \rangle_g = g_p(v, w)$和$\lvert v \rvert_g = \sqrt{g_p(v, v)}$为$v, w \in T_pM$。在坐标图中，
$$ g = \sum_{i, j} g_{ij} \, dx^i \, dx^j , \qquad g_{ij} = g\Big( \frac{\partial}{\partial x^i}, \frac{\partial}{\partial x^j} \Big) , $$ {#eq:tlie-metric-components}
其中用到@eq:tlie-symmetric-product的对称积。在每一点处，矩阵$(g_{ij})$是对称正定的，且其元素是光滑函数。$\mathbb{R}^n$上的欧几里得度量是$\bar{g} = (dx^1)^2 + \dots + (dx^n)^2$，即每一点处的点积。在极坐标下，它由@eq:tlie-polar-metric可得为$dr^2 + r^2 \, dt^2$。

## 诱导度量

本章中的大多数度量都来自$\mathbb{R}^N$。$\mathbb{R}^N$的子流形的切向量是$\mathbb{R}^N$中的向量，因此可以用点积来度量它。一般地，度量沿每个浸入被拉回（@def:sie-immersion）。

::: proposition prop:tlie-induced-metric (诱导度量) {lean="none: this library has not stated it yet"}
设$F \colon M \to N$是一个浸入，$h$是$N$上的黎曼度量。则$F^*h$是$M$上的黎曼度量。特别地，嵌入子流形$M \subseteq \mathbb{R}^N$具有度量$\iota^*\bar{g}$，其中对$v, w \in T_pM \subseteq \mathbb{R}^N$有$\iota^*\bar{g}(v, w) = v \cdot w$。若$\psi$是$M$的一个坐标图的逆映射，则其分量为
$$ g_{ij} = \frac{\partial \psi}{\partial u^i} \cdot \frac{\partial \psi}{\partial u^j} . $$ {#eq:tlie-induced-components}
:::

::: proof
由@eq:tlie-pullback-tensor可知，张量场$F^*h$光滑且对称。对$T_pM$中的$v \ne 0$，因为$dF_p$是单射，有$dF_p(v) \ne 0$，所以$(F^*h)_p(v, v) = h(dF_p v, dF_p v) > 0$。对于包含映射$\iota$，$d\iota_p$将$v \in T_pM$作为$\mathbb{R}^N$中的向量映到自身（@prop:sie-tangent-subspace）。在坐标图中，$\partial/\partial u^i$映到$D\psi$的第$\partial\psi/\partial u^i$列，由此得到@eq:tlie-induced-components。
:::

度量$\iota^*\bar{g}$是该子流形的**诱导度量**。球面$S^n$的**圆度量**是从$\mathbb{R}^{n + 1}$诱导得到的度量。在经度和纬度$(\theta, \varphi)$下，由@eq:tlie-induced-components可得它为$\cos^2\varphi \, d\theta^2 + d\varphi^2$，这就是G3中的@eq:ffm-sphere。在立体投影坐标图中，它的形式很简单。

::: proposition prop:tlie-round-metric (立体投影坐标图中的圆度量) {lean="none: this library has not stated it yet"}
在@eq:smf-stereographic的立体投影坐标图$\varphi_N$中，坐标为$(u, v)$时，$S^2$的圆度量为
$$ g = \frac{4 \, (du^2 + dv^2)}{(1 + u^2 + v^2)^2} . $$ {#eq:tlie-round-metric}
:::

::: proof
令$D = 1 + u^2 + v^2$。该坐标图的逆映射是
$$ \psi(u, v) = \Big( \frac{2u}{D}, \ \frac{2v}{D}, \ 1 - \frac{2}{D} \Big) . $$
它位于$S^2$上，且因为$1 - z = 2/D$成立，所以有$\varphi_N(\psi(u, v)) = (u, v)$。它的偏导数为
$$ \frac{\partial\psi}{\partial u} = \frac{1}{D^2} \big( 2D - 4u^2, \ -4uv, \ 4u \big) , \qquad \frac{\partial\psi}{\partial v} = \frac{1}{D^2} \big( -4uv, \ 2D - 4v^2, \ 4v \big) . $$
于是$D^4 g_{11} = (2D - 4u^2)^2 + 16u^2v^2 + 16u^2 = 4D^2 - 16u^2 D + 16u^2(u^2 + v^2 + 1) = 4D^2$。同理有$D^4 g_{22} = 4D^2$，并且
$$ D^4 g_{12} = -4uv(2D - 4u^2) - 4uv(2D - 4v^2) + 16uv = -16uvD + 16uv(u^2 + v^2 + 1) = 0 . $$
由@eq:tlie-induced-components可得$g_{11} = g_{22} = 4/D^2$和$g_{12} = 0$。
:::

@eq:tlie-round-metric的矩阵是单位矩阵的倍数，所以这个坐标图保持角度：它是@prop:ffm-stereographic-conformal的共形映射。但它不保持长度。位于点$(u, v)$、欧几里得长度为$\ell$的向量，在球面上的长度为$2\ell/D$。靠近$0$时，球面的度量是平面的两倍；远离$0$时，球面的度量则小得多。@fig:tlie-round-metric展示了它对圆的作用：在$S^2$上半径相同的圆，在平面上变成随着圆心远离$0$而越来越大的圆。

::: figure fig:tlie-round-metric {fig=g4-tlie-round-metric width=1.0}
立体投影坐标图中的圆度量。(a) $S^2$上五个半径相同（在球面上量得）为$0.3$的圆，圆心位于同一条经线上，纬度分别为$-90°$、$-55°$、$-20°$、$15°$和$50°$。(b) 它们在$\varphi_N$下的像。这些像都是圆。对于小圆，其半径接近$0.3 \, D/2$，其中$D = 1 + u^2 + v^2$在圆心的像处取值。半径从原点附近的约$0.15$增大到纬度$50°$处的约$1.56$，在后者处$0.3 \, D/2$仅为$1.28$。
:::

环面有两种度量可供比较。半径为$a > b > 0$（@eq:smf-torus）的旋转环面从$\mathbb{R}^3$得到度量
$$ g_{\mathrm{rev}} = (a + b\cos v)^2 \, du^2 + b^2 \, dv^2 $$ {#eq:tlie-torus-metric}
其中角度为$(u, v)$，由@exr:tlie-torus-metric得到。两个单位圆的乘积$S^1 \times S^1 \subseteq \mathbb{R}^4$是$(u, v) \mapsto (\cos u, \sin u, \cos v, \sin v)$的像。其偏导数是标准正交的，因此其诱导度量为
$$ g_{\mathrm{flat}} = du^2 + dv^2 . $$ {#eq:tlie-flat-torus}
两者都是同一个流形——环面$T^2$上的度量，并且使用相同的角坐标图。在$g_{\mathrm{flat}}$中，用角度进行参数化会把每个小开正方形映到$T^2$的一个开集上，且不改变任何长度。平环面是把正方形的对边粘合起来得到的，它是@ex:egr-flat-torus的抽象曲面。在$g_{\mathrm{rev}}$中，圆$v = \text{const}$的长度为$2\pi(a + b\cos v)$，随$v$变化。@fig:tlie-opening的(b)和(c)两幅图展示了这一差异，而@exr:tlie-tori-not-isometric证明了不存在把一个度量变成另一个度量的映射。

## 每一个流形都有一个度量

向量空间上的内积构成一个凸锥。若$g_1$和$g_2$是内积，且$s, t \ge 0$不同时为$0$，则$s g_1 + t g_2$是内积，因为对$v \ne 0$有$s g_1(v, v) + t g_2(v, v) > 0$。单位分解能把这样的局部度量之和拼合起来。

::: theorem thm:tlie-metric-exists (黎曼度量的存在性) {lean="none: this library has Riemannian metrics and smooth partitions of unity, but not this result"}
每一个光滑流形$M$都具有一个黎曼度量。
:::

::: proof
设$(U_\alpha, \varphi_\alpha)$是$M$的一个坐标图册中的坐标图。在$U_\alpha$上，由@prop:tlie-induced-metric可知，欧几里得度量的拉回$g_\alpha = \varphi_\alpha^* \bar{g}$是黎曼度量，因为坐标图是其像上的微分同胚。由@thm:pou-partition-exists可知，存在光滑的单位分解$(\psi_\alpha)$，满足$\operatorname{supp} \psi_\alpha \subseteq U_\alpha$。令
$$ g = \sum_\alpha \psi_\alpha \, g_\alpha , $$ {#eq:tlie-glued-metric}
其中$\psi_\alpha g_\alpha$在$U_\alpha$外表示$0$。每一项都是$M$上的光滑对称$2$-张量场：它在$U_\alpha$上光滑，并且在开集$M \setminus \operatorname{supp}\psi_\alpha$上为$0$。支集是局部有限的，所以每个点附近只有有限多项不为$0$，并且$g$光滑且对称。在$p$处，每一项$\psi_\alpha(p) g_\alpha(v, v)$都至少为$0$。某个$\psi_\alpha(p)$为正，因为$\psi_\alpha(p)$之和为$1$。对$v \ne 0$，这一项为正，所以$g_p(v, v) > 0$。
:::

这就是第6章中束$E = TM$的束度量@eq:vbd-bundle-metric，其中用到各坐标图的平凡化。@fig:tlie-metric-glue展示了$S^1$上的这一构造，共用了两个坐标图。定理中的度量依赖于许多选择，而一个流形可以有许多度量。G8中的黎曼几何研究$(M, g)$的哪些性质依赖于$g$。

::: figure fig:tlie-metric-glue {fig=g4-tlie-metric-glue width=1.0}
$S^1$上用两个坐标图粘合得到的度量，用角度$\theta$表示。(a) 单位分解$\psi_1 + \psi_2 = 1$，北极$\theta = \pi/2$附近$\psi_1 = 0$，南极$\theta = -\pi/2$附近$\psi_2 = 0$。(b) 从北极和南极出发的两个立体投影坐标图的度量$g_1 = d\theta^2/(1 - \sin\theta)^2$和$g_2 = d\theta^2/(1 + \sin\theta)^2$，各自在一个极点之外有定义。图中还画出了粘合后的度量$g = (\psi_1 / (1 - \sin\theta)^2 + \psi_2 / (1 + \sin\theta)^2) \, d\theta^2$，它在整个$S^1$上光滑且为正。
:::

## 长度与距离

::: definition def:tlie-length (曲线的长度)
设$(M, g)$是黎曼流形，$\gamma \colon [a, b] \to M$是分段光滑的。它的长度是
$$ L_g(\gamma) = \int_a^b \lvert \gamma'(t) \rvert_g \, dt , $$ {#eq:tlie-length}
把区间分成若干段、使得$\gamma$在每段上光滑，各段上积分之和。
:::

::: lean def:tlie-length
:::

在坐标图中，$\lvert \gamma'(t) \rvert_g = \big( \sum_{i, j} g_{ij}(\gamma(t)) \, (\gamma^i)'(t) \, (\gamma^j)'(t) \big)^{1/2}$。由代换法则，改变参数不改变长度，因为速度乘以$\lvert \phi'(s) \rvert$。对于$\mathbb{R}^N$的子流形的诱导度量，$\lvert \gamma'(t) \rvert_g$就是$\gamma'(t)$的欧几里得长度。所以$L_g(\gamma)$是$\gamma$作为$\mathbb{R}^N$中曲线的弧长，而在G3中的曲面上，它就是@def:ffm-length的长度。在立体投影坐标图中，以$0$为中心、半径为$\rho$的圆，当以$t \mapsto (\rho\cos t, \rho\sin t)$的方式运行时，在度量@eq:tlie-round-metric下的速度为$2\rho/(1 + \rho^2)$，而在平面上的速度为$\rho$。所以它在$S^2$上的长度为$4\pi\rho/(1 + \rho^2)$。这是一条纬线圈，单位圆就是赤道，长度为$2\pi$。

一般这个积分没有闭式解，我们用辛普森法则来计算它。

::: algorithm alg:tlie-length (图表中曲线的长度)
输入：坐标图中度量的分量$g_{ij}$，作为$\mathbf{x}$的函数；坐标图中的光滑曲线$\mathbf{c} \colon [a, b] \to \mathbb{R}^n$及其速度$\mathbf{c}'$；一个偶数$m$的区间个数。

1. 对$k = 0, \dots, m$令$h = (b - a)/m$，并令$t_k = a + kh$。
2. 用矩阵$G = (g_{ij})$计算速度$s_k = \big( \mathbf{c}'(t_k)^{\mathsf T} \, G(\mathbf{c}(t_k)) \, \mathbf{c}'(t_k) \big)^{1/2}$。
3. 返回 $\frac{h}{3} \big( s_0 + 4s_1 + 2s_2 + 4s_3 + \dots + 2s_{m - 2} + 4s_{m - 1} + s_m \big)$。

$L_g(\mathbf{c})$的近似值。若速度在$[a, b]$上光滑，则误差为$O(h^4)$。
:::

```go file=examples/G4/metric/metric.go region=length
// Metric is a Riemannian metric on an open set of R^n, given by its matrix of components g_ij(x) at the point x.
type Metric func(x []float64) [][]float64

// Curve is a smooth curve in a chart: it returns the point c(t) and the velocity c'(t).
type Curve func(t float64) (x, v []float64)

// Speed returns |v|_g = sqrt(g_ij(x) v^i v^j), the length of the vector v at x for the metric g.
func Speed(g Metric, x, v []float64) float64 {
    G := g(x)
    s := 0.0
    for i := range v {
        for j := range v {
            s += G[i][j] * v[i] * v[j]
        }
    }
    return math.Sqrt(s)
}

// Length returns the length of the curve c on [a, b] for the metric g, by Simpson's rule with n subintervals
// (n is rounded up to an even number).
func Length(g Metric, c Curve, a, b float64, n int) float64 {
    if n%2 == 1 {
        n++
    }
    h := (b - a) / float64(n)
    s := 0.0
    for k := 0; k <= n; k++ {
        x, v := c(a + float64(k)*h)
        w := 2.0
        if k == 0 || k == n {
            w = 1
        } else if k%2 == 1 {
            w = 4
        }
        s += w * Speed(g, x, v)
    }
    return s * h / 3
}

// ImageLength returns the length of the polygon through the points psi(c(t_k)) for n + 1 equally spaced times on
// [a, b], an approximation of the length of the image of c under a map psi into R^N.
func ImageLength(psi func(x []float64) []float64, c Curve, a, b float64, n int) float64 {
    h := (b - a) / float64(n)
    x0, _ := c(a)
    p := psi(x0)
    s := 0.0
    for k := 1; k <= n; k++ {
        x, _ := c(a + float64(k)*h)
        q := psi(x)
        d := 0.0
        for i := range q {
            d += (q[i] - p[i]) * (q[i] - p[i])
        }
        s += math.Sqrt(d)
        p = q
    }
    return s
}
```

测试将立体投影坐标图中的纬线圈与$4\pi\rho/(1 + \rho^2)$对比，将旋转环面上的圆$u = \text{const}$和$v = \text{const}$与$2\pi b$和$2\pi(a + b\cos v)$对比。对于没有闭式解的曲线，它把按度量算出的长度与曲线在$\mathbb{R}^3$中的像的长度作比较，后者用细多边形的长度来算。两者在$10^{-9}$以内一致，正如@prop:tlie-induced-metric所预测的。

从$p$到$q$的最短路径长度就是它们之间的距离。

::: definition def:tlie-riemannian-distance (黎曼距离)
设$(M, g)$是连通的黎曼流形。$p, q \in M$的**黎曼距离**是
$$ d_g(p, q) = \inf \{ L_g(\gamma) : \gamma \text{ is a piecewise smooth curve from } p \text{ to } q \} . $$ {#eq:tlie-distance}
:::

::: lean def:tlie-riemannian-distance
:::

在$\mathbb{R}^n$上赋予$\bar{g}$时，有$d_g(p, q) = \lVert p - q \rVert$，因为线段是最短的曲线。在圆$S^2$上，距离是两点之间的角$\arccos(p \cdot q)$，即大圆较短弧的长度（@exr:tlie-sphere-distance）。@fig:tlie-distance把这段弧与同样两点之间的另一条曲线作了比较。

::: figure fig:tlie-distance {fig=g4-tlie-distance width=1.0}
球面$S^2$上有两条曲线，连接纬线$45°$上经度相差$90°$的两点$p$和$q$。(a) 一条是纬线圈上的弧，长为$\pi/(2\sqrt{2}) \approx 1.1107$；另一条是过$p$和$q$的大圆上的弧，长为$\pi/3 \approx 1.0472$。(b) 同样两条曲线画在球极投影图中：大圆是一条圆弧，纬线圈是以原点为圆心的圆弧。大圆在图中看起来更长，但度量@eq:tlie-round-metric给它的权重较小。
:::

::: theorem thm:tlie-distance-metrizes (黎曼距离给出拓扑结构) {lean="none: the proof is long and is left to a later pass"}
设$(M, g)$为一个连通的黎曼流形。则$d_g$是$M$上的度量，且度量空间$(M, d_g)$的开集就是$M$的开集。
:::

::: proof
任意两点$p$和$q$都可用分段光滑曲线连接。凡能这样到达的点$p$构成一个开集，因为每个坐标卡球中的点都可沿该球内的一条线段到达其球心。其余的点因同样的理由也构成开集。由于$M$是连通的，所以所有点都能到达，且$d_g(p, q)$是有限的。常值曲线给出$d_g(p, p) = 0$。把曲线反向，得到$d_g(p, q) = d_g(q, p)$；先走一条曲线再走另一条，得到三角不等式。

固定点$p$，以及$p$处的一个坐标卡$\varphi$，满足$\varphi(p) = 0$，且其像包含以$0$为圆心、半径为$r$的闭球$\bar{B}_r$。令$W = \varphi^{-1}(B_r)$。在坐标卡中，$(\mathbf{x}, \mathbf{v}) \mapsto \lvert \mathbf{v} \rvert_g$在紧集$\bar{B}_r \times S^{n - 1}$上连续且为正。设$c > 0$和$C$分别为它的最小值和最大值。由齐次性，
$$ c \, \lVert \mathbf{v} \rVert \le \lvert \mathbf{v} \rvert_g \le C \, \lVert \mathbf{v} \rVert \qquad \text{at each point of } \bar{B}_r . $$ {#eq:tlie-compare-norms}

设$\gamma$是从$p$到$q$的一条分段光滑曲线。若$\gamma$位于$W$内，则$L_g(\gamma) \ge c$乘以$\varphi \circ \gamma$的欧几里得长度，至少为$\lVert \varphi(q) \rVert$。否则，令$t^*$为首次满足$\gamma(t^*) \notin W$的时刻。集合$\varphi^{-1}(\bar{B}_r)$是紧集，因此在豪斯多夫空间$M$中是闭集。它包含$\gamma(t)$（对所有$t < t^*$），所以也包含$\gamma(t^*)$和$\lVert \varphi(\gamma(t^*)) \rVert = r$。$\gamma$从$t^*$起的部分长度至少为$cr$。在两种情况下均有$L_g(\gamma) \ge c \min(r, \lVert \varphi(q) \rVert)$，其中$\lVert \varphi(q) \rVert$在$q \notin W$时读作$r$。线段$s \mapsto \varphi^{-1}(s\varphi(q))$给出了上界。所以
$$ d_g(p, q) \ge c \, \min(r, \lVert \varphi(q) \rVert) , \qquad d_g(p, q) \le C \, \lVert \varphi(q) \rVert \ \text{ for } q \in W . $$ {#eq:tlie-distance-bounds}
当$q \ne p$位于$W$中时，$\varphi(q) \ne 0$；而当$q \notin W$时，第一个界为$cr$。所以$d_g(p, q) > 0$，且$d_g$是一个度量。

由@eq:tlie-distance-bounds，当$\varepsilon \le cr$时，度量$d_g$的球$B_{d}(p, \varepsilon)$包含于$\varphi^{-1}(B_{\varepsilon/c})$中；当$\varepsilon \le Cr$时，它包含$\varphi^{-1}(B_{\varepsilon/C})$。设$U$在$M$中为开集，且$p \in U$。取位于$U$内的坐标卡。于是当$\varepsilon$足够小时$B_d(p, \varepsilon) \subseteq U$，所以对$d_g$而言$U$是开集。反之，设$q \in B_d(p, \rho)$且$\delta = \rho - d_g(p, q)$。由$q$处的第二个包含关系，球$B_d(q, \delta)$包含一个以$q$为中心的坐标卡球，并且由三角不等式有$B_d(q, \delta) \subseteq B_d(p, \rho)$。因此$d_g$的每个球在$M$中都是开集，对$d_g$为开的每个集合也是如此。
:::

由@thm:tlie-metric-exists，每个流形都有一个度量，且它的每个连通分支都是开集且连通的。在每个连通分支上，$d_g$给出其拓扑结构。不同分支上的两点之间的距离取为$1$，并把$d_g$改为$\min(d_g, 1)$。结果是一个给出$M$拓扑结构的度量。所以每个光滑流形都是可度量化的空间，这正是G1中@exr:metz-manifold所要求的。对于拓扑流形，G1不使用任何度量，从乌尔苏恩定理得到同样的结果。

## 等距变换

::: definition def:tlie-isometry (等距映射)
设$(M, g)$和$(N, h)$为黎曼流形。黎曼流形之间的**等距变换**是微分同胚$F \colon M \to N$，满足$F^*h = g$，即使得对所有$p$和所有$v, w \in T_pM$都有$\langle dF_p v, dF_p w \rangle_h = \langle v, w \rangle_g$。满足$F^*h = g$的局部微分同胚是局部等距。
:::

::: lean def:tlie-isometry
:::

等距变换保持曲线长度，因为$\lvert (F \circ \gamma)'(t) \rvert_h = \lvert dF(\gamma'(t)) \rvert_h = \lvert \gamma'(t) \rvert_g$。它把从$p$到$q$的曲线映为从$F(p)$到$F(q)$的曲线，因此保持距离：$d_h(F(p), F(q)) = d_g(p, q)$。$(M, g)$到自身的等距变换在复合运算下构成一个群。

::: example ex:tlie-sphere-isometries (球面的等距变换)
设$A$是一个$3 \times 3$正交矩阵。线性映射$A$保持点积，因此把$S^2$映到自身，其限制$F$是$S^2$的微分同胚。在$S^2$的切向量上，它的微分就是$A$本身。所以$\langle dF v, dF w \rangle = Av \cdot Aw = v \cdot w$，且$F$是圆度量的等距变换。绕轴的旋转和对径映射$\mathbf{x} \mapsto -\mathbf{x}$都是例子。
:::

::: example ex:tlie-so3-metric (旋转群的度量)
由@prop:sie-orthogonal-group，群$\mathrm{SO}(3)$是矩阵空间$\mathbb{R}^{3 \times 3} = \mathbb{R}^9$中的嵌入子流形。$\mathbb{R}^9$中的点积是$\langle A, B \rangle = \operatorname{tr}(A^{\mathsf T} B)$，而$\mathrm{SO}(3)$继承了诱导度量。对于旋转$R$，映射$A \mapsto RA$和$A \mapsto AR$都是$\mathbb{R}^9$上的线性映射，并保持这个点积：$\operatorname{tr}((RA)^{\mathsf T} RB) = \operatorname{tr}(A^{\mathsf T} R^{\mathsf T} R B) = \operatorname{tr}(A^{\mathsf T} B)$；由迹的循环性质，$AR$也同理。它们都映$\mathrm{SO}(3)$到自身，因此是等距变换。具有这样性质的度量称为双不变度量。第12章用李群上的双不变度量。
:::

::: check chk:tlie-metrics
1. $g = du^2 + 2 \, du \, dv + dv^2$是$\mathbb{R}^2$上的黎曼度量吗？$du^2 + du \, dv + dv^2$是吗？
2. 使用@eq:tlie-induced-components，在坐标图$(x, y)$下求出图形$f(x, y) = x^2 + y^2$上的诱导度量。
3. 在立体投影图中，用圆度量量，从$(0, 0)$到$(1, 0)$的线段有多长？它是$S^2$上的哪条曲线？
:::
