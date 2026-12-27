---
title: 可求长当前与整当前
---

@ex:curr-spread 的流不是曲面。在最小面积问题中，我们需要存在于第4章可求长集合上的当前，并以整数计数层数。

## 定义

::: definition def:curr-rectifiable (可测电流)
设 $1 \le m \le n$。具有紧支集的当前 $T \in \mathcal{D}_m(U)$ 称为*可求长的*，如果存在

- 一个 $m$ 可求长集 $E \subset U$，
- 一个可测函数 $\theta \colon E \to \{1, 2, 3, \dots\}$，即*重数*，满足 $\int_E \theta \, d\mathcal{H}^m < \infty$，
- $E$ 上的一个可测映射 $\tau$，即*定向*，使得对 $\mathcal{H}^m$ 几乎处处每个 $x$，$\tau(x) = u_1 \wedge \dots \wedge u_m$，其中取 $T_xE$ 的标准正交基，

使得
$$ T(\omega) = \int_E \langle \omega, \tau \rangle \, \theta \, d\mathcal{H}^m \qquad \text{for } \omega \in \mathcal{D}^m(U) . $$ {#eq:curr-rectifiable}
$0$ 维可求长当前是有限和 $\sum_i z_i [\![p_i]\!]$，其中 $z_i$ 为整数。
:::

有些书把这称为整数重数当前，并在可求长当前中允许实值 $\theta$。平面 $T_xE$ 有两个定向，$\tau$ 选择其中一个。由于 $\theta \ge 1$，集合 $E$ 具有有限测度。

场 $\tau$ 是简单的，所以 $\lVert \tau \rVert = 1$。由 @prop:curr-finite-mass 中的唯一性，
$$ \lVert T \rVert = \theta \, \mathcal{H}^m \llcorner E , \qquad \vec{T} = \tau , \qquad \mathbf{M}(T) = \int_E \theta \, d\mathcal{H}^m . $$ {#eq:curr-rectifiable-mass}
所以 $T$ 在零测集之外确定 $E$，且几乎处处确定 $\theta$ 和 $\tau$。

两个可求长当前之和是可求长的。在两个集合的几乎每个公共点处，切平面相同（@cor:rcfb-locality），所以两个定向相同或相反，重数相加或相减。相消的点不再属于该集合。如果可数个可求长当前支集都在同一个紧集中，且质量之和有限，那么它们的和是可求长的。

::: definition def:curr-integral (积分电流)
**整当前**是边界 $\partial T$ 也可求长的可求长当前 $T$。当 $m = 0$ 时，每个可求长当前都是整当前。
:::

整当前是正规的。第9章的边界定理说明，第二个条件比看起来要弱：边界具有有限质量的可求长当前是整当前。整当前的边界是整当前，因为 $\partial \partial T = 0$。带边界的紧定向曲面给出整当前。*多面体链*也是如此，即取整数值 $z_i$ 的定向 $m$ 维单纯形的有限和 $\sum_i z_i [\![\sigma_i]\!]$。

## 图片

::: proposition prop:curr-rectifiable-image (可求长当前的像) {lean="none: Mathlib has no currents and no rectifiable sets"}
设 $T \in \mathcal{D}_m(\mathbb{R}^n)$ 且 $m \ge 1$，可求长，满足 $\mathbf{M}(\partial T) < \infty$，由 $E, \theta, \tau$ 给出。设 $f \colon \mathbb{R}^n \to \mathbb{R}^p$ 是利普希茨映射。则
$$ f_\# T(\omega) = \int_E \langle \omega \circ f, \, \Lambda_m(d^E f) \, \tau \rangle \, \theta \, d\mathcal{H}^m , $$ {#eq:curr-rectifiable-image}
且 $f_\# T$ 是可求长的。其集合的几乎每个点 $y$ 都位于 $f(E)$ 中，该点处的重数为在满足 $f(x) = y$ 的 $x \in E$ 上求和所得的 $\big| \sum_x \pm \theta(x) \big|$。整当前的像仍是整当前。
:::

::: proof
若 $p < m$，则 $\mathbb{R}^p$ 没有 $m$ 形式，也没有 $m$ 向量，只有 $0$，且两边都是 $0$。设 $p \ge m$。

*平片。* 设$\varphi \in C_c^\infty(\mathbb{R}^m)$和$S = [\![\mathbb{R}^m]\!] \llcorner \varphi$为正常电流。设$g \colon \mathbb{R}^m \to \mathbb{R}^p$是利普希茨函数，其光滑化为$g_j$。对于这些函数，有$g_{j\#} S(\omega) = \int \varphi \, \langle \omega \circ g_j, \partial_1 g_j \wedge \dots \wedge \partial_m g_j \rangle \, dy$。$g_j$的导数是$g$导数的光滑化（@thm:lipf-rademacher）。因此它们是有界的，且由@prop:lsp-mollify可知，在球域上存在一个子列几乎处处收敛于$g$的导数。所以由控制收敛定理
$$ g_\# S(\omega) = \int_{\mathbb{R}^m} \varphi \, \langle \omega \circ g, \, \partial_1 g \wedge \dots \wedge \partial_m g \rangle \, dy . $$ {#eq:curr-flat-piece}

*公式。* 设 $K = K_i$ 是 $E$ 的一段，来自 @lem:rcfb-pieces，位于图映射 $g$ 的像中。把图函数延拓到 $\mathbb{R}^m$ 上成为利普希茨函数，使 $g$ 保持单射。由面积公式，$T \llcorner K$ 的积分如 @eq:curr-flat-piece 所述，其中用 $\rho = \pm \theta \circ g \in L^1(\mathbb{R}^m)$ 代替 $\varphi$，且在 $g^{-1}(K)$ 外取 $\rho = 0$。取 $\varphi_j \in C_c^\infty(\mathbb{R}^m)$，使 $\varphi_j \to \rho$ 在 $L^1$ 中，且 $N_j = g_\#([\![\mathbb{R}^m]\!] \llcorner \varphi_j)$。则 $\mathbf{M}(N_j - T \llcorner K) \to 0$。由 @prop:curr-lipschitz-image，$f_\# N_j = (f \circ g)_\#([\![\mathbb{R}^m]\!] \llcorner \varphi_j)$。对 $f \circ g$ 用 @eq:curr-flat-piece，并令 $j \to \infty$。由 @eq:rcfb-chain，$f_\# N_j(\omega)$ 收敛到 @eq:curr-rectifiable-image 的右端，其中用 $K$ 代替 $E$。对 $i$ 的有限和在质量意义下逼近 $T$。所以存在支撑在同一紧集中的正规当前 $N$，其 $\mathbf{M}(T - N)$ 可任意小，且使 $f_\# N(\omega)$ 与 @eq:curr-rectifiable-image 的右端任意接近。由于 $T - N$ 是正规的，$|f_\# T(\omega) - f_\# N(\omega)| \le \operatorname{Lip}(f)^m \, \mathbf{M}(T - N) \sup \lVert \omega \rVert$。这就证明了该公式。

*重数。* 满足 $J^E f = 0$ 的点对 @eq:curr-rectifiable-image 没有贡献。在其余点，$\Lambda_m(d^E f) \tau = J^E f \, \zeta$，其中 $\zeta(x)$ 是平面 $d^E f(T_xE)$ 的一个简单单位 $m$ 向量。由 @thm:rcfb-area，
$$ f_\# T(\omega) = \int_{f(E)} \Big\langle \omega(y), \, \sum_{x \in E, \, f(x) = y} \theta(x) \zeta(x) \Big\rangle \, d\mathcal{H}^m(y) , $$ {#eq:curr-image-sum}
且对几乎每个 $y$，该和有限。集合 $F = f(E)$ 可求长，且 $\mathcal{H}^m(F) < \infty$。我们断言，对几乎每个 $y \in F$，和式中的每个 $x$ 都满足 $\zeta(x) = \pm \tau_F(y)$，其中 $\tau_F$ 是 $F$ 的定向。用若干片段 $K'_1, K'_2, \dots$ 覆盖 $F$ 除零测集以外的部分，这些片段位于 $C^1$ 图 $G'_l$ 中。对 $E$ 的一个片段 $K = g(A)$，几乎每个 $u \in A \cap (f \circ g)^{-1}(K'_l)$ 都是该集合的密度点，且 $f \circ g$ 在该点可微。沿该集合的差商表明，导数映入 $G'_l$ 的切平面，而对几乎每个 $y \in K'_l$，该切平面就是 $T_yF$。满足 $J^E f(x) > 0$ 的例外点 $x$ 构成零测集，由面积公式，它们的像也构成零测集。维数相等，所以 $\zeta(x)$ 是 $T_yF$ 的定向。

所以 @eq:curr-image-sum 中的和是整数倍的 $z(y) \tau_F(y)$，其中 $z(y) = \sum_x \pm \theta(x)$。在 $z \ne 0$ 的集合上，重数 $|z|$ 和定向 $\pm \tau_F$ 给出一个可求长当前。若 $T$ 是整当前，则由同一结果，$\partial f_\# T = f_\# \partial T$ 是可求长的；当 $m = 1$ 时，它是有限个点之和。
:::

若$T$是可求长的，则$[\![0, 1]\!] \times T$也是可求长的，其集合为$[0, 1] \times E$，方向为$\partial_t \wedge \tau$，且具有相同的重数。这由映射$(t, u) \mapsto (t, g(u))$的面积公式可得。

::: corollary cor:curr-integral-cone (整当前上的锥) {lean="none: Mathlib has no currents"}
设 $m \ge 1$，且设 $T \in \mathcal{D}_m(\mathbb{R}^n)$ 是整当前，满足 $\partial T = 0$。则每个锥 $C_a(T)$ 都是整当前，其边界为 $T$。
:::

::: proof
由 @eq:curr-product-boundary，$[\![0, 1]\!] \times T$ 的边界是 $[\![1]\!] \times T - [\![0]\!] \times T$。所以这个可求长当前是整当前，并且由 @prop:curr-rectifiable-image，它的像 $C_a(T)$ 也是整当前，只需把 $h$ 在远离支集处修改，使其成为利普希茨的。由 @cor:curr-cone，其边界为 $T$。
:::

::: check chk:curr-integral
1. 给出 $\partial([\![p, q, r_1]\!] + [\![p, q, r_2]\!] + [\![p, q, r_3]\!])$ 在 @ex:curr-triangles 中的 $E$、$\theta$ 和 $\tau$。
2. 对圆 $S$，$\frac12 [\![S]\!]$ 是正规当前吗？是整当前吗？
3. 把圆投影到直线上得到像 $0$。@eq:curr-image-sum 中的哪个和式说明了这一点？
:::
