---
title: 绍德尔不动点定理
---

紧性对非线性方程也有帮助。N3 中给出了布劳威尔定理：从$\mathbb{R}^n$的闭单位球到自身的每个连续映射都有不动点（@thm:cmap-brouwer）。绍德尔在1930年证明了巴拿赫空间中紧凸集上的同样结论[@schauder1930]。证明用有限维集合上的映射来逼近原映射。本节中数域取实数。复赋范空间也是实赋范空间，所以这不造成限制。

::: lemma lem:fred-brouwer-convex (紧凸集上的布劳威尔定理) {lean="none: Mathlib has no fixed point theorem of Brouwer"}
设$E$是有限维实赋范空间，$C \subseteq E$非空、紧且凸。则每个连续映射$f \colon C \to C$都有不动点。
:::

::: proof
$E$的一组基给出$E$到$\mathbb{R}^n$上的线性双射。由@cor:nsp-finite-dim知它是同胚，因此可以取$E = \mathbb{R}^n$并赋以欧几里得范数。于是$C$包含在一个闭球$\bar B$中，且布劳威尔定理对$\bar B$成立，因为$\bar B$与单位球同胚。对$x \in \bar B$，令$r(x)$为$C$中离$x$最近的点（@thm:lsp-projection）。对$x, x' \in \bar B$，该定理的第2部分给出$\langle x - r(x), r(x') - r(x) \rangle \le 0$和$\langle x' - r(x'), r(x) - r(x') \rangle \le 0$。将两式相加，
$$ \lVert r(x) - r(x') \rVert^2 \le \langle x - x', r(x) - r(x') \rangle \le \lVert x - x' \rVert \, \lVert r(x) - r(x') \rVert . $$
所以$r$是连续的，且$f \circ r$把$\bar B$连续地映射到$C \subseteq \bar B$。它有不动点$x$。于是$x \in C$，所以$r(x) = x$，且$f(x) = x$。
:::

@fig:fred-schauder展示了一个凸集到自身的映射及其不动点，还展示了下一个证明中的有限维近似。

::: figure fig:fred-schauder {fig=n7-fred-schauder width=0.95}
左图：闭圆盘到自身的一个连续映射$f$，用从点$p$到$f(p)$的箭头表示，并标出其不动点。右图：@thm:fred-schauder-fixed-point的证明中的近似。点$x_i$构成该集合的一个$\varepsilon$-网，$P_\varepsilon(x)$是与$x$距离小于$\varepsilon$的那些$x_i$的平均，所以它落在这些点的凸包中。
:::

::: theorem thm:fred-schauder-fixed-point (绍德尔不动点定理) {lean="none: the proof needs the fixed point theorem of Brouwer, which Mathlib does not have"}
1. 设$C$是赋范空间$X$中的一个非空紧凸子集。每个连续映射$f \colon C \to C$都有不动点。
2. 设$D$是巴拿赫空间$X$中的非空闭有界凸子集，$f \colon D \to D$连续，且$f(D)$相对紧。则$f$有不动点。
:::

这就是**绍德尔不动点定理**。

::: proof
1. 设$\varepsilon > 0$。因为$C$是紧集，所以存在点$x_1, \dots, x_m \in C$，使得每个$x \in C$都有某个$i$满足$\lVert x - x_i \rVert < \varepsilon$。令$\mu_i(x) = \max(0, \varepsilon - \lVert x - x_i \rVert)$。每个$\mu_i$都是连续的，且对$x \in C$，$\sum_i \mu_i(x) > 0$。设
$$ P_\varepsilon(x) = \frac{\sum_i \mu_i(x) \, x_i}{\sum_i \mu_i(x)} . $$
$P_\varepsilon$在$C$上连续，取值于$x_1, \dots, x_m$的凸包$C_\varepsilon$中。$C_\varepsilon$包含在$C$中，且作为$\mathbb{R}^m$的标准单纯形在连续映射下的像，它是紧的。此外$\lVert P_\varepsilon(x) - x \rVert < \varepsilon$，因为$P_\varepsilon(x)$是满足$\lVert x_i - x \rVert < \varepsilon$的点$x_i$的凸组合。在$x_i$的张成空间中对$P_\varepsilon \circ f$应用@lem:fred-brouwer-convex，可知它把$C_\varepsilon$映到自身，因而有不动点$x_\varepsilon$。于是$\lVert f(x_\varepsilon) - x_\varepsilon \rVert = \lVert f(x_\varepsilon) - P_\varepsilon(f(x_\varepsilon)) \rVert < \varepsilon$。取$\varepsilon = 1/k$。$x_{1/k}$的一个子列收敛到某个$x \in C$，由连续性得$f(x) = x$。
2. 设$C_0$为$f(D)$的凸包的闭包。由于$D$闭且凸，$C_0 \subseteq D$，且$f(C_0) \subseteq f(D) \subseteq C_0$。集合$f(D)$是全有界的。设$N$为它的一个有限$\varepsilon$-网。$N$的凸包是紧的（同第1部分），所以它有有限的$\varepsilon$-网。由$f(D)$中点的每个凸组合$\sum_j t_j s_j$到某个$\sum_j t_j n_j$的距离都小于$\varepsilon$，其中$n_j \in N$到$s_j$的距离小于$\varepsilon$。所以这个网是$f(D)$的凸包的一个$2 \varepsilon$-网。因此$C_0$闭且全有界，由@cor:cpt-closed-totally-bounded它是紧的。在$C_0$上对$f$应用第1部分。
:::

## 两个方程

N3 用欧拉折线证明了皮亚诺定理（@thm:asc-peano，方程组的@exr:asc-peano-rn）。绍德尔定理给出了另一种证明，无需近似解。

::: corollary cor:fred-peano (皮亚诺定理（系统形式）) {lean="none: the proof needs the fixed point theorem of Schauder; Mathlib has only the theorem of Picard and Lindelöf, which needs a Lipschitz condition"}
设$t_0 \in \mathbb{R}$，$u_0 \in \mathbb{R}^n$，$a, r, b > 0$。设$G$在$R = [t_0, t_0 + a] \times \{ u : |u - u_0| \le r \}$上连续，且在$R$上满足$|G| \le b$。令$h = \min(a, r/b)$。则问题$u' = G(t, u)$，$u(t_0) = u_0$在$J = [t_0, t_0 + h]$上有解。
:::

::: proof
设$D$为所有满足$|u(t) - u_0| \le r$（对一切$t$）的连续函数$u \colon J \to \mathbb{R}^n$的集合。它是巴拿赫空间$C(J, \mathbb{R}^n)$的闭有界凸子集，赋以上确界范数。对$u \in D$，令
$$ (\Phi u)(t) = u_0 + \int_{t_0}^t G(s, u(s)) \, ds . $$
于是$|(\Phi u)(t) - u_0| \le b h \le r$，所以$\Phi(D) \subseteq D$。又$|(\Phi u)(t) - (\Phi u)(t')| \le b |t - t'|$。所以$\Phi(D)$有界且等度连续，由@thm:asc-arzela-ascoli对每个坐标应用，它是相对紧的。$G$在紧集$R$上一致连续。所以$u_k \to u$一致推出$G(s, u_k(s)) \to G(s, u(s))$一致，且$\Phi u_k \to \Phi u$。由@thm:fred-schauder-fixed-point，存在$u \in D$使得$\Phi u = u$，而这个$u$是问题的解。
:::

该定理仅给出存在性。问题$u' = 2 \sqrt{|u|}$、$u(0) = 0$的解为$u = 0$和$u = t^2$，因此不能应用给出唯一解的压缩原理。

::: corollary cor:fred-nonlinear (一个非线性积分方程) {lean="none: an application of the fixed point theorem of Schauder, which Mathlib does not have"}
设$k$在$[0, 1]^2$上连续，且$g \in C[0, 1]$为实值函数。则方程
$$ u(x) = g(x) + \int_0^1 k(x, y) \sin u(y) \, dy $$
有解$u \in C[0, 1]$。
:::

::: proof
设$\Phi u$为右边部分，设$m = \max |k|$。则对每个$u \in C[0, 1]$，有$\lVert \Phi u \rVert_\infty \le \lVert g \rVert_\infty + m$。因此$\Phi$将闭球$D$（半径为$\lVert g \rVert_\infty + m$）映射到自身。设$T$为$k$在$C[0, 1]$上的积分算子，由@thm:asc-integral-operator知其为紧算子。则$\Phi u = g + T(\sin \circ u)$，且$\sin \circ u$位于闭单位球内。所以$\Phi(D)$是相对紧的。由于$|\sin s - \sin t| \le |s - t|$，映射$u \mapsto \sin \circ u$连续，$\Phi$也连续。应用@thm:fred-schauder-fixed-point。
:::

核可以任意大。当$m < 1$时，N3的压缩映射原理适用。对于$k = 3$和$g = 0$，每个解都是常数$c$，满足$c = 3 \sin c$。因此有三个解：$c = 0$，以及满足$c^* \approx 2.2789$的$c = \pm c^*$。这兑现了N3第8.7节的承诺：布劳威尔定理可推广到紧凸集，并能求解右端连续但非利普希茨的微分方程。

::: check chk:fred-fixed-point
1. 在闭单位球$\ell^2$上，设$f(x) = (\sqrt{1 - \lVert x \rVert^2}, x_1, x_2, \ldots)$。证明$f$是连续的，将球映射到自身，并且没有不动点。哪一个@thm:fred-schauder-fixed-point的假设失效？
2. 求$u' = 2 \sqrt{|u|}$、$u(0) = 0$除$0$和$t^2$之外的一个解。
3. 求$u \in C[0, 1]$中所有满足$u(x) = \int_0^1 \sin u(y) \, dy$的解。
:::
