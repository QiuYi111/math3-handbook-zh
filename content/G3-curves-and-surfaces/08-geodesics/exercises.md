---
title: 练习
---

::: exercise exr:geo-sphere-equations {level=1}
设$\mathbf{x}(u, v) = (\cos v\cos u, \cos v\sin u, \sin v)$为@ex:geo-transport-latitude的单位球面的坐标图。

1. 写出@eq:geo-equations在这个坐标图中的表达式。
2. 证明赤道$(t, 0)$和经线$(u_0, t)$是它们的解。
3. 证明第一个方程说明$(u'\cos^2 v)' = 0$。这是@sec:geo-clairaut中的哪个关系？
:::

::: exercise exr:geo-torus-kg {level=1}
设$\mathbf{x}(u, v) = ((A + R\cos v)\cos u, (A + R\cos v)\sin u, R\sin v)$为环面的坐标图，其中$A > R > 0$，并给出它的推广法向量。

1. 用@eq:geo-kg-lines求纬圆$v = v_0$的$\kappa_g$。
2. 哪些平行线是测地线？
3. 纬圆$v = v_0$是半径为$A + R\cos v_0$的圆。用@eq:geo-split求出它的$\lvert k_n \rvert$，并与环面的主曲率比较。
:::

::: exercise exr:geo-cylinder-transport {level=1}
设$\mathbf{x}(u, z) = (\cos u, \sin u, z)$为圆柱的坐标图。

1. 证明在这个坐标系中所有八个克里斯托费尔符号都为零。
2. 证明：沿图表中任意曲线的切向量场$a\,\mathbf{x}_u + b\,\mathbf{x}_z$平行，当且仅当$a$和$b$为常数。由此可推得，沿圆周$z = 0$运输一次后，每个向量都回到自身。
3. 证明沿螺线$(\cos t, \sin t, t)$的切向量场是平行的，向量场$\mathbf{x}_z$也是平行的。
:::

::: exercise exr:geo-helix {level=2}
在圆柱$x^2 + y^2 = 1$上，设$\mathbf{p} = (1, 0, 0)$和$\mathbf{q} = (1, 0, h)$，其中$h > 0$。

1. 用@prop:geo-cylinder证明：测地线$\boldsymbol{\gamma} \colon [0, 1] \to S$若满足$\boldsymbol{\gamma}(0) = \mathbf{p}$和$\boldsymbol{\gamma}(1) = \mathbf{q}$，则必为曲线$\boldsymbol{\gamma}_k(t) = (\cos 2\pi kt, \sin 2\pi kt, ht)$，其中$k \in \mathbb{Z}$。求它们的长度。
2. 由@thm:gpc-lifting可知，每条曲线$(\cos u(t), \sin u(t), z(t))$都有连续的角度函数$u$。利用它证明，从$\mathbf{p}$到$\mathbf{q}$的每条分段光滑曲线的长度至少为$h$。哪些测地线$\boldsymbol{\gamma}_k$是最短曲线？
3. 设$\mathbf{q}' = (-1, 0, h)$。求$[0, 1]$上从$\mathbf{p}$到$\mathbf{q}'$的测地线，并找出其中最短的一条。连接$\mathbf{p}$和$\mathbf{q}'$的最短曲线有多少条？
:::

::: exercise exr:geo-holonomy {level=2}
在单位球面上，设$\mathbf{n} = (0, 0, 1)$、$\mathbf{a} = (1, 0, 0)$和$\mathbf{b} = (0, 1, 0)$。以这些顶点为角点的测地三角形$T$，其三条边是大圆弧，每条弧的长度为$\pi/2$，且三个角均为直角。

1. 沿测地线时，切向量场是平行的。使用@thm:geo-transport-isometry可证明，沿测地线平行移动向量时，该向量与切向量之间的夹角保持不变。
2. 将$\mathbf{n}$处的向量$(1, 0, 0)$依次沿从$\mathbf{n}$到$\mathbf{a}$的弧、从$\mathbf{a}$到$\mathbf{b}$的弧、从$\mathbf{b}$到$\mathbf{n}$的弧平行移动。证明结果为$(0, 1, 0)$。
3. 向量转过了多少角度？将其与$T$的面积比较。
:::

::: exercise exr:geo-cone-clairaut {level=2}
设$0 < \alpha < \pi/2$，设$\mathbf{x}(u, v) = (v\sin\alpha\cos u, v\sin\alpha\sin u, v\cos\alpha)$、$v > 0$为@exr:ffm-cone的锥，半顶角为$\alpha$。

1. 写出该锥的@eq:geo-clairaut-integral。证明：不是母线的单位速度测地线满足$c \ne 0$，且到顶点的距离始终至少为$\lvert c \rvert/\sin\alpha$。
2. 设$\psi = u\sin\alpha$。证明度量变为$dv^2 + v^2\,d\psi^2$，即平面在极坐标下的度量。由此推得，每条不是母线的测地线都满足$v\cos(\psi - \psi_0) = d$，其中$\psi_0$和$d > 0$为常数，且$\lvert \psi - \psi_0 \rvert < \pi/2$。
3. 证明第2部分的测地线与自身相交，当且仅当$\sin\alpha < 1/2$。它与自身相交多少次？
:::

::: exercise exr:geo-energy-length {level=2}
设$\boldsymbol{\alpha} \colon [a, b] \to S$是分段光滑的。

1. 证明$L(\boldsymbol{\alpha})^2 \le 2(b - a)\,\mathcal{E}(\boldsymbol{\alpha})$，当且仅当$\boldsymbol{\alpha}$具有常速时取等号。
2. 设$\boldsymbol{\alpha}$在所有分段光滑、从$\mathbf{p}$到$\mathbf{q}$且各段为正则的曲线$[a, b] \to S$中具有最小能量。证明它具有恒定速度，并且是这些曲线中最短的一条。可利用每条这样的曲线均可在$[a, b]$上进行恒定速度的正则重参数化。
3. 反过来，设$\boldsymbol{\alpha}$是从$\mathbf{p}$到$\mathbf{q}$在$[a, b]$上的速度恒定的最短曲线。证明它在第2部分的所有曲线中具有最小的能量。
:::

::: exercise exr:geo-half-plane {level=2}
在抽象曲面@ex:egr-half-plane的半平面$v > 0$上，设$E = G = 1/v^2$和$F = 0$。其测地线是该度量下方程@eq:geo-geodesic的解。

1. 使用符号@exr:egr-half-plane-symbols写出@eq:geo-equations。证明$(u_0, e^t)$是一条单位速度的测地线。
2. 证明$u'/v^2$沿每条测地线保持不变。
3. 证明$(a + R\tanh t, R/\cosh t)$是单位速度测地线，其中$a \in \mathbb{R}$和$R > 0$，其轨迹是以$u$轴上一点为圆心的半圆。由@thm:geo-existence推出：每条测地线都在一条竖直半直线上，或在这样的半圆上。
:::

::: exercise exr:geo-area-proof {level=3}
设$A(r)$为测地圆盘$\exp_{\mathbf{p}}(B_r(\mathbf{0}))$的面积，其中$r$足够小，使该圆盘位于$\mathbf{p}$的一个法邻域内。

1. 证明$A(r) = \int_0^{2\pi}\!\int_0^r g(\rho, \theta)\,d\rho\,d\theta$，其中$g$如@thm:geo-jacobi-polar中所示。说明极坐标图中省略的射线为何不改变面积。
2. 用@eq:geo-g-taylor证明$A(r) = \pi r^2 - \frac{\pi}{12}K(\mathbf{p})\,r^4 + O(r^5)$。比较$A'(r)$与@eq:geo-circumference。
3. 在单位球面上，$A(r) = 2\pi(1 - \cos r)$。用它检验第2部分的公式。
:::

::: exercise exr:geo-clairaut-region {level=3}
设$\boldsymbol{\gamma}$为旋转曲面上的单位速度测地线，旋转曲面如@sec:geo-clairaut所述，克莱罗常数为$c$。

1. 证明沿$\boldsymbol{\gamma}$有$\varphi \ge \lvert c \rvert$，并且$\boldsymbol{\gamma}$在满足$\varphi = \lvert c \rvert$的每个点处与纬圆相切。
2. 设$S$为悬链面$\mathbf{x}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$。证明$G v'^2 = 1 - c^2/\cosh^2 v$。若$\lvert c \rvert < 1$，证明$v$是单调的，且当$t \to \pm\infty$时$v(t) \to \pm\infty$，或反之。
3. 当$\lvert c \rvert > 1$时，证明测地线不穿过颈部$v = 0$，且$v'$恰好变号一次。当$\lvert c \rvert = 1$时会怎样？
:::

::: exercise exr:geo-sphere-shortest {level=3}
设$\mathbf{p}$和$\mathbf{q}$为单位球面上的点，具有$\langle \mathbf{p}, \mathbf{q} \rangle = \cos r$、$0 < r < \pi$，设$\boldsymbol{\alpha} \colon [a, b] \to S$为从$\mathbf{p}$到$\mathbf{q}$的一条分段光滑曲线。设$\psi(t) = \arccos\langle \boldsymbol{\alpha}(t), \mathbf{p} \rangle$。

1. 当$0 < \psi < \pi$时，取与$\mathbf{p}$正交的单位向量$\mathbf{e}(t)$，将$\boldsymbol{\alpha} = \cos\psi\,\mathbf{p} + \sin\psi\,\mathbf{e}$写成这样的形式。证明$\lVert \boldsymbol{\alpha}' \rVert^2 = \psi'^2 + \sin^2\psi\,\lVert \mathbf{e}' \rVert^2$。
2. 由此推得$L(\boldsymbol{\alpha}) \ge r$。注意$\psi = 0$或$\psi = \pi$的情况。
3. 证明：$L(\boldsymbol{\alpha}) = r$当且仅当$\boldsymbol{\alpha}$沿经过$\mathbf{p}$和$\mathbf{q}$的大圆的短弧走一遍。当$r = \pi$时有何变化？
:::

::: exercise exr:geo-clairaut1733 {level=4 source=clairaut1733}
1733年12月，克莱罗在向巴黎科学院宣读的一篇论文@clairaut1733中，研究了卡西尼沿地球表面垂直于巴黎子午线的方向描绘的曲线。他证明，测量员的方法描绘出的曲线，其每条边与前一边的延长线总在一个与曲面垂直的平面内。他由此得出：这条曲线是其上任意两点间的最短线。其中出现了关于@thm:geo-clairaut的关系，涉及曲线与子午线的夹角。

1. 利用@prop:geo-principal-normal和@eq:geo-split证明：单位速度曲线若满足$\kappa \ne 0$，且其密切平面包含曲面的法向量，则该曲线是测地线。
2. 设$\psi$为旋转曲面上单位速度测地线与经线之间的夹角。证明：当$0 \le \theta \le \pi/2$时，@eq:geo-clairaut-integral为$r\sin\psi = c$。
3. 设$S$为椭球面$(a\cos v\cos u, a\cos v\sin u, b\sin v)$，其中$a > b > 0$。在纬度$v_0 \in (0, \pi/2)$处与经线垂直的测地线，就是起点在该处、方向为$\mathbf{x}_u$的测地线。证明它始终位于纬度$-v_0$和$v_0$之间，并与赤道成角度$v_0$穿过赤道。
:::

::: exercise exr:geo-gauss1827 {level=4 source=gauss1827}
高斯在《探究》第15条中证明了这个结果@gauss1827。在曲面上从同一点画出任意多条等长的最短线，那么连接它们端点的线垂直于每一条最短线。他还给出了一个不用计算的证明。设$AB$和$AB'$是从$A$出发、长度相同的两条最短线，夹角很小。设$B$处$BB'$和$BA$之间的夹角为$\pi/2 - \omega$，其中$\omega > 0$。在$BA$上取点$C$，使$BC = BB'/\sin\omega$，并把小三角形$BB'C$当作平面三角形。

1. 证明高斯定理是@thm:geo-gauss-lemma的一部分。
2. 证明：在这样的平面三角形$BB'C$中有$CB' = BC\cos\omega$。由此推出，从$A$经$C$到$B'$的路径长度为$AB' - BC(1 - \cos\omega)$，由此得到矛盾。哪一步不精确？为什么这个论证对小三角形仍然有说服力？
3. 在第19节中，高斯将度量写为$dp^2 + m^2\,dq^2$，其中$p$是从此点出发的最短线的长度，$q$是这些短线的夹角。他求得曲率的度量$k = -\frac{1}{m}\frac{\partial^2 m}{\partial p^2}$，其中$m = 0$和$\partial m/\partial p = 1$在$p = 0$处成立。将其与@thm:geo-jacobi-polar比较，并证明$\int_0^P k\,m\,dp = 1 - \frac{\partial m}{\partial p}(P, q)$。高斯在第20节中使用这个积分来计算测地三角形的曲率，并在第九章进一步展开。
:::

::: exercise exr:geo-bertrand1848 {level=4 source=bertrand1848}
1848年，伯特兰给出了一个简短证明，说明$K$是内蕴的[@bertrand1848]。他把一根短丝的一端固定在曲面上的点$O$处，让这根丝在曲面上保持绷紧并转动。另一端描绘出一条曲线，曲面弯曲时这条曲线的长度不变，他算出了这个长度。迪盖[@diguet1848]和普伊瑟[@puiseux1848]在同一卷中给出了其他证明。设$k_1$、$k_2$为$O$处的主曲率，设$\omega$为与第一主方向的夹角，设$s$为丝线的长度。忽略$s^4$阶的项。

1. 沿方向$\omega$的径向测地线在$O$处的曲率是$\lvert k_n(\omega) \rvert$，由欧拉公式@thm:gmap-euler可得$k_n(\omega) = k_1\cos^2\omega + k_2\sin^2\omega$。解释原因。证明该曲线在$O$处的切平面上的投影具有极半径$\rho(\omega) = s - k_n(\omega)^2 s^3/6$。
2. 曲线位于切平面之上高度$h(\omega) = k_n(\omega)s^2/2$处。证明其长度为$\int_0^{2\pi} \big( \rho + h_\omega^2/(2s) \big)\,d\omega = 2\pi s - \frac{\pi}{3}k_1k_2\,s^3$。
3. 在单位球面上，这条曲线是一个圆，其周长为$2\pi\sin s$。证明@eq:geo-circumference的估计值$\frac{3}{\pi}(2\pi s - C(s))/s^3$在此处的误差为$s^2/20 + O(s^4)$。
:::

::: exercise exr:geo-shooting-compute {level=2 compute=true}
使用包`examples/G3/geodesic`中的`TorusSymbols`、`Shoot`和`Geodesic`，环面$A = 2$、$R = 0.8$，以及图中点$\mathbf{p} = (0, 0.3)$和$\mathbf{q} = (1.5, 2.0)$，方法如@sec:geo-numeric所示。

1. 图中$(1.5, 2.0 - 2\pi)$和$(1.5 - 2\pi, 2.0)$两点与$\mathbf{q}$是环面上的同一点。从$\mathbf{p}$点分别向这两点发射测地线：猜测值$\mathbf{w}$等于目标点减去$\mathbf{p}$，步数取$400$。报告牛顿法的步骤$\mathbf{w}$以及测地线的长度。
2. 对目标$\mathbf{q}$和猜测$(1.5, 1.7)$，取$n = 25, 50, 100, 200, 400$步计算$\mathbf{w}$，并与$n = 800$的值比较。证明当$n$加倍时，误差约缩小为$16$倍。为什么？
3. 沿测地线计算测试点的克莱劳常数@eq:geo-clairaut-integral起始值，并验证`Geodesic`返回的各点处该常数保持不变。
:::

::: exercise exr:geo-lean {level=2 lean=true}
证明平行场具有恒定长度使用了$\langle \mathbf{w}, \mathbf{w} \rangle' = 2\langle \mathbf{w}', \mathbf{w} \rangle$，而证明@thm:geo-transport-isometry则使用了同一规则处理两个场。在$\mathbb{R}^3$中的曲线，其导数已知的情况下，用Lean完成这两个证明。引理`HasDerivAt.inner`、`is_const_of_deriv_eq_zero`、`real_inner_self_eq_norm_sq`和`sq_eq_sq₀`提供了帮助。

```lean
example (v a : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (s t : ℝ) : ‖v s‖ = ‖v t‖ := by
  sorry

example (v w a b : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (hw : ∀ t, HasDerivAt w (b t) t) (h : ∀ t, inner ℝ (a t) (w t) + inner ℝ (v t) (b t) = 0)
    (s t : ℝ) : inner ℝ (v s) (w s) = inner ℝ (v t) (w t) := by
  sorry
```
:::

::: lean exr:geo-lean
:::
