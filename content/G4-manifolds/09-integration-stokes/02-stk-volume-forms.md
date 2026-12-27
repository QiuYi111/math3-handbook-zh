---
title: 体积形式与边界定向
---

$S^2$的面积形式$\omega_p(v, w) = \det(p, v, w)$（@eq:dfm-area-form）在$T_pS^2$的基$(v, w)$上是正的，当且仅当从外部看该基按逆时针方向旋转。因此，一个处处非$0$的形式同时记录了每一点的外向定向。本节证明每个定向都来自这样的形式，然后为流形的边界定向。

## 体积微元

::: definition def:stk-volume-form (体积微元)
流形$M$（维数为$n \ge 1$）上的一个**体积形式**是一个$n$-形式$\mu \in \Omega^n(M)$，它在每一点$p$处都满足$\mu_p \ne 0$。若对$M$的一个定向，每个正基$T_pM$都满足$\mu_p(v_1, \dots, v_n) > 0$，则称它对该定向为正。
:::

::: lean def:stk-volume-form
:::

在图表中，$\mu = f \, dx^1 \wedge \dots \wedge dx^n$与$f = \mu(\partial_1, \dots, \partial_n)$和$f \ne 0$。在$S^2$处，面积形式为$\sin\varphi \, d\varphi \wedge d\theta$（在球面坐标系中为@eq:dfm-area-spherical），具有$\sin\varphi > 0$，且在图表$\varphi_N$中为$-4(1 + u^2 + v^2)^{-2} \, du \wedge dv$（@eq:dfm-area-stereo）。因此，球面坐标图$(\varphi, \theta)$对向外方向为正，而$\varphi_N$为负。

::: theorem thm:stk-volume-form-orientable (体积形式与定向) {lean="none: this library has orientations and volume forms, but not this result"}
一个$M$（维数为$n \ge 1$，可有边界也可无边界）可定向，当且仅当它存在体积形式。每个体积形式恰好对一个定向为正；两个体积形式对同一定向为正，当且仅当它们的商是一个正函数。
:::

::: proof
设$\mu$为体积形式。在每个$p$处，选取$T_pM$的定向，使其正基满足$\mu_p > 0$。设$(U, x)$为坐标图，且$U$连通。则$f = \mu(\partial_1, \dots, \partial_n)$在$U$上无零点，因此符号不变。所以，当$f > 0$时该坐标图为正，当$f < 0$时为负，且逐点定向是连续的。凡使$\mu$为正的定向，在每一点都与该定向相同。若$\nu$是第二个体积形式，则$\nu = g \mu$，其中$g = \nu(\partial_1, \dots, \partial_n) / f$是光滑函数，并且$\nu$对同一定向为正，当且仅当$g > 0$。

反之，设$M$有定向。用定义域连通的坐标图$(U_\alpha, x_\alpha)$覆盖$M$，每张图为正或为负，符号为$\epsilon_\alpha = \pm 1$，并设$\{\rho_\alpha\}$为单位分解，满足$\operatorname{supp} \rho_\alpha \subseteq U_\alpha$（@thm:pou-partition-exists）。令
$$ \mu = \sum_\alpha \epsilon_\alpha \rho_\alpha \, dx_\alpha^1 \wedge \dots \wedge dx_\alpha^n , $$ {#eq:stk-volume-glue}
其中每一项在$U_\alpha$之外都延拓为$0$。该和是局部有限的，因此$\mu$是光滑的。设$(v_1, \dots, v_n)$为$T_pM$的基。每一项给出$\epsilon_\alpha \rho_\alpha(p) \det(dx_\alpha^i(v_j)) \ge 0$，而满足$\rho_\alpha(p) > 0$的项给出正值。至少有一项满足条件，因为$\rho_\alpha(p)$加起来等于$1$。所以$\mu_p(v_1, \dots, v_n) > 0$，从而$\mu$是体积形式。
:::

环面$T^2$具有来自角度坐标图的体积形式$d\theta \wedge d\varphi$。开莫比乌斯带没有体积形式，见@prop:stk-mobius。

## 保持定向的映射

::: definition def:stk-orientation-preserving (保持定向的映射)
设$M$和$N$是同维数的定向流形，$F \colon M \to N$是局部微分同胚。若每个$dF_p$都把$T_pM$的正基映为$T_{F(p)}N$的正基，则称$F$是**保定向的**；若它把正基映为负基，则称它是反定向的。
:::

::: lean def:stk-orientation-preserving
:::

若$\mu$是$N$上的正体积形式，则由拉回的定义，$F$保定向，当且仅当$F^*\mu$在$M$上为正。对于$\mathbb{R}^n$中开集之间的映射，这由@prop:dfm-top-pullback可知就是雅可比行列式的符号。坐标图为正，当且仅当它作为映到$\mathbb{R}^n$的映射保定向。$S^n$的对跖映射在$n$为奇数时保持外向定向，在$n$为偶数时反转定向，见@sec:stk-orientation。

## 定向二重覆盖

一个不能定向的流形有一个两叶的覆叠，该覆叠可以定向。覆叠中的一个点是$M$上的一个点与其切空间的两种定向之一。

::: definition def:stk-orientation-cover (定向二重覆盖)
设$M$为维数为$n \ge 1$的流形。它的**定向二重覆叠**是满足以下条件的点对$(p, o)$组成的集合$\widetilde{M}$：$p \in M$，且$o$是$T_pM$的定向；映射为$\pi(p, o) = p$。对$M$的每个坐标图$(U, x)$，两个集合$U^\pm = \{(p, \pm o_x(p)) : p \in U\}$是$\widetilde{M}$上的坐标图$x \circ \pi$的定义域，其中$o_x(p)$是坐标基的类。
:::

::: lean def:stk-orientation-cover
:::

::: proposition prop:stk-double-cover (定向二重覆盖) {lean="none: this library has the orientation double cover as a set, but not its smooth structure"}
@def:stk-orientation-cover的这些坐标图在$\widetilde{M}$上构成一个光滑图册，并随之给出 Hausdorff、第二可数的拓扑。映射$\pi$是满射且局部微分同胚，每点有两个原像。在$(p, o)$处的切空间取使$d\pi$映到$o$的定向，这给出$\widetilde{M}$的定向。
:::

::: proof
在$U^+$上的坐标图$x \circ \pi$和在$V^+$上的坐标图$y \circ \pi$相交于满足$o_x(p) = o_y(p)$的点$(p, o_x(p))$的集合。这是$U \cap V$中坐标变换$y \circ x^{-1}$的行列式为正的部分，它是开集，并且在那里$\widetilde{M}$的两个坐标图之间的变换就是$y \circ x^{-1}$。其他情形相同。因此这些坐标图构成光滑图册，并且$\pi$在这些坐标图中是局部微分同胚。$\widetilde{M}$中位于同一个$p$上方的两个不同点分别属于不相交的集合$U^+$和$U^-$；位于$M$的不同点上方时，这些点可由$M$的开集的原像分开。$M$的可数图册给出$\widetilde{M}$的可数图册。最后，在$U^+$上的坐标图$x \circ \pi$把$(p, o_x(p))$处的给定定向映为坐标定向$o_x(p)$，因此它是正坐标图。在$U^-$上，改变第一个坐标的符号后，该坐标图变为正。
:::

若$M$有定向，则$\widetilde{M}$是$M$的两个副本，每个定向对应一个。值得关注的是其他情形。

::: example ex:stk-projective-cover ($\mathbb{R}P^2$的覆叠)
映射$p \mapsto (\pi(p), d\pi_p(o_p))$（其中$o_p$是$T_pS^2$的外向定向）是从$S^2$到$\mathbb{R}P^2$的定向二重覆叠的微分同胚。它是一一的，因为$a$反转定向：点$p$和$-p$在$\pi(p)$处给出两种不同的定向。在坐标图中它就是$\pi$本身，因此是局部微分同胚。所以@def:stk-orientation-cover的覆叠是球面，对跖映射交换它的两叶。
:::

对于莫比乌斯带$E_1$，覆叠是圆柱面$S^1 \times \mathbb{R}$，它绕过带子两次，如@fig:stk-double-cover所示。带上的点$[t, v]$带有的定向来自$(t, v)$处的$(\partial_t, \partial_v)$，这与带上带相反定向的点$[t + 2\pi, -v]$相同，因此覆叠是平面在$(t, v) \sim (t + 4\pi, v)$下的商。

::: figure fig:stk-double-cover {fig=g4-stk-double-cover width=1.0}
莫比乌斯带的定向二重覆叠。(a) 带子，以及其中心圆和一个小转向圆；小转向圆绕一圈后反向回来。(b) 其上的圆柱面，角度$t \in [0, 4\pi]$。所标记的弧$t \in [0, 2\pi]$和$t \in [2\pi, 4\pi]$都覆盖整个带子，而转向圆在圆柱面上保持其方向。
:::

## 边界定向

在闭单位圆盘上，边界圆通常取逆时针方向，圆盘在左侧。在圆环$1 \le |x| \le 2$上，外圆取逆时针方向，内圆取顺时针方向。一条规则同时给出两者。

设$M$有边界，且设$p \in \partial M$。若在某边界坐标图中$dx^n(v) < 0$，且取值落在半空间$\mathbb{H}^n = \{x^n \ge 0\}$（@def:smf-half-space）内，则称向量$v \in T_pM$指向外。这与边界坐标图的选择无关，因为坐标变换把$\partial \mathbb{H}^n$映到自身，也把内部映到内部，所以在边界上$\partial y^n / \partial x^n > 0$。

::: definition def:stk-boundary-orientation (边界定向) {lean="none: the definition uses the smooth structure of the boundary, which Mathlib does not have"}
设$M$是维数为$n \ge 1$的带边界定向流形。$\partial M$的**边界定向**规定：$T_p\partial M$的基$(v_1, \dots, v_{n-1})$为正基，当且仅当$(N, v_1, \dots, v_{n-1})$（其中外向向量为$N$）是$T_pM$的正基。若$n = 1$，则边界点取符号$+1$，当外向向量是$T_pM$的正基；否则取符号$-1$。
:::

简言之，外向法向量排在最前面。两个外向向量之差是一个正倍数加上$\partial M$的一个切向量，因此该规则与$N$的选取无关。在$[a, b]$上取$\partial_t$的定向时，点$b$得$+1$，点$a$得$-1$。对于闭圆盘，在$p = (1, 0)$处外向向量为$e_1$，且$(e_1, e_2)$为正，所以$e_2$为正：圆周取逆时针方向。在圆环的内圆上，在$(1, 0)$处外向向量为$-e_1$，且$(-e_1, -e_2)$为正，所以圆周取顺时针方向。@fig:stk-boundary画出了这些规则。

::: figure fig:stk-boundary {fig=g4-stk-boundary width=1.0}
外向法向量在前。(a) 闭圆盘：在每个边界点，外向法向量$N$与正切向量$v$组成逆时针的定向对。(b) 圆环：外圆取逆时针方向，内圆取顺时针方向，两种情况下区域都在左侧。(c) 实心圆柱：在顶面，从上方看边界定向为逆时针；在底面，从上方看为顺时针；在侧面，从外部看为逆时针。
:::

边界定向是连续的。设$(U, x)$是正边界坐标图。在边界点处，$-\partial_n$指向外，且$(-\partial_n, \partial_1, \dots, \partial_{n-1})$由$(\partial_1, \dots, \partial_n)$经$n - 1$次对换和一次变号得到。因此$\partial M$的坐标图$(x^1, \dots, x^{n-1})$在每点处的符号为$(-1)^n$。特别地，
$$ \partial \mathbb{H}^n = \mathbb{R}^{n-1} \text{ with the sign } (-1)^n . $$ {#eq:stk-half-space-boundary}
对于带有乘积定向的$M \times [0, 1]$，若$\partial_t$放在最后，则外向向量在$t = 1$处为$\partial_t$，在$t = 0$处为$-\partial_t$。因此当$\dim M = m$时$\partial(M \times [0, 1]) = (-1)^{m} (M \times \{1\} - M \times \{0\})$；而对于$[0, 1] \times M$，它是$M \times \{1\}$减去$M \times \{0\}$，不带符号。

::: proposition prop:stk-boundary-sphere (球面作为边界) {lean="none: the statement uses the boundary orientation, which this library has not defined yet"}
$S^{n-1} = \partial \bar B^n$的边界定向，对于闭球的标准定向而言，是$S^{n-1}$由@sec:stk-orientation的外法向量所确定的定向。
:::

::: proof
在$p \in S^{n-1}$处，向量$p$指向球体外部。若基$(v_1, \dots, v_{n-1})$为$T_pS^{n-1}$的正向基，当且仅当$(p, v_1, \dots, v_{n-1})$是$\mathbb{R}^n$的正基，则这就是外法向量的定义。
:::

::: check chk:stk-volume-forms
1. $x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$是$\mathbb{R}^3$上的体积形式吗？在$S^2$上，经过包含映射的拉回后呢？
2. 将条带$[0, 1] \times \mathbb{R}$沿$(\partial_t, \partial_v)$方向定位。它的两条边界线分别朝哪个方向延伸？
3. 证明映射$(x, y, z) \mapsto (x, y, -z)$作用在$S^2$上会反转外向定向。
:::
