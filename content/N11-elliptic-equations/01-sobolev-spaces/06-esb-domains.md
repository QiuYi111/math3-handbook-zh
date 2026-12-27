---
title: 利普希茨域
---

## 边界是图形的域

对于边界上发生的一切，我们需要对 $U$ 施加一个条件。光滑边界超出了我们的需要：立方体和圆锥也应被允许。该条件是：在每个边界点附近，$U$ 位于某个图形的同一侧。

::: definition def:esb-lipschitz-domain (利普希茨域)
一个有界开集$U \subset \mathbb{R}^n$，$n \ge 2$是**利普希茨域**，当且仅当每个$x_0 \in \partial U$具有如下性质：存在一个球$B = B_r(x_0)$，坐标轴的一个旋转，以及一个利普希茨函数$\psi \colon \mathbb{R}^{n-1} \to \mathbb{R}$，使得在新坐标系下$y = (y', y_n)$
$$ U \cap B = \{ y \in B : y_n > \psi(y') \} . $$ {#eq:esb-graph}
我们称 $(B, \psi)$ 为一个*坐标图*。对于 $n = 1$，利普希茨域是有限个两两距离为正的有界开区间的并集。此时，端点处的坐标图是一个半直线 $y > \psi$，其中 $\psi$ 为常数，且 $y = \pm x$。下面证明中，用对端点求和代替对 $\mathbb{R}^{n-1}$ 的积分，证明仍成立。
:::

在一个坐标图中，$\partial U \cap B$ 是函数 $\psi$ 的图形在 $B$ 中的部分。我们不要求 $U$ 连通。由于 $\partial U$ 是紧的，有限个坐标图就能覆盖它。

::: example ex:esb-domains (哪些集合是利普希茨域)
边界为 $C^1$ 类的每个有界开集都是利普希茨域。每个有界凸开集 $U$ 也是利普希茨域：若 $B_\rho(z) \subset U$，就在 $x_0 \in \partial U$ 处旋转坐标轴，使 $e_n$ 从 $x_0$ 指向 $z$。一个没有裂缝、内角在 $(0, 2\pi)$ 内的多边形是利普希茨域：在顶点处旋转坐标轴，使 $y_2$ 沿角平分线指向 $U$。L 形房间和圆环也是利普希茨域。

有三个集合不是利普希茨域。@pit:esb-boundary-smooth 的裂缝圆盘位于其边界两侧。集合 $0 < x < 1$、$0 < y < x^5$ 在 $0$ 处有尖点，且从靠近 $0$ 的任何边界点出发，旋转坐标轴后都不能指入它。两个在一个角处相接的开正方形，在该处不在图形的同一侧（@fig:esb-lipschitz）。
:::

::: figure fig:esb-lipschitz {fig=n11-esb-lipschitz width=0.95}
(a) 边界带有角，可看作沿旋转后坐标轴的图形，并取一个球 $B$。(b) 尖点，为便于看清画成 $0 < y < x^2$：在尖端附近，从下侧沿任何正斜率方向出发的直线，走一小段就离开该集合。(c) 裂缝：该集合位于其边界两侧。
:::

通过局部化，每个命题都化归到一个坐标图。设 $B_1, \dots, B_N$ 是覆盖 $\partial U$ 的坐标图球。如同 @thm:esb-meyers-serrin 的证明，存在 $\zeta_0 \in C_c^\infty(U)$ 和 $\zeta_i \in C_c^\infty(B_i)$，对 $i \ge 1$ 取值于 $[0, 1]$，且
$$ \zeta_0 + \zeta_1 + \dots + \zeta_N = 1 \qquad \text{near } \bar U . $$ {#eq:esb-partition}
设 $\Omega_i = \{ y_n > \psi_i(y') \}$ 为图形上方的整个集合。对 $u \in W^{k,p}(U)$，函数 $\zeta_i u$ 在 $U$ 中的 $\partial B_i$ 部分附近为 $0$。用 $0$ 延拓后，它属于 $W^{k,p}(\Omega_i)$，范数至多为 $C \lVert u \rVert_{W^{k,p}(U)}$。因此我们可以在 $\Omega = \Omega_i$ 上工作，并沿方向 $e_n$ 自由移动。

## 散度定理

分卷 N9 曾不加证明地使用散度定理 @eq:plp-divergence。现在我们来证明更多结论。对每个坐标图，令
$$ \nu = \frac{(\nabla \psi, -1)}{\sqrt{1 + |\nabla \psi|^2}} , \qquad dS = \sqrt{1 + |\nabla \psi(y')|^2} \, dy' $$ {#eq:esb-surface}
在点 $(y', \psi(y'))$ 处。由 Rademacher 定理，对几乎所有的 $y'$，二者都存在。向量 $\nu$ 垂直于图形，长度为 $1$，并指向 $U$ 之外。

::: lemma lem:esb-one-chart (一个坐标图)
设 $\Omega = \{ y_n > \psi(y') \}$，其中 $\psi$ 为利普希茨函数，且 $F \in C^1(\mathbb{R}^n; \mathbb{R}^n)$ 具有紧支集。则
$$ \int_\Omega \operatorname{div} F \, dy = \int_{\mathbb{R}^{n-1}} F(y', \psi(y')) \cdot (\nabla \psi(y'), -1) \, dy' . $$
:::

::: proof
对固定的 $y'$，用 $s > 0$ 代入 $y_n = \psi(y') + s$。对于最后一个分量
$$ \int_{\mathbb{R}^{n-1}} \int_0^\infty (\partial_n F_n)(y', \psi(y') + s) \, ds \, dy' = -\int_{\mathbb{R}^{n-1}} F_n(y', \psi(y')) \, dy' . $$
设 $i < n$，固定 $s > 0$。函数 $G(y') = F_i(y', \psi(y') + s)$ 是利普希茨的且具有紧支集，因此由沿直线积分得 $\int \partial_i G \, dy' = 0$。在 $\psi$ 可微之处，在 $(y', \psi(y') + s)$ 处有 $\partial_i G = \partial_i F_i + \partial_n F_i \, \partial_i \psi$。再对 $s$ 积分：
$$ \int_\Omega \partial_i F_i \, dy = -\int_{\mathbb{R}^{n-1}} \partial_i \psi(y') \int_0^\infty (\partial_n F_i)(y', \psi(y') + s) \, ds \, dy' = \int_{\mathbb{R}^{n-1}} F_i(y', \psi(y')) \, \partial_i \psi(y') \, dy' . $$
所有分量之和即为所证结论。
:::

::: theorem thm:esb-divergence (利普希茨域上的散度定理)
设 $U$ 为利普希茨域。在 $\partial U$ 上存在有限博雷尔测度 $S$，在 $\partial U$ 上存在可测的单位向量场 $\nu$，使得对 $\bar U$ 上的所有 $C^1$ 类映射 $F$ 都有
$$ \int_U \operatorname{div} F \, dx = \int_{\partial U} F \cdot \nu \, dS . $$ {#eq:esb-divergence}
在每个坐标图中，它们由 @eq:esb-surface 给出。测度 $S$ 是唯一的，而 $\nu$ 在相差一个 $S$-测度为 $0$ 的集合的意义下唯一。
:::

::: proof
*唯一性。* 设 $(S, \nu)$ 和 $(S', \nu')$ 都满足 @eq:esb-divergence。则对所有分量是多项式的 $F$，有 $\int F \cdot \nu \, dS = \int F \cdot \nu' \, dS'$；由 Stone–Weierstrass 定理（@thm:sw-stone-weierstrass），这对 $\partial U$ 上所有连续的 $F$ 也成立。将 $dS = s \, d\mu$ 和 $dS' = s' \, d\mu$ 写成 $\mu = S + S'$。则对 $\mu$ 几乎处处有 $s \nu = s' \nu'$。取长度得 $s = s'$。所以 $S = S'$，且几乎处处 $\nu = \nu'$。

*由所有坐标图得到一个测度。* 设两个坐标图在开集 $W = B \cap B'$ 上重叠。对在 $W$ 中具有紧支集的 $F$ 类映射 $C^1$，@lem:esb-one-chart 以两种方式把 $\int_U \operatorname{div} F \, dx$ 写成 $\partial U \cap W$ 上的积分。如同第一步，两对 $(S, \nu)$ 在 $\partial U \cap W$ 上一致。因此，公式 @eq:esb-surface 在 $\partial U$ 上定义了一个测度场。

*公式。* 设 $F$ 在 $\bar U$ 上是 $C^1$ 类的。乘以 $\bar U$ 的截断函数后，它在 $\mathbb{R}^n$ 上有定义。由 @eq:esb-partition，在 $\bar U$ 附近有 $F = \sum_{i \ge 0} \zeta_i F$。场 $\zeta_0 F$ 在 $U$ 中具有紧支集，所以其散度的积分为 $0$。对 $\zeta_i F$ 且 $i \ge 1$，在坐标图 $B_i$ 上用 @lem:esb-one-chart。求和得 @eq:esb-divergence。
:::

所以曲面测度不依赖于坐标图；对于光滑边界，它就是分卷 N9 中的测度。空间 $L^p(\partial U)$ 属于空间 $S$。对于 $n = 1$，该测度就是计算区间端点的测度，且 $\nu = \pm 1$。

## 直到边界都光滑

::: theorem thm:esb-density-boundary (直到边界的稠密性)
设 $U$ 是利普希茨域，且 $1 \le p < \infty$。函数类 $C_c^\infty(\mathbb{R}^n)$ 限制到 $U$ 得到的函数在 $W^{k,p}(U)$ 中稠密。若 $u \in W^{k,p}(U)$ 在 $\bar U$ 上也连续，则存在这样的函数，它们在 $W^{k,p}(U)$ 中收敛到 $u$，且在 $\bar U$ 上一致收敛。
:::

::: proof
思路：在每个坐标图中，把函数稍微移出 $U$，给磨光函数留出空间。

函数$\zeta_0 u$是测试函数（@prop:esb-local-approximation）的极限。设$w = \zeta_i u$在$\Omega = \Omega_i$上定义，且$L$为$\psi$的利普希茨常数。对于$t > 0$，函数$w_t(y) = w(y + t e_n)$在$\Omega_t = \Omega - t e_n$上有定义，包含$\Omega$。在$L^p$中平移是连续的（@prop:lsp-translation），所以$w_t \to w$在$W^{k,p}(\Omega)$中当$t \to 0$趋于时成立。

设 $y \in \Omega$ 且 $|z - y| < \varepsilon$，其中 $\varepsilon \le \frac{t}{1 + L}$。则
$$ z_n + t > y_n - \varepsilon + t > \psi(y') + L \varepsilon \ge \psi(z') . $$
所以对所有的 $y \in \Omega$ 有 $B_\varepsilon(y) \subset \Omega_t$。在 $\Omega_t$ 外令 $w_t = 0$。则 $w_t * \rho_\varepsilon$ 在 $\mathbb{R}^n$ 上光滑且具有紧支集。如同 @lem:esb-mollify，它在 $\Omega$ 各点的导数为 $(\partial^\alpha w_t) * \rho_\varepsilon$，所以当 $\varepsilon \to 0$ 时，它在 $W^{k,p}(\Omega)$ 中收敛到 $w_t$。

先选$t$，再选$\varepsilon$。对于小的$t$和$\varepsilon$，函数$w_t * \rho_\varepsilon$的支撑集在$B_i$内，其中$\Omega_i$和$U$一致。对$i$的求和近似于$\sum_{i \ge 0} \zeta_i u = u$。

若 $u$ 在 $\bar U$ 上连续，则 $w$ 在 $\bar \Omega$ 上一致连续。所以 $w_t \to w$ 和 $w_t * \rho_\varepsilon \to w_t$ 在 $\bar\Omega$ 上一致成立，且 $\zeta_0 u$ 也是一致收敛的极限。
:::

## 扩展

::: theorem thm:esb-extension (延拓)
设 $U$ 为利普希茨域，且 $1 \le p < \infty$。存在有界线性映射 $E \colon W^{1,p}(U) \to W^{1,p}(\mathbb{R}^n)$，称为**延拓算子**，使得在 $U$ 上几乎处处有 $Eu = u$。所有函数 $Eu$ 在某个有界集之外都为 $0$。
:::

::: proof
思路：在每个坐标图中，关于图形作反射。

设 $\Omega = \{ y_n > \psi(y') \}$ 和 $\sigma(y) = (y', 2\psi(y') - y_n)$。这个映射是其自身的逆映射，它在 $\mathbb{R}^n$ 上是双利普希茨的，并将图下方的集合映射到 $\Omega$。对于定义在 $\Omega$ 上的函数 $w$，令 $Rw = w$ 在 $\Omega$ 上，且 $Rw = w \circ \sigma$ 位于图下方。

首先，设$w$为$C_c^\infty(\mathbb{R}^n)$中某个函数在图形下方的限制。于是$Rw$在图形两侧连续，并且是紧支集的利普希茨函数。由@prop:esb-lipschitz可知，它的经典梯度就是它的弱梯度。由@prop:esb-change可知，在图形下方
$$ \lVert Rw \rVert_{W^{1,p}(\mathbb{R}^n)} \le C \lVert w \rVert_{W^{1,p}(\Omega)} . $$ {#eq:esb-reflect}
现在设$w \in W^{1,p}(\Omega)$在有界区域外为$0$。由@thm:esb-density-boundary的证明可知，$w$是这类限制的极限，因此@eq:esb-reflect也成立于$w$。

设$\chi_i \in C_c^\infty(B_i)$在$\zeta_i$的支集附近取值为$1$，并设$R_i$为关于$\psi_i$的图形的反射。我们定义
$$ Eu = \zeta_0 u + \sum_{i=1}^N \chi_i \, R_i(\zeta_i u) . $$
在$U$上，含$i \ge 1$的项就是$\zeta_i u$，因为$U$和$\Omega_i$在$B_i$上一致。所以$Eu = u$在$U$上成立。映射$E$是线性的；由@lem:esb-leibniz和@eq:esb-reflect可知它是有界的；它的支集包含在$\bar U$与各球$B_i$的并集中。
:::

@fig:esb-reflection展示了反射。该算子不依赖于$p$。

::: figure fig:esb-reflection {fig=n11-esb-reflection width=0.9}
(a) 映射$\sigma$把$\psi$图像下方的每个点，沿着同一条竖线移到图像上方，且高度差不变。(b) $w$及其沿一条竖线延拓后的取值。该延拓在图像处连续，但在那里有一个角点。
:::

::: example ex:esb-cusp (有尖点时，可能不存在延拓算子)
设平面中的$U = \{ 0 < x < 1, \ 0 < y < x^5 \}$和$u(x, y) = x^{-3/2}$。则
$$ \int_U u^2 = \int_0^1 x^{-3} x^5 \, dx = \frac13 , \qquad \int_U |\nabla u|^2 = \frac94 \int_0^1 x^{-5} x^5 \, dx = \frac94 , \qquad \int_U u^4 = \int_0^1 x^{-6} x^5 \, dx = \infty . $$
所以$u \in H^1(U)$，而$u \notin L^4(U)$。但$H^1(\mathbb{R}^2)$中的每个函数都属于$L^4(\mathbb{R}^2)$。对测试函数$v$，有$v(x, y)^2 \le \int |\partial_2 (v^2)| \, dy = 2 \int |v \, \partial_2 v| \, dy$；对$\partial_1$和$dx$也有同样结论。这两个界相乘，再在$\mathbb{R}^2$上积分，得到
$$ \int_{\mathbb{R}^2} v^4 \, dx \, dy \le 4 \int |v \, \partial_2 v| \, dx \, dy \int |v \, \partial_1 v| \, dx \, dy \le 4 \lVert v \rVert_{L^2}^2 \lVert \nabla v \rVert_{L^2}^2 , $$ {#eq:esb-ladyzhenskaya}
由极限可知，这对所有$v \in H^1(\mathbb{R}^2)$都成立。因此，$H^1(\mathbb{R}^2)$中没有函数能在$U$上与$u$一致。
:::

::: check chk:esb-domains
1. 把单位正方形$(0, 1)^2$在角$0$附近写成图形上方的一个区域。$\psi$是什么？
2. 求平面中$\psi(y') = m |y'|$的向外单位法向量和$dS$。
3. 设半空间上的$w(y) = y_n$。则$Rw$是什么？它属于$C^1$类吗？
:::
