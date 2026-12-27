---
title: 二阶变分
---

## 公式

设$\gamma \colon [a, b] \to M$为速度为$\ell > 0$的测地线，设$f$是$\gamma$的一个变分，如@thm:rgeo-first-variation所示：$f(0, t) = \gamma(t)$，且$f$连续，并在有限个时刻之间的各带上光滑。我们记$c_s = f(s, \cdot)$。设$V(t) = \partial_s f(0, t)$为变分场，设$Z(t) = D_s \partial_s f(0, t)$为曲线$s \mapsto f(s, t)$在$s = 0$处的加速度。两者都连续，因为在两个带之间的时刻，这条曲线对两者是相同的。沿$\gamma$的场上的撇号表示$D_t$，且$R_\gamma X = R(X, \gamma')\gamma'$。沿$\gamma$的*分段光滑场*是连续的，并在$[a, b]$的一个划分的各部分上光滑。

::: definition def:svar-index-form (指标形式)
对于沿$\gamma$的分段光滑场$V, W$，设
$$ I(V, W) = \int_a^b \big( \langle V', W' \rangle - \langle R_\gamma V, W \rangle \big) \, dt . $$ {#eq:svar-index-form}
这是**测地线的指标形式**。由@eq:jac-symmetric，它是对称且双线性的。设$\mathcal{V}$是满足$V \perp \gamma'$、$V(a) = 0$和$V(b) = 0$的沿$\gamma$的分段光滑场$V$构成的空间。
:::

对于单位场$E \perp \gamma'$，我们有$\langle R_\gamma E, E \rangle = \ell^2 K(E, \gamma')$。因此正曲率使$I$变小。

::: theorem thm:svar-second-variation (能量与长度的二阶变分)
设$V^\perp$为$V$垂直于$\gamma'$的部分。能量的**二阶变分**是
$$ \frac{d^2}{ds^2} E(c_s) \Big|_{s=0} = I(V, V) + \langle Z, \gamma' \rangle \Big|_a^b , $$ {#eq:svar-energy}
长度的二阶变分是
$$ \frac{d^2}{ds^2} L(c_s) \Big|_{s=0} = \frac{1}{\ell} \Big( I(V^\perp, V^\perp) + \langle Z, \gamma' \rangle \Big|_a^b \Big) . $$ {#eq:svar-length}
此外
$$ I(V, V) = I(V^\perp, V^\perp) + \frac{1}{\ell^2} \int_a^b \langle V', \gamma' \rangle^2 \, dt . $$ {#eq:svar-tangential}
如果$f$保持两端固定，那么含有$Z$的项是$0$。
:::

::: proof
*计划：对$|\partial_t f|^2$求两次导数，并将曲率中的$D_s$与$D_t$交换。*

*能量。* 在一条带上设$S = \partial_s f$，$T = \partial_t f$。由@eq:lcc-symmetry得$D_s T = D_t S$，由@eq:jac-commute得$D_s D_t S = D_t D_s S + R(S, T) S$。所以
$$ \tfrac12 \partial_s^2 |T|^2 = |D_s T|^2 + \langle D_s D_s T, T \rangle = |D_t S|^2 + \langle D_t D_s S, T \rangle + \langle R(S, T) S, T \rangle . $$ {#eq:svar-energy-density}
在$s = 0$处，由$R$的对称性有$\langle R(V, \gamma') V, \gamma' \rangle = -\langle R_\gamma V, V \rangle$。由于$D_t \gamma' = 0$，中间项为$\langle Z, \gamma' \rangle'$。我们对各带积分。速度$\gamma'$和$Z$连续，所以内部分界时刻的项相互抵消，从而得到@eq:svar-energy。

*长度。* 在$s = 0$附近，速度$\lambda = |T|$为正，所以它在每个闭带上光滑。由$\lambda^2 = |T|^2$得到$\lambda \, \partial_s \lambda = \langle D_t S, T \rangle$和$(\partial_s \lambda)^2 + \lambda \, \partial_s^2 \lambda = \frac12 \partial_s^2 |T|^2$。在$s = 0$处有$\lambda = \ell$，因此第一个方程给出$\partial_s \lambda = \frac{1}{\ell} \langle V', \gamma' \rangle$；结合@eq:svar-energy-density，第二个方程给出
$$ \ell \, \partial_s^2 \lambda = |V'|^2 - \frac{1}{\ell^2} \langle V', \gamma' \rangle^2 - \langle R_\gamma V, V \rangle + \langle Z, \gamma' \rangle' . $$ {#eq:svar-speed-two}
设$V = V^\perp + \varphi \gamma'$。则$V' = (V^\perp)' + \varphi' \gamma'$，且$(V^\perp)' \perp \gamma'$。所以$\langle V', \gamma' \rangle = \ell^2 \varphi'$，且
$$ |V'|^2 = |(V^\perp)'|^2 + \frac{1}{\ell^2} \langle V', \gamma' \rangle^2 . $$ {#eq:svar-split}
另外$R_\gamma \gamma' = 0$，且$R_\gamma V^\perp$与$\gamma'$正交，所以$\langle R_\gamma V, V \rangle = \langle R_\gamma V^\perp, V^\perp \rangle$。@eq:svar-speed-two的积分是@eq:svar-length，对@eq:svar-split积分得到@eq:svar-tangential。

*固定端点。* 那么$s \mapsto f(s, a)$和$s \mapsto f(s, b)$为常数，因此$Z(a) = 0$和$Z(b) = 0$。
:::

$V$的切向部分仅改变参数，因此长度不受影响。对于能量，它增加了一个永不为负的项（@eq:svar-tangential）。对于@sec:svar-opening中作用于$S^2$的推力，@eq:svar-length给出$\frac{L}{2}(\frac{\pi^2}{L^2} - 1)$。其中一半是@eq:svar-sphere-length中的系数。

::: corollary cor:svar-minimum (靠近测地线的较短曲线)
设$V$是沿测地线$\gamma$的分段光滑场，具有$V(a) = 0$、$V(b) = 0$和$I(V, V) < 0$。则对每个小的$s \ne 0$，曲线$c_s(t) = \exp(sV(t))$比$\gamma$短，且两端点相同。特别地，若$\gamma$是连接其端点的最短曲线，则$I(V, V) \ge 0$对所有这样的$V$成立。
:::

::: proof
映射$f(s, t) = \exp(sV(t))$是$\gamma$的变体，端点固定，场为$V$，如@cor:rgeo-critical的证明所示。函数$e(s) = E(c_s)$满足$e'(0) = 0$，因为$\gamma$是一条测地线，且$e''(0) = I(V, V) < 0$。因此对小的$s \ne 0$，有$e(s) < e(0)$。柯西-施瓦茨不等式给出$L(c_s)^2 \le 2(b - a) E(c_s) < 2(b - a) E(\gamma) = L(\gamma)^2$。
:::

## 在子流形上取终点

设$A$和$B$为嵌入子流形，满足$\gamma(a) \in A$和$\gamma(b) \in B$，且$\gamma$与两者都正交。设对所有$s$，有$f(s, a) \in A$和$f(s, b) \in B$。曲线$\alpha(s) = f(s, a)$在$M$中的加速度，等于它在$A$中的加速度（该加速度与$\gamma'(a)$正交）再加上$\mathrm{II}_A(\alpha', \alpha')$。在$b$处也一样。所以末端项为
$$ \langle Z, \gamma' \rangle \Big|_a^b = \langle \mathrm{II}_B(V, V), \gamma' \rangle(b) - \langle \mathrm{II}_A(V, V), \gamma' \rangle(a) . $$ {#eq:svar-ends}
若$A$和$B$是全测地的，则它们是$0$。

设$V$在分划$a = t_0 < t_1 < \dots < t_k = b$的各段上光滑，并设$\Delta V'(t_i) = V'(t_i^+) - V'(t_i^-)$为内点时刻处的跃变。在每一段上有$\langle V', W' \rangle = \langle V', W \rangle' - \langle V'', W \rangle$，因此
$$ I(V, W) = \langle V', W \rangle \Big|_a^b - \sum_{i=1}^{k-1} \langle \Delta V'(t_i), W(t_i) \rangle - \int_a^b \langle V'' + R_\gamma V, W \rangle \, dt . $$ {#eq:svar-parts}
只在起点处取$A$，并设$W(b) = 0$。对满足$V(a) \in T_{\gamma(a)}A$的雅可比场$V \perp \gamma'$，@eq:svar-length的双线性型（含末端项）再乘以$\ell$，为
$$ I(V, W) - \langle \mathrm{II}_A(V, W), \gamma' \rangle(a) = -\langle V'(a) + S_{\gamma'} V(a), W(a) \rangle . $$ {#eq:svar-focal-term}
若对所有$W(a) \in T_{\gamma(a)}A$这个量都是$0$，即若$V'(a) + S_{\gamma'} V(a) \perp T_{\gamma(a)}A$，则称场$V$是*临界的*。这正是@def:jac-focal的条件：临界场就是与$\gamma'$正交的$A$-雅可比场。

::: example ex:svar-circle (到圆周的距离)
在$\mathbb{R}^2$中，设$A$为半径为$\rho$的圆，设$\gamma$从$A$出发，沿直线运行至圆心，经过长度$b$后到达点$q$。场$V(t) = (1 - \frac{t}{b}) E$具有恒定的单位向量$E \perp \gamma'$，在$A$处与$t = 0$相切。那里$\mathrm{II}_A(E, E)$指向圆心，长度为$\frac{1}{\rho}$。因此，长度的二阶导数为$\frac{1}{b} - \frac{1}{\rho}$，当$b > \rho$成立时为负值。在圆心之后，该线段不是最短的，甚至不是从圆到$q$的所有邻近曲线中的最短路径。圆心是焦点（@ex:jac-centres）。
:::

## 零化空间

$I$在$\mathcal{V}$上的*零化空间*，是满足对所有$W \in \mathcal{V}$都有$I(V, W) = 0$的所有$V \in \mathcal{V}$组成的空间。

::: lemma lem:svar-null (指标型的零化空间)
$I$在$\mathcal{V}$上的零空间由沿$\gamma$的雅可比场$J$组成，且满足$J(a) = 0$和$J(b) = 0$。其维数等于$\gamma(b)$作为$\gamma(a)$沿$\gamma$的共轭点的重数；若它不是共轭点，则维数为$0$。
:::

::: proof
一个在两端都为零的雅可比场$J$与$0$正交，即$\gamma'$（@exr:jac-two-zeros），因此$J \in \mathcal{V}$，而@eq:svar-parts给出$I(J, W) = 0$关于$W \in \mathcal{V}$的结果。

反过来，设$V$属于零化空间，并在一个分划的各段上光滑。设$\chi \ge 0$是$[a, b]$上的光滑函数，它恰好在时刻$t_0, \dots, t_k$取$0$。场$W = \chi (V'' + R_\gamma V)$属于$\mathcal{V}$，由@eq:svar-parts得$\int \chi |V'' + R_\gamma V|^2 \, dt = 0$。所以$V$在每一段上都是雅可比场。现取$W \in \mathcal{V}$，使对$0 < i < k$有$W(t_i) = \Delta V'(t_i)$。则$\sum_i |\Delta V'(t_i)|^2 = 0$。所以$V'$没有跃变，由线性方程的唯一性，各段属于同一个雅可比场。最后一点即@def:jac-conjugate。
:::

::: check chk:svar-second
1. 在$\mathbb{R}^n$中，设$\gamma$是长度为$L$的单位速度线段，且$V = \sin\frac{\pi t}{L} E$。计算长度的二阶变分。
2. 设$V = \varphi \gamma'$，其中$\varphi(a) = \varphi(b) = 0$。$E$和$L$的二阶变分是什么？
3. 在$S^2$上，设$\gamma$从大圆$A$上正交出发，走过长度$b$后止于一点。取$V = \cos\frac{\pi t}{2b} E$。对哪些$b$，$\gamma$不是从$A$到其终点的最短路径？
:::
