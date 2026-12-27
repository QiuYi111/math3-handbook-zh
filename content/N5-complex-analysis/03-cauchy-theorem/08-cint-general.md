---
title: 一般形式
---

许多积分同时沿多条曲线进行，例如围成圆环的两个圆。本节给出这类曲线之和的柯西定理，其中的绕数条件可以通过计数来验证。

## 链

链是闭分段光滑曲线的形式和$\Gamma = \gamma_1 + \dots + \gamma_m$，其中一条曲线可以出现多次，$-\gamma$表示反向曲线。它的迹是$\Gamma^* = \gamma_1^* \cup \dots \cup \gamma_m^*$，且
$$ \oint_\Gamma f(z) \, dz = \sum_{k = 1}^{m} \oint_{\gamma_k} f(z) \, dz , \qquad n(\Gamma, a) = \sum_{k = 1}^{m} n(\gamma_k, a) \quad (a \notin \Gamma^*) . $$ {#eq:cint-cycle}
如果一个环在 $U$ 中，则其迹也在其中。根据 @thm:cint-index-integer，索引 $n(\Gamma, a)$ 是一个整数，在 $\mathbb{C} \setminus \Gamma^*$ 的每个连通分支上保持不变，并且在无界分支上满足 $0$。

::: theorem thm:cint-general (柯西定理（一般形式）) {lean="none: Mathlib has no cycles and no winding numbers in the plane, and no homology form of the theorem of Cauchy"}
设$U$为开集，$f$在$U$上全纯。设$\Gamma$是$U$中的链，且对每个点$a \notin U$都有$n(\Gamma, a) = 0$。则
$$ \oint_\Gamma f(z) \, dz = 0 . $$ {#eq:cint-general}
:::

第四章在圆盘的柯西积分公式之后证明了这个定理（@thm:cif-general-formula）。那里的证明依据 Dixon@dixon1971，@exr:cint-dixon对它作了详细推导。该条件说明$\Gamma$不绕任何使$f$可能不全纯的点旋转。在$U$中零同伦的闭合曲线满足该条件：对$a \notin U$，函数$1/(z - a)$在$U$上全纯，所以由@thm:cint-homotopy得$n(\gamma, a) = 0$。因此@thm:cint-general包含@thm:cint-simply-connected。

## 圆环

设$A = \{ r < |z - c| < R \}$为圆环，其中$0 \le r < R \le \infty$。设$r < \rho_1 < \rho_2 < R$，并设$\Gamma = C(c, \rho_2) - C(c, \rho_1)$。对满足$|a - c| \le r$的点$a$，两个圆关于$a$的绕数都是$1$，所以$n(\Gamma, a) = 0$。对$|a - c| \ge R$，两个绕数都是$0$。所以@thm:cint-general适用于在每个这样的$f$上全纯的$A$：
$$ \oint_{C(c, \rho_1)} f(z) \, dz = \oint_{C(c, \rho_2)} f(z) \, dz . $$ {#eq:cint-annulus}
在两个圆之间的圆环上，$n(\Gamma, a) = 1$。@fig:cint-annulus展示了两个圆以及该链的绕数。

::: figure fig:cint-annulus {fig=n5-cint-annulus width=0.45}
圆环$0.5 < |z| < 2.5$以及圆$C(0, 1)$和$C(0, 2)$。链$C(0, 2) - C(0, 1)$在两圆之间的阴影环上绕数为$1$，在圆盘$|z| < 1$内和$|z| > 2$外部绕数为$0$。所以它在圆环外的每一点处绕数为$0$，且全纯函数沿这两个圆的积分相等。
:::

这里@eq:cint-annulus也可由@thm:cint-homotopy推出。区域有多个孔洞时，一般形式就显示出它的用处。设$U = \mathbb{C} \setminus \{ -1, 1 \}$和$\Gamma = C(0, 3) - C(-1, \frac12) - C(1, \frac12)$。$\Gamma$在$-1$处的指标为$1 - 1 - 0 = 0$，在$1$处的指标为$1 - 0 - 1 = 0$。因此，在$U$上全纯的函数沿大圆的积分，等于沿两个小圆的积分之和。

## 钥匙孔

一条闭路常常可以改写成一条闭合曲线。沿半径把圆环剪开。沿外圆逆时针走，沿切口向内走，沿内圆顺时针走，再沿切口向外返回。沿切口的两段路径相互抵消。沿这条钥匙孔曲线的积分等于沿闭路$C(c, \rho_2) - C(c, \rho_1)$的积分。@fig:cint-keyhole-general把两幅图并列画出。

::: figure fig:cint-keyhole-general {fig=n5-cint-keyhole-general width=0.85 panels=2}
(a) 区域$0.4 < |z| < 2.6$中的闭路$\Gamma = C(0, 2) - C(0, 0.8)$，其中$n(\Gamma, a) = 1$在阴影圆环上，$0$在$\Gamma^*$以外的其他位置。(b) 一条钥匙孔曲线，它沿着两个圆周走，并用沿正实轴的两条线段把它们连起来，两条线段之间留着$0.12$的间隙。当间隙缩小到$0$时，两条线段上的积分相互抵消，沿钥匙孔曲线的积分趋于沿$\Gamma$的积分。
:::

间隙为正的钥匙孔曲线位于一个剪开的圆环内，这个圆环是单连通的（@chk:cint-homotopy），因此由@thm:cint-simply-connected，沿它的积分为$0$。第六章用到绕分支割线的钥匙孔曲线，那里割线两侧的积分不会相互抵消。

@thm:cint-general的条件比同伦于零弱。在$\mathbb{C} \setminus \{ -1, 1 \}$中，一条曲线先绕$-1$一圈，再绕$1$一圈，然后反向绕$-1$，最后反向绕$1$。它关于每个洞的指标都是$0$，但拓扑学表明它不是零伦的。

::: check chk:cint-general
1. 对$\Gamma = C(0, 2) + C(0, 1)$，求$n(\Gamma, a)$在以下情况下的值：$|a| < 1$、$1 < |a| < 2$和$|a| > 2$。
2. 设$f$在$0 < |z| < 1$上全纯。证明$\oint_{C(0, \rho)} f(z) \, dz$对所有$\rho \in (0, 1)$都相同。
3. 利用两个小圆$C(\pm 1, \frac12)$计算$\oint_{C(0, 3)} \frac{z \, dz}{z^2 - 1}$。
:::
