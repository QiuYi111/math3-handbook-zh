---
title: 坐标中的微分
---

光滑映射把曲线映成曲线，因此也应当把切向量映成切向量。用导子来表述这一点只需一行。本节定义光滑映射的微分，证明链式法则，然后利用坐标图给每个切空间赋上坐标。结论是$\dim T_pM = n$，且在这一坐标下，微分就是 N2 的雅可比矩阵。

## 微分

::: definition def:tgt-differential (微分)
设$F \colon M \to N$是光滑映射，且$p \in M$。映射$F$在$p$处的**微分**是由下式给出的映射$dF_p \colon T_pM \to T_{F(p)}N$：
$$ dF_p(v)(f) = v(f \circ F) \qquad \text{for } v \in T_pM , \ f \in C^\infty(N) . $$ {#eq:tgt-differential}
:::

::: lean def:tgt-differential
:::

由@prop:tgt-composition可知，函数$f \circ F$在$M$上光滑，因此右边有意义。映射$dF_p(v)$关于$f$是线性的，而且它在$F(p)$处是导子：
$$ dF_p(v)(fg) = v\big( (f \circ F)(g \circ F) \big) = f(F(p)) \, dF_p(v)(g) + g(F(p)) \, dF_p(v)(f) . $$
映射$dF_p$关于$v$是线性的，因为导子的和与数乘都是逐点进行的。因此$dF_p$是切空间之间的线性映射。许多书把它记作$F_*$，并称之为推进（pushforward）。@fig:tgt-differential展示了定义背后的图景，下面的@prop:tgt-velocity-derivation将对此作出精确说明：$dF_p$把过点$p$的曲线的速度映成其像曲线的速度。

::: figure fig:tgt-differential {fig=g4-tgt-differential width=1.0}
球极投影图$\varphi_N \colon S^2 \setminus \{ N \} \to \mathbb{R}^2$的微分。(a) $S^2$上一条过点$p$的曲线$\gamma$，以及它在点$p$处切平面内的速度$\gamma'(0)$。(b) 平面上的像曲线$\varphi_N \circ \gamma$，以及它的速度$d(\varphi_N)_p\big( \gamma'(0) \big)$。
:::

::: theorem thm:tgt-chain-rule (链式法则)
设$F \colon M \to N$和$G \colon N \to P$为光滑映射，且$p \in M$。则
$$ d(G \circ F)_p = dG_{F(p)} \circ dF_p . $$ {#eq:tgt-chain-rule}
还有$d(\mathrm{id}_M)_p = \mathrm{id}_{T_pM}$。如果$F$是微分同胚，那么$dF_p$是同构，其逆为$d(F^{-1})_{F(p)}$。
:::

::: proof
对于$v \in T_pM$和$f \in C^\infty(P)$，
$$ d(G \circ F)_p(v)(f) = v(f \circ G \circ F) = dF_p(v)(f \circ G) = dG_{F(p)}\big( dF_p(v) \big)(f) . $$
恒等映射给出$d(\mathrm{id})_p(v)(f) = v(f)$。如果$F$有光滑的逆映射$F^{-1}$，就把@eq:tgt-chain-rule分别应用于$F^{-1} \circ F = \mathrm{id}_M$和$F \circ F^{-1} = \mathrm{id}_N$。
:::

::: lean thm:tgt-chain-rule
:::

与 N2 的链式法则相比，那里的证明需要估计余项。在这里，全部分析都包含在@thm:tgt-basis中，链式法则只是定义的形式推论。等到我们在坐标中计算$dF_p$时，分析又会出现。

微分在开子集上也保持相容。如果$U \subseteq M$是开集，那么$F|_U = F \circ \iota$，并且$d(F|_U)_p = dF_p \circ d\iota_p$。在@prop:tgt-open-subset的等同下，$d\iota_p$是恒等映射，因此$d(F|_U)_p = dF_p$。我们可以在点$p$周围的任意开集中计算微分。

::: corollary cor:tgt-dimension (切空间的维数) {lean="none: the proof needs the theorem on the tangent space of Euclidean space, which this library has not stated yet"}
设$M$为一个光滑$n$维流形且$p \in M$，则$\dim T_pM = n$。
:::

::: proof
设$(U, \varphi)$是点$p$处的一张光滑坐标图。由@prop:tgt-composition可知，$\varphi \colon U \to \varphi(U)$是微分同胚，因此由@thm:tgt-chain-rule可知，$d\varphi_p \colon T_pU \to T_{\varphi(p)}\varphi(U)$是同构。由@prop:tgt-open-subset可知，第一个空间是$T_pM$；由@thm:tgt-basis可知，第二个空间的维数是$n$。
:::

## 欧几里得空间之间的微分

对开集$U \subseteq \mathbb{R}^n$，我们通过@thm:tgt-basis把$T_{\mathbf{a}}U$与$\mathbb{R}^n$等同起来：向量$\mathbf{v}$代表导子$D_{\mathbf{v}}|_{\mathbf{a}}$。在这种等同下，$dF_{\mathbf{a}}$是什么？

::: proposition prop:tgt-jacobian (微分是雅可比矩阵) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
设$U \subseteq \mathbb{R}^n$和$V \subseteq \mathbb{R}^m$为开集，且$F \colon U \to V$为光滑的。则
$$ dF_{\mathbf{a}}\Big( \frac{\partial}{\partial x^j}\Big|_{\mathbf{a}} \Big) = \sum_{i=1}^m \frac{\partial F^i}{\partial x^j}(\mathbf{a}) \, \frac{\partial}{\partial y^i}\Big|_{F(\mathbf{a})} . $$ {#eq:tgt-jacobian}
因此，在坐标导子基下，$dF_{\mathbf{a}}$的矩阵是雅可比矩阵$\big( \partial F^i/\partial x^j(\mathbf{a}) \big)$，并且$dF_{\mathbf{a}}(D_{\mathbf{v}}) = D_{\mathbf{w}}$，其中$\mathbf{w} = DF(\mathbf{a})\mathbf{v}$是 N2 的全导数。
:::

::: proof
由@eq:tgt-basis可知，$\partial/\partial y^i$在$dF_{\mathbf{a}}(\partial/\partial x^j|_{\mathbf{a}})$中的系数等于它在坐标函数$y^i$上的取值。该取值为$\partial/\partial x^j|_{\mathbf{a}} (y^i \circ F) = \partial F^i/\partial x^j(\mathbf{a})$。
:::

在欧几里得空间的开集中，情况并无新意：微分就是全导数。不同之处在于，$dF_p$现在可以在每一个流形上成立。

## 坐标切向量

坐标图把$T_pM$赋予了坐标。设$(U, \varphi)$是点$p$处的一张光滑坐标图，记作$\varphi = (x^1, \dots, x^n)$，使得坐标函数$x^i$是$U$上的光滑函数。

::: definition def:tgt-coordinate-vectors (坐标切向量)
坐标图$(U, \varphi)$在$p$处的**坐标切向量**是
$$ \frac{\partial}{\partial x^i}\Big|_p = (d\varphi_p)^{-1}\Big( \frac{\partial}{\partial x^i}\Big|_{\varphi(p)} \Big) , \qquad i = 1, \dots, n . $$
它们在$p$附近的函数$f$上的作用，由该函数的局部代表的偏导数给出：
$$ \frac{\partial}{\partial x^i}\Big|_p f = \frac{\partial \hat{f}}{\partial x^i}\big( \varphi(p) \big) , \qquad \hat{f} = f \circ \varphi^{-1} . $$ {#eq:tgt-coordinate-vector}
:::

::: lean def:tgt-coordinate-vectors
:::

该公式由@eq:tgt-differential结合$F = \varphi^{-1}$得出，因为$(d\varphi_p)^{-1} = d(\varphi^{-1})_{\varphi(p)}$。由@cor:tgt-dimension及其证明可知，点$p$处的坐标切向量构成$T_pM$的一个基。每一个$v \in T_pM$都是
$$ v = \sum_{i=1}^n v(x^i) \, \frac{\partial}{\partial x^i}\Big|_p , $$ {#eq:tgt-components}
由应用$d\varphi_p$和@eq:tgt-basis可以看出这一点。数$v^i = v(x^i)$是$v$在该坐标图中的分量。

::: example ex:tgt-north-pole (北极处的坐标向量)
取$S^2$的坐标图$\varphi_S$，其中$\varphi_S(N) = \mathbf{0}$，$\varphi_S^{-1}(\mathbf{u}) = (2\mathbf{u}, 1 - s)/(1 + s)$。设$f$是$\mathbb{R}^3$上的光滑函数，考虑它在$S^2$上的限制。由@eq:tgt-coordinate-vector和链式法则，
$$ \frac{\partial}{\partial u^1}\Big|_N f = \frac{\partial}{\partial u^1} f\big( \varphi_S^{-1}(\mathbf{u}) \big) \Big|_{\mathbf{u} = \mathbf{0}} = \nabla f(N) \cdot \frac{\partial \varphi_S^{-1}}{\partial u^1}(\mathbf{0}) = \nabla f(N) \cdot (2, 0, 0) , $$
因为$\partial s/\partial u^1 = 2u^1$在$\mathbf{0}$处为零。因此$\partial/\partial u^1|_N$沿着$2\mathbf{e}_1$方向起方向导数的作用，$\partial/\partial u^2|_N$沿着$2\mathbf{e}_2$方向起方向导数的作用。它们张成@sec:tgt-velocities的平面$N^\perp$。因子$2$说明坐标图$\varphi_S$在$N$附近把长度缩小为原来的 1/$2$。
:::

## 坐标中的微分

现在设$F \colon M \to N$是光滑的，在$p$处有坐标图$(U, \varphi) = (x^j)$，在$F(p)$处有坐标图$(V, \psi) = (y^i)$，且$F(U) \subseteq V$。设$\hat{F} = \psi \circ F \circ \varphi^{-1}$。由于$F = \psi^{-1} \circ \hat{F} \circ \varphi$在$U$上成立，链式法则和@prop:tgt-jacobian给出
$$ dF_p\Big( \frac{\partial}{\partial x^j}\Big|_p \Big) = \sum_{i=1}^m \frac{\partial \hat{F}^i}{\partial x^j}\big( \varphi(p) \big) \, \frac{\partial}{\partial y^i}\Big|_{F(p)} . $$ {#eq:tgt-differential-coordinates}
用语言表述：在坐标切向量基中，$dF_p$的矩阵是局部表示的雅可比矩阵。这就是我们在实践中计算微分的方法。

::: example ex:tgt-height-differential (高度函数的微分)
由@eq:tgt-height-north可知，图表$\varphi_N$中的高度函数为$\hat{h} = (s - 1)/(s + 1)$。其偏导数为
$$ \frac{\partial \hat{h}}{\partial u^i} = \frac{2u^i (s + 1) - 2u^i (s - 1)}{(s + 1)^2} = \frac{4u^i}{(s + 1)^2} . $$
所以$dh_p\big( \partial/\partial u^i|_p \big) = 4u^i/(s + 1)^2 \cdot d/dt$，其中$d/dt$是$\mathbb{R}$的坐标向量。它只在$\mathbf{u} = \mathbf{0}$（南极点）处为零。在坐标图$\varphi_S$中，用$\hat{h} = (1 - s)/(1 + s)$作同样的计算，可知$dh$在北极处为零，且在该坐标图中其他地方不为零。
:::

::: example ex:tgt-column-differential (在单位元处的旋转群)
在@ex:tgt-column的$F(A) = A\mathbf{e}_3$中，取$I$处的 Cayley 坐标图$c$，满足$c(I) = \mathbf{0}$；再取$F(I) = N$处的坐标图$\varphi_S$。对很小的$\mathbf{w}$，有$c^{-1}(\mathbf{w}) = (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1} = I - 2\hat{\mathbf{w}} + O(\lVert \mathbf{w} \rVert^2)$。由于$\hat{\mathbf{w}}\mathbf{e}_3 = \mathbf{w} \times \mathbf{e}_3 = (w^2, -w^1, 0)$，
$$ F\big( c^{-1}(\mathbf{w}) \big) = (-2w^2, \, 2w^1, \, 1) + O(\lVert \mathbf{w} \rVert^2) , \qquad \hat{F}(\mathbf{w}) = \varphi_S\big( F(c^{-1}(\mathbf{w})) \big) = (-w^2, \, w^1) + O(\lVert \mathbf{w} \rVert^2) . $$
因此$dF_I$的矩阵是$\begin{pmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \end{pmatrix}$。它的秩为$2$，核由$\partial/\partial w^3|_I$张成。绕$z$轴旋转的曲线固定$\mathbf{e}_3$，它们的速度构成这个核。
:::

## 坐标变换

点$p$处的两张坐标图给出$T_pM$的两个基。它们之间怎样相互转换？把@eq:tgt-differential-coordinates应用于恒等映射，源上用坐标图$\varphi = (x^i)$，目标上用坐标图$\tilde{\varphi} = (\tilde{x}^j)$。其局部代表就是过渡映射$\tilde{\varphi} \circ \varphi^{-1}$。

::: proposition prop:tgt-change-of-coordinates (坐标变换法则) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
设$(x^i)$和$(\tilde{x}^j)$为点$p$处两个光滑坐标图的坐标。则
$$ \frac{\partial}{\partial x^i}\Big|_p = \sum_{j=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, \frac{\partial}{\partial \tilde{x}^j}\Big|_p , $$ {#eq:tgt-change-basis}
其中$\partial \tilde{x}^j/\partial x^i(p)$是过渡映射$\tilde{\varphi} \circ \varphi^{-1}$在$\varphi(p)$处的偏导数。$v \in T_pM$的分量发生变化如下：
$$ \tilde{v}^j = \sum_{i=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, v^i . $$ {#eq:tgt-change-components}
:::

::: proof
第一个公式是@eq:tgt-differential-coordinates，用于$M$上的恒等映射。对于第二个公式，由@eq:tgt-components得$\tilde{v}^j = v(\tilde{x}^j)$。写出$v = \sum_i v^i \, \partial/\partial x^i|_p$，并把@eq:tgt-coordinate-vector应用于$f = \tilde{x}^j$。
:::

规则@eq:tgt-change-components是@sec:tgt-velocities的第二种方式：切向量在每张坐标图中都有一组分量，这些分量按过渡映射的雅可比矩阵变换。这就是物理学中逆变向量的旧定义。

::: example ex:tgt-polar (极坐标)
在$\mathbb{R}^2$去掉一条射线后，取极坐标图$(r, \theta)$，其中$x = r\cos\theta$，$y = r\sin\theta$。由@eq:tgt-change-basis（取$(x^i) = (r, \theta)$和$(\tilde{x}^j) = (x, y)$），
$$ \frac{\partial}{\partial r} = \cos\theta \, \frac{\partial}{\partial x} + \sin\theta \, \frac{\partial}{\partial y} , \qquad \frac{\partial}{\partial \theta} = -r\sin\theta \, \frac{\partial}{\partial x} + r\cos\theta \, \frac{\partial}{\partial y} . $$
向量$\partial/\partial r$是从$\mathbf{0}$出发的单位向量，$\partial/\partial \theta$的长度为$r$，方向沿圆周。坐标向量依赖于整个坐标图，而不仅仅是它自己的坐标。在坐标图$(r, \tilde{\theta})$中，$\tilde{\theta} = \theta - r$，第一个坐标向量是$\partial/\partial r + \partial/\partial \theta$，因为沿一条$\tilde{\theta}$固定的曲线，$r$和$\theta$都以速率$1$增长。
:::

@fig:tgt-coordinate-change展示了$S^2$上同一点处的两张坐标图。球极投影图$\varphi_N$和经纬度图给出了同一平面的两个基。

::: figure fig:tgt-coordinate-change {fig=g4-tgt-coordinate-change width=0.9}
$T_pS^2$在经度$\pi/4$、纬度$\pi/6$的点$p$处的两组坐标基。向量$\partial/\partial u^1$和$\partial/\partial u^2$来自球极投影坐标图$\varphi_N$，向量$\partial/\partial \theta$和$\partial/\partial \phi$来自经度$\theta$、纬度$\phi$的坐标图。两个坐标图的网格线都经过$p$。
:::

## 曲线的速度

$M$中的光滑曲线，是开区间$J$上的光滑映射$\gamma \colon J \to M$。它的速度是$\mathbb{R}$的单位向量的像。

::: definition def:tgt-velocity (曲线的速度)
设$\gamma \colon J \to M$为光滑曲线，$t_0 \in J$。曲线$\gamma$在$t_0$处的**曲​​线速度**是
$$ \gamma'(t_0) = d\gamma_{t_0}\Big( \frac{d}{dt}\Big|_{t_0} \Big) \in T_{\gamma(t_0)}M . $$
它作用于函数的方式为 $\gamma'(t_0) f = (f \circ \gamma)'(t_0)$。
:::

::: lean def:tgt-velocity
:::

在坐标图$(x^i)$中，曲线的分量为$\hat{\gamma}^i = x^i \circ \gamma$，由@eq:tgt-differential-coordinates得$\gamma'(t_0) = \sum_i (\hat{\gamma}^i)'(t_0) \, \partial/\partial x^i|_{\gamma(t_0)}$。若$M$是$\mathbb{R}^n$的开集，这就是N1、N2中通常的速度向量。

::: proposition prop:tgt-velocity-derivation (每一个切向量都是一个速度。) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
设 $v \in T_pM$。存在一条光滑曲线 $\gamma \colon (-\delta, \delta) \to M$，满足 $\gamma(0) = p$ 和 $\gamma'(0) = v$。若 $F \colon M \to N$ 是光滑的，则 $(F \circ \gamma)'(0) = dF_p(v)$。
:::

::: proof
设$(U, \varphi)$是点$p$处的坐标图，$\hat{\mathbf{v}} = (v(x^1), \dots, v(x^n))$是$v$的分量。选取$\delta > 0$，使$\varphi(p) + t\hat{\mathbf{v}} \in \varphi(U)$对$\lvert t \rvert < \delta$成立，并令$\gamma(t) = \varphi^{-1}\big( \varphi(p) + t\hat{\mathbf{v}} \big)$。它的分量是$\hat{\gamma}^i(t) = x^i(p) + t v^i$，导数为$v^i$，所以由@eq:tgt-components得$\gamma'(0) = v$。最后一项就是链式法则：$(F \circ \gamma)'(0) = d(F \circ \gamma)_0(d/dt) = dF_p\big( \gamma'(0) \big)$。
:::

所以，@sec:tgt-velocities的第一种方式也给出$T_pM$。过$p$的两条曲线定义同一个导子，当且仅当它们的分量在某个坐标图中于$0$处有相同的导数，从而在每个坐标图中也是如此。

## 水平集

我们现在将$T_pM$与当$M$是$\mathbb{R}^N$中的一个集合时N2的切空间进行比较。包含映射$\iota \colon M \to \mathbb{R}^N$的微分是$d\iota_p \colon T_pM \to T_p\mathbb{R}^N = \mathbb{R}^N$。

::: proposition prop:tgt-level-set (导子与速度一致) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
设$M \subseteq \mathbb{R}^N$是光滑的$n$维流形，其坐标图满足@lem:smf-ambient-charts的条件。即每个逆坐标图映入$\mathbb{R}^N$都是光滑的，每个坐标图都是$\mathbb{R}^N$上开集内某个光滑映射的限制。则$d\iota_p$是单射，其像是按N2的意义$M$在@def:tangent-space-level-set的切空间$T_pM$。若$M$是光滑映射$\mathbf{G}$的水平集$\mathbf{G} = \mathbf{c}$，且$p$是$\mathbf{G}$的正则点，则这个像就是$\ker D\mathbf{G}(p)$。
:::

::: proof
设$(U, \varphi)$是点$p$处的一个坐标图，它是光滑映射$\Phi$在开集$O \supseteq U$上的限制。在坐标图$\varphi$与$\mathbb{R}^N$的恒等坐标图下，$\iota$的局部表示为$\varphi^{-1}$，因此$d\iota_p$的矩阵为$D(\varphi^{-1})(\varphi(p))$。由$\Phi \circ \varphi^{-1} = \mathrm{id}$在$\varphi(U)$上及N2的链式法则，得$D\Phi(p) \, D(\varphi^{-1})(\varphi(p)) = I_n$。所以$D(\varphi^{-1})(\varphi(p))$是一一对应的，$d\iota_p$也是一一对应的。

设$v \in T_pM$，并如@prop:tgt-velocity-derivation那样取$\gamma$。则$d\iota_p(v) = (\iota \circ \gamma)'(0)$，这是光滑曲线在$M$中沿$\mathbb{R}^N$的速度，所以它属于N2的空间。反之，设$\mathbf{w} = \mathbf{c}'(0)$，其中曲线$\mathbf{c}$在$M$中为$C^1$类，且$\mathbf{c}(0) = p$。在$0$附近，曲线保持在$U$内，且$\varphi \circ \mathbf{c} = \Phi \circ \mathbf{c}$为$C^1$类。于是$\mathbf{c} = \varphi^{-1} \circ (\varphi \circ \mathbf{c})$，而$\mathbf{w} = D(\varphi^{-1})(\varphi(p)) \, (\varphi \circ \mathbf{c})'(0)$在$d\iota_p$的像中。最后一项是N2的@prop:tangent-space-kernel。
:::

对于$S^2$，由@thm:smf-sphere的证明可知条件成立，因此$d\iota_p(T_pS^2) = \mathbf{p}^\perp$成立。从现在起，我们以这种方式将$T_pS^2$识别为平面$\mathbf{p}^\perp$，同样地，也将$S^n$以及第三章其他水平集进行识别。

## 计算微分

公式@eq:tgt-differential-coordinates给出一个算法。程序包`examples/G4/tangent`用中心差分计算导子，用局部表示的雅可比矩阵计算微分。

::: algorithm alg:tgt-derivation (用中心差分计算导子)
输入：开集$\mathbb{R}^n$上的光滑函数$f$，点$\mathbf{x}$，向量$\mathbf{v}$，步长$h > 0$。

1. 计算 $f(\mathbf{x} + h\mathbf{v})$ 和 $f(\mathbf{x} - h\mathbf{v})$。
2. 返回 $\big( f(\mathbf{x} + h\mathbf{v}) - f(\mathbf{x} - h\mathbf{v}) \big)/(2h)$。

输出：$D_{\mathbf{v}} f(\mathbf{x})$，误差为$h^2$阶。
:::

```go file=examples/G4/tangent/tangent.go region=derivation
// Derivation returns the derivation at x along v of a function f on an open set of R^n, by the central difference
// (f(x + hv) - f(x - hv))/(2h). Its error is of order h^2 for a smooth f.
func Derivation(f func(x []float64) float64, x, v []float64, h float64) float64 {
    n := len(x)
    plus := make([]float64, n)
    minus := make([]float64, n)
    for i := 0; i < n; i++ {
        plus[i] = x[i] + h*v[i]
        minus[i] = x[i] - h*v[i]
    }
    return (f(plus) - f(minus)) / (2 * h)
}
```

由泰勒定理，误差为$h^2$阶：$f(\mathbf{x} \pm h\mathbf{v})$中$h^2$阶的项在差值中抵消。测试验证了这一点。在$\mathbf{x} = (0.3, 0.7)$处，取$\mathbf{v} = (1, 2)$，对$f = e^x \cos y$，$h = 10^{-2}$和$h = 5 \cdot 10^{-3}$的误差分别为$1.603 \cdot 10^{-4}$和$4.007 \cdot 10^{-5}$，比值为$3.9999$。测试还检查了该导子满足莱布尼茨法则@eq:tgt-leibniz，在$1000$个随机点上最大偏差为$2.24 \cdot 10^{-9}$，并检查了极坐标法则@ex:tgt-polar，在$200$个随机点上。

::: algorithm alg:tgt-pushforward (图表中的微分)
输入：$M$的逆坐标图$\varphi^{-1}$，映射$F \colon M \to N$，$N$的坐标图$\psi$，点$\mathbf{x} = \varphi(p)$，切向量在$p$处的分量$\mathbf{v}$，步长$h$。

1. 构造局部表示$\hat{F} = \psi \circ F \circ \varphi^{-1}$。
2. 对$j = 1, \dots, n$，沿$\mathbf{e}_j$用@alg:tgt-derivation计算$\hat{F}$在$\mathbf{x}$处的雅可比矩阵$J$的第$j$列。
3. 返回 $J\mathbf{v}$。

输出：$dF_p(v)$在坐标图$\psi$中的分量，由@eq:tgt-differential-coordinates得到。
:::

```go file=examples/G4/tangent/tangent.go region=pushforward
// Map is a map between open sets of R^n and R^m, such as the local representative psi o F o phi^{-1} of a smooth
// map F between manifolds in the charts phi and psi.
type Map func(x []float64) []float64

// Local returns the local representative psi o F o phi^{-1} of F, from the inverse of the chart phi of the source,
// the map F on the points of the source, and the chart psi of the target.
func Local[P, Q any](phiInv func(x []float64) P, f func(p P) Q, psi func(q Q) []float64) Map {
    return func(x []float64) []float64 { return psi(f(phiInv(x))) }
}

// Jacobian returns the m x n Jacobian matrix of f at x by central differences with the step h: its column j is the
// derivation of the m coordinates of f along the coordinate vector e_j.
func Jacobian(f Map, x []float64, h float64) [][]float64 {
    n := len(x)
    m := len(f(x))
    jac := make([][]float64, m)
    for i := range jac {
        jac[i] = make([]float64, n)
    }
    e := make([]float64, n)
    for j := 0; j < n; j++ {
        e[j] = 1
        for i := 0; i < m; i++ {
            fi := func(y []float64) float64 { return f(y)[i] }
            jac[i][j] = Derivation(fi, x, e, h)
        }
        e[j] = 0
    }
    return jac
}

// Pushforward returns the differential dF_p(v) in coordinates: the Jacobian matrix of the local representative at
// the point x = phi(p), times the coordinate vector v of a tangent vector at p.
func Pushforward(f Map, x, v []float64, h float64) []float64 {
    jac := Jacobian(f, x, h)
    out := make([]float64, len(jac))
    for i, row := range jac {
        for j, a := range row {
            out[i] += a * v[j]
        }
    }
    return out
}
```

测试在本章的例子上运行该算法。对高度函数，取$\mathbf{u} = (1, 0)$，在点$(1, 0, 0)$处的微分是$(1, 0)$，与$4\mathbf{u}/(s + 1)^2$的预测一致。对映射$A \mapsto A\mathbf{e}_3$，在$I$处，其雅可比矩阵与@ex:tgt-column-differential的相同，而$\partial/\partial w^3$的推像是$\mathbf{0}$。

::: check chk:tgt-differential
1. 设$F \colon \mathbb{R}^2 \to \mathbb{R}^2$，$F(x, y) = (x^2 - y^2, 2xy)$。在基$\partial/\partial x, \partial/\partial y$下写出$dF_{(1, 1)}(\partial/\partial x)$。
2. 在极坐标中，将$\partial/\partial x$用$\partial/\partial r$和$\partial/\partial \theta$表示。
3. 曲线$\gamma(t) = \varphi_N^{-1}(t, 0)$在$t = 0$处的速度，作为$\mathbb{R}^3$中的向量，是多少？
:::
