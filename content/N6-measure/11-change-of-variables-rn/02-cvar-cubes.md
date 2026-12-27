---
title: $C^1$映射下的小立方体
---

本节中$U \subseteq \mathbb{R}^n$是开集，$\varphi : U \to \mathbb{R}^n$是$C^1$类映射（@def:class-c1-rn）。其导数$D\varphi(x)$是一个$n \times n$矩阵，$\det D\varphi(x)$是它的雅可比行列式（@def:jacobian-determinant）。我们用$\lVert A \rVert$表示矩阵$A$的算子范数，用$Q(x, s)$表示以$x$为中心、边长为$s$的闭立方体。在$x$附近，映射$\varphi$接近仿射映射$y \mapsto \varphi(x) + D\varphi(x)(y - x)$。因此$\varphi(Q(x, s))$接近一个测度为$|\det D\varphi(x)| \, s^n$的平行多面体。@fig:cvar-cube说明了映射@fig:cvar-opening的情况。

::: figure fig:cvar-cube {fig=n6-cvar-cube width=0.85}
左图：以$x_0 = (1, 0.5)$为中心的正方形$Q = [0.8, 1.2] \times [0.3, 0.7]$。右图：它在$\varphi(x, y) = (x^2 - y^2, 2xy)$下的像（阴影部分），即平行四边形$P = \varphi(x_0) + D\varphi(x_0)(Q - x_0)$（墨线），以及关于$\varphi(x_0)$以$0.8$和$1.2$为缩放系数缩放的$P$的副本（虚线）。这里$\det D\varphi(x_0) = 5$，所以$m(P) = 0.8$，且$m(\varphi(Q)) \approx 0.817$。
:::

::: proposition prop:cvar-cube-image (小立方体的像)
设$x \in U$，并设$\varepsilon > 0$。存在$\delta > 0$，使得对每个$0 < s < \delta$，立方体$Q(x, s)$都包含在$U$内，且
$$ m\big( \varphi(Q(x, s)) \big) \le \big( |\det D\varphi(x)| + \varepsilon \big) \, s^n . $$ {#eq:cvar-cube}
若$K \subseteq U$是紧集，则同一个$\delta$适用于所有满足$\det D\varphi(x) = 0$的点$x \in K$。
:::

::: proof
这个计划有三个步骤。在$x$附近，地图$\varphi$接近其导数$A$。如果$\det A = 0$，立方体的像位于一个细长的盒子中。如果$\det A \ne 0$，则$A^{-1}$会将像拉回一个稍大的立方体中。

令$A = D\varphi(x)$。取$r > 0$，使得紧集$K_r = \{ y : |y - z| \le r \text{ for some } z \in K \}$包含于$U$内，其中$K = \{x\}$是第一部分的结论。令$M = \max_{K_r} \lVert D\varphi \rVert$。给定$\eta > 0$，函数$D\varphi$在$K_r$上的一致连续性给出$\delta \le r / \sqrt{n}$，使得当$z \in K$且$|y - z| \le \sqrt{n} \, \delta$时，$\lVert D\varphi(y) - D\varphi(z) \rVert \le \eta$。令$|h| \le \frac{\sqrt n}{2} s$，满足$s < \delta$。对函数$y \mapsto \varphi(y) - Ay$应用平均值不等式（@thm:mean-value-inequality），得到
$$ |\varphi(x + h) - \varphi(x) - Ah| \le \eta \, |h| \le \tfrac{\sqrt{n}}{2} \eta s . $$
所以每个点$\varphi(Q(x, s)) - \varphi(x)$都位于集合$A(Q(0, s))$之内，该集合中的点范数不超过$\frac{\sqrt n}{2} M s$，且距离$\frac{\sqrt n}{2} \eta s$。

设$\det A = 0$。$A$的像位于一个超平面内；由@prop:cvar-rotation可将其旋转至$\{ y_n = 0 \}$。于是$\varphi(Q(x, s))$位于一个长方体中，它有$n - 1$条边长为$\sqrt{n} (M + \eta) s$，另一条边长为$\sqrt{n} \, \eta s$。它的测度至多为$n^{n/2} (M + \eta)^{n-1} \eta \, s^n$；当$\eta$足够小时，该值至多为$\varepsilon s^n$。这个$\eta$只依赖于$n$、$M$和$\varepsilon$，因此对所有满足$\det D\varphi = 0$的点$K$都适用。

设$\det A \ne 0$。则$A^{-1}(\varphi(Q(x, s)) - \varphi(x))$属于$Q(0, s) + Q(0, t)$，其中$t = \sqrt{n} \lVert A^{-1} \rVert \eta s$，即属于立方体$Q(0, s + t)$。由@thm:cvar-linear，
$$ m\big( \varphi(Q(x, s)) \big) \le |\det A| \, \big( 1 + \sqrt{n} \lVert A^{-1} \rVert \eta \big)^n s^n , $$
而取足够小的$\eta$，可使这个值至多为$(|\det A| + \varepsilon) s^n$。
:::

如果映射拉伸得不太厉害，那么零测集的像仍是零测集。$C^1$映射正是由此保持可测性。@fig:cvar-lipschitz展示了平面上线段的情形：用许多小正方形覆盖这个零测集，每个正方形的像都落在一个按固定倍数扩大的正方形里。

::: figure fig:cvar-lipschitz {fig=n6-cvar-lipschitz width=0.95}
左图：线段$N = [0.25, 1.25] \times \{0.5\}$是零测集，被$8$个边长为$s = \frac18$的正方形覆盖。右图：它在$\psi(x, y) = (x, y + 0.25 \sin 2\pi x)$下的像，该映射的利普希茨常数为$L \approx 2.06$。这些正方形的像用阴影表示，每个像都落在一个边长为$L \sqrt{2} \, s$的正方形里。这些正方形面积之和为$2L^2 / 8 \approx 1.06$，是$\frac18$的固定倍数。
:::

::: theorem thm:cvar-lipschitz-null (利普希茨映射保持零测集)
设$E \subseteq \mathbb{R}^n$，并设$\psi : E \to \mathbb{R}^n$对所有$x, y \in E$满足$|\psi(x) - \psi(y)| \le L |x - y|$。若$Z \subseteq E$且$m^*(Z) = 0$，则$m^*(\psi(Z)) = 0$。
:::

::: proof
设 $\varepsilon > 0$。由 @lem:omeas-outer-regular（在 $\mathbb{R}^n$中由 @sec:omeas-rn）可知，存在一个开集 $G \supseteq Z$，满足 $m(G) < \varepsilon$。由 @prop:salg-dyadic知，$G$是可数个互不相交的dyadic立方体 $Q_k$的可数并，其边长为 $s_k$。$Z \cap Q_k$的直径至多为 $\sqrt{n} \, s_k$，因此 $\psi(Z \cap Q_k)$的直径至多为 $L \sqrt{n} \, s_k$。直径为 $d$的集合位于边长为 $d$的立方体内。所以
$$ m^*(\psi(Z)) \le \sum_k (L \sqrt{n} \, s_k)^n = (L \sqrt{n})^n m(G) < (L \sqrt{n})^n \varepsilon . $$
:::

::: corollary cor:cvar-c1-measurable
一个$C^1$映射$\varphi : U \to \mathbb{R}^n$把零测集映为零测集，把可测集映为可测集。
:::

::: proof
开集$U$是可数个闭球$B_j \subseteq U$的并。在每个$B_j$上，范数$\lVert D\varphi \rVert$有最大值$M_j$，所以由平均值不等式，$\varphi$在$B_j$上是利普希茨的，常数不超过$M_j$。若$m(Z) = 0$，则由@thm:cvar-lipschitz-null可知，$\varphi(Z) = \bigcup_j \varphi(Z \cap B_j)$是零测集。可测集$E \subseteq U$可以写成$H \cup N$，其中$H$是$F_\sigma$集，且$m(N) = 0$。写成$H = \bigcup_i F_i$，其中$F_i$是闭集。于是$H$是可数个紧集$F_i \cap B_j$的并，因此$\varphi(H)$是可数个紧集的并。所以$\varphi(E) = \varphi(H) \cup \varphi(N)$是可测的。
:::

若$x \in U$满足$\det D\varphi(x) = 0$，则称它为$\varphi$的临界点，而$\varphi(x)$称为临界值。这与N2中的实值函数的临界点不同（@def:critical-point），那里的梯度是$0$。这里$D\varphi(x)$是一个不可逆的方阵。

::: example ex:cvar-fold
映射$\varphi(x, y) = (x, y^2)$有$\det D\varphi(x, y) = 2y$。它的临界点构成直线$\{ y = 0 \}$，临界值也构成同一条直线，这是一个零测集。对每个满足$v > 0$的点$(u, v)$，其上方有两个点$(u, \pm\sqrt{v})$。
:::

下一个定理是**从$\mathbb{R}^n$到$\mathbb{R}^n$的映射的萨德定理的简单情形**：临界值的集合测度为零。

::: theorem thm:cvar-sard (临界值)
设$\varphi : U \to \mathbb{R}^n$为$C^1$，且设$C = \{ x \in U : \det D\varphi(x) = 0 \}$。则$m(\varphi(C)) = 0$。
:::

::: proof
集合$U$是可数个闭立方体$K \subseteq U$的并，因此只需证明$m(\varphi(C \cap K)) = 0$。设$K$的边长为$a$，并设$\varepsilon > 0$。由@prop:cvar-cube-image取$\delta$，使其适用于$K$。将$K$分成$k^n$个边长为$a / k$的小立方体，使得$2a / k < \delta$。如果其中一个小立方体含有某个点$y \in C$，那么该点属于$Q(y, 2a/k)$，并且$m(\varphi(Q(y, 2a/k))) \le \varepsilon (2a / k)^n$。这样的小立方体至多有$k^n$个，所以$m^*(\varphi(C \cap K)) \le \varepsilon \, 2^n a^n$。
:::

::: check chk:cvar-cubes
1. 对$\varphi(x, y) = (x^2 - y^2, 2xy)$，求$\det D\varphi(1, 0.5)$，并求以$(1, 0.5)$为中心、边长为$0.4$的正方体处的导数对应的平行四边形的面积。
2. $\psi(x) = \sqrt{|x|}$在$\mathbb{R}$上是利普希茨的吗？它把零测集映为零测集吗？
3. 求$\varphi(x, y) = (x^2 - y^2, 2xy)$的临界点及临界值。
:::
