---
title: 凸球
---

$\mathbb{R}^n$中的一个集合是凸的，如果它包含任意两点之间的线段。在流形上，两点之间可能有多条测地线，因此定义必须说明指的是哪一条。

::: definition def:rgeo-convex (强凸集)
黎曼流形$M$的子集$U$称为**强凸集**，如果对任意两点$p, q \in U$以下成立：恰有一条从$p$到$q$的测地线$\gamma \colon [0, 1] \to M$，满足$L(\gamma) = d(p, q)$，且$\gamma$落在$U$中。
:::

这条测地线必须是在整个$M$中唯一的，而不仅仅在$U$中唯一。因此，强凸集的交集要么是强凸的，要么是空集：这条测地线落在每个集合中。

::: theorem thm:rgeo-convex (怀特海)
对每个$p \in M$，都有一个半径$\rho_0 > 0$，使得所有满足$0 < \rho \le \rho_0$的球$B_\rho(p)$都是强凸的。此外，存在一个$\varepsilon > 0$，使得对每个$q \in B_{\rho_0}(p)$，球$B_\varepsilon(q)$是以$q$为中心的范数球，并包含$B_{\rho_0}(p)$。
:::

::: proof
*思路：沿$p$附近的测地线，到$p$的距离平方是一个凸函数。因此它在两端最大。*

在$p$处取法坐标$x$。则$f(x) = \frac12 |x|^2 = \frac12 d(p, x)^2$。沿坐标图中的测地线$x(t)$，@eq:rgeo-geodesic给出
$$ (f \circ x)'' = |\dot{x}|^2 + \sum_k x^k \ddot{x}^k = \Big( \delta_{ij} - \sum_k x^k \Gamma^k_{ij}(x) \Big) \dot{x}^i \dot{x}^j . $$ {#eq:rgeo-convex}
在$x = 0$处，括号内的矩阵是单位矩阵。因此存在一个$r_1 > 0$，使得$B_{r_1}(p)$在该点处位于图表中，且该矩阵是正定的。沿$B_{r_1}(p)$中每一个非恒定的测地线，$f$则是严格凸的。

从@lem:rgeo-uniformly-normal中取$W$和$\varepsilon$。选取$\rho_0 > 0$，使得$B_{\rho_0}(p) \subseteq W$、$2\rho_0 \le \varepsilon$、$3\rho_0 \le r_1$。定理的最后一条结论由$W$的选取得出。

设$0 < \rho \le \rho_0$和$q, q' \in B_\rho(p)$。则$q'$位于法球$B_\varepsilon(q)$内。由@thm:rgeo-locally-shortest可知，从$q$到$q'$恰有一条最短测地线$\gamma \colon [0, 1] \to M$。它的长度为$d(q, q') < 2\rho$，因此它上面的每一点到$p$的距离都小于$\rho + 2\rho \le r_1$。于是$f \circ \gamma$在$[0, 1]$上是凸的，且至多等于两个端点值中较大的那个。这两个端点值都小于$\frac12 \rho^2$。因此$\gamma$落在$B_\rho(p)$内。
:::

::: example ex:rgeo-sphere-convex (球面上的球)
开球$B_\rho(p) = \{x \in S^2 : \langle p, x \rangle > \cos \rho\}$（$0 < \rho \le \pi$）是强凸的，当且仅当$\rho \le \frac{\pi}{2}$。

设$\rho \le \frac{\pi}{2}$和$x, y \in B_\rho(p)$。两者都位于某个开半球内，因此$y \ne -x$，且恰有一条最短测地线。它上面的点是$z = \alpha x + \beta y$，其中$\alpha, \beta \ge 0$、$|z| = 1$。因此$\alpha + \beta \ge |z| = 1$，且
$$ \langle p, z \rangle > (\alpha + \beta) \cos \rho \ge \cos \rho . $$
设$\rho > \frac{\pi}{2}$。则该球包含大圆$\langle p, x \rangle = 0$。这个圆有对径点，而连接它们的无穷多条最短测地线；因此该球不是强凸的。@fig:rgeo-convex还展示了另外两点，它们之间的最短测地线会离开该球。
:::

::: figure fig:rgeo-convex {fig=g8-rgeo-convex width=1.0}
单位球面上的两个球，中心为$p$。(a) 半径为$60^\circ$。球内任意两点之间的最短测地线都留在球内。(b) 半径为$120^\circ$，从与$p$相对的一侧看球面。两点到$105^\circ$的距离为$p$。它们之间的最短测地线离开该球。球内那条虚线更长。
:::

## 星形集合与良覆盖

开集$\Omega \subseteq \mathbb{R}^n$关于$0$是星形的，如果$x \in \Omega$蕴含对$0 \le t \le 1$有$tx \in \Omega$。从$0$到其边界的距离作为方向的函数不一定连续。因此不能用这个距离的公式来伸缩每条射线。下面的证明改用这样一个函数：它在$\Omega$外为零。

::: lemma lem:rgeo-star-shaped (星形集合)
每一个以$0$为中心且包含$0$的星形开集$\Omega \subseteq \mathbb{R}^n$都与$\mathbb{R}^n$微分同胚。
:::

::: proof
由@prop:pou-zero-set可知，存在光滑函数$\varphi \colon \mathbb{R}^n \to [0, \infty)$，使得$\varphi > 0$恰好成立在$\Omega$上。将其替换为$\varphi/(1 + \varphi)$，使$\varphi < 1$。定义
$$ h \colon \Omega \to \mathbb{R}^n , \qquad h(x) = \lambda(x) \, x , \qquad \lambda(x) = \int_0^1 \frac{dt}{\varphi(tx)} . $$ {#eq:rgeo-star}
从$0$到$x$的线段是$\Omega$的紧子集，因此积分有限，且$\lambda$光滑且为正。下面证明$h$是微分同胚。

沿一条射线。设 $|u| = 1$。满足 $s \ge 0$ 且 $su \in \Omega$ 的 $[0, R)$ 的集合是一个区间 $0 < R \le \infty$。对于 $s < R$，代入 $\tau = st$ 得到
$$ h(su) = H(s) \, u , \qquad H(s) = \int_0^s \frac{d\tau}{\varphi(\tau u)} . $$
于是$H(0) = 0$，且$H'(s) = 1/\varphi(su) > 0$。我们断言：当$s \to R$时，$H(s) \to \infty$。若$R = \infty$，则结论成立，因为$1/\varphi > 1$。若$R < \infty$，则$Ru \notin \Omega$，所以$\varphi(Ru) = 0$。函数$\varphi$光滑，因此在$[0, R]$上有$\varphi(\tau u) \le C(R - \tau)$，其中$C$为某常数。$1/(C(R - \tau))$到$R$的积分发散到无穷大。因此$H$是从$[0, R)$到$[0, \infty)$的双射。由于$h$把每条射线映到自身，$h$是从$\Omega$到$\mathbb{R}^n$的双射。

*导数。* 在$0$处有$dh_0 = \lambda(0) \cdot 1$，它可逆。设$x = su$，其中$s > 0$，且设$dh_x(w) = \lambda(x) w + d\lambda_x(w) \, x = 0$。则$w$是$u$的倍数。但$dh_x(u) = H'(s) u \ne 0$，所以$w = 0$。因此$dh_x$处处可逆，由反函数定理可知$h$的逆函数是光滑的。
:::

::: corollary cor:rgeo-good-cover (存在良覆盖)
设$M$为一个带有黎曼度量的流形。$M$的每个开覆盖都可由满足$\rho \le \rho_0$中@thm:rgeo-convex条件的球$B_\rho(p)$来加细。每个这样的加细都是良覆盖：其中有限个集合的交或为空，或微分同胚于$\mathbb{R}^n$。
:::

::: proof
对每个$p \in M$，取一个球$B_\rho(p)$，满足$\rho \le \rho_0$，且该球包含在给定覆盖中的某个集合内。这些球构成一个加细。设$V$为其中有限个球的非空交，设$B$为其中一个球，并设$q \in V$。集合$V$是开的，且强凸。

由@thm:rgeo-convex的最后一部分可知，存在一个正规球$\exp_q(B_\varepsilon(0))$包含$B$，因此它也包含$V$。设$\Omega \subseteq B_\varepsilon(0) \subset T_qM$为满足$\exp_q(\Omega) = V$的开集。若$v \in \Omega$，则$t \mapsto \exp_q(tv)$，$0 \le t \le 1$，是从$q$到$\exp_q v$的唯一最短测地线。它位于$V$内，所以$tv \in \Omega$。因此$\Omega$关于$0$是星形的。由@lem:rgeo-star-shaped知，$V$微分同胚于$\Omega$和$\mathbb{R}^n$。
:::

每个流形都有黎曼度量，所以每个流形都有良覆盖。G4 用它证明了德拉姆定理（@def:drc-good-cover）。紧流形有有限良覆盖。

::: check chk:rgeo-convex
1. 圆上长度为$2\pi$的哪些开区间是强凸的？
2. 正方形环面$\mathbb{R}^2/\mathbb{Z}^2$中半径为$\frac14$的开球是强凸的吗？
3. 计算@eq:rgeo-star中的$h$，其中$\Omega = (-1, 1)$，$\varphi(x) = 1 - x^2$，定义在$\Omega$上。
:::
