---
title: 流形上的向量场
---

在N2中，$\mathbb{R}^n$的开集$U$上的向量场是映射$U \to \mathbb{R}^n$（@def:vector-field）：我们把向量$\mathbf{F}(\mathbf{p})$附加到点$\mathbf{p}$。在流形上，$p$处的向量必须属于切空间$T_pM$，而这些切空间随点而变。@def:tgt-tangent-bundle的切丛$TM$把它们汇成一个流形，所以向量场是映入$TM$的映射。

::: definition def:vff-vector-field (向量场)
设$M$是光滑流形，其切丛为$\pi \colon TM \to M$。**流形上的向量场**$M$是映射$X \colon M \to TM$，满足$\pi \circ X = \mathrm{id}_M$。因此$X$给每个点$p$指定一个切向量$X_p \in T_pM$。当$X$作为流形$M$到$TM$的映射是光滑的，它就是**光滑向量场**。$M$上的光滑向量场构成向量空间$\mathfrak{X}(M)$。
:::

::: lean def:vff-vector-field
:::

和与数乘都是逐点进行的：$(X + Y)_p = X_p + Y_p$和$(cX)_p = c X_p$。我们也可以乘以一个光滑函数：$(fX)_p = f(p) X_p$。满足$X_p = 0$的点是$X$的零点。没有零点的向量场称为处处非零的。

在坐标图$(U, (x^i))$中，每个$X_p$（其中$p \in U$）的分量由@eq:tgt-components给出：
$$ X_p = \sum_{i=1}^n X^i(p) \, \frac{\partial}{\partial x^i}\Big|_p , \qquad X^i(p) = X_p(x^i) . $$ {#eq:vff-components}
函数$X^i \colon U \to \mathbb{R}$是$X$在该坐标图中的分量函数。在$TM$的自然坐标图@eq:tgt-natural-chart中，$X$的局部表示为$\mathbf{x} \mapsto (\mathbf{x}, X^1, \dots, X^n)$，其分量写成$\mathbf{x}$的函数。因此，$X$光滑当且仅当在一个图册的每个坐标图中，它的分量函数都光滑。在$\mathbb{R}^n$的开集上，使用恒等坐标图时，光滑向量场就是N2中的光滑向量场。

## 最初的例子

::: example ex:vff-coordinate-fields (坐标向量场)
设$(U, (x^i))$是$M$的光滑坐标图。开集$U$是一个流形，$p \mapsto \partial/\partial x^i|_p$是$U$上的光滑向量场，其分量为$X^j = \delta^j_i$（对$j = 1, \dots, n$）。它就是坐标向量场$\partial/\partial x^i$。由@eq:vff-components，$U$上的每个向量场都是$X = \sum_i X^i \, \partial/\partial x^i$。坐标向量场只定义在$U$上，它能否延拓到$U$之外，是一个真正的问题。在$S^2$上，坐标图$\varphi_N$的向量场$\partial/\partial u^1$可以延拓为整个$S^2$上的光滑向量场，它在北极的值为$0$，如@exr:vff-stereographic-coordinate所示。
:::

::: example ex:vff-circle (圆的旋转场)
在$S^1$上，设$\partial_\theta|_p$为曲线$t \mapsto (\cos(\theta + t), \sin(\theta + t))$在$0$处的速度，其中$p = (\cos\theta, \sin\theta)$，如@ex:tgt-circle-bundle所示。在每个角度坐标图中，该向量场都是坐标向量场$\partial/\partial\theta$，其分量为$1$。所以$\partial_\theta$是$S^1$上的无零点光滑向量场。把它看作$\mathbb{R}^2$中的向量，它在$(x, y)$处为$(-y, x)$，即@fig:vff-odd-sphere中面板（a）的向量场。
:::

$\mathbb{R}^N$中流形上的许多向量场来自$\mathbb{R}^N$中的向量场。设$M \subseteq \mathbb{R}^N$是嵌入子流形（@def:sie-embedded-submanifold）。由@prop:sie-tangent-subspace，每个$T_pM$都是$T_p\mathbb{R}^N = \mathbb{R}^N$的子空间，即$M$中过$p$的曲线的速度构成的空间。

::: proposition prop:vff-restriction (限制周围空间中的向量场) {lean="none: this library has not stated it yet"}
设$M \subseteq \mathbb{R}^N$为嵌入子流形，设$V \colon W \to \mathbb{R}^N$为定义在开集$W \supseteq M$上的光滑向量场，且对每个$p \in M$有$V(p) \in T_pM$。则$p \mapsto V(p)$是定义在$M$上的光滑向量场。
:::

::: proof
设$\varphi$是$M$的坐标图，其逆为$\psi = \varphi^{-1} \colon U' \to M \subseteq \mathbb{R}^N$。那么$\psi$映入$\mathbb{R}^N$且光滑；$d\psi$把$\partial/\partial u^i$映到$D\psi$的第$\partial\psi/\partial u^i$列。这些列是$T_{\psi(\mathbf{u})}M$的一组基，所以$D\psi(\mathbf{u})$的秩为$n$。向量$V(\psi(\mathbf{u}))$属于这个切空间，所以$V(\psi(\mathbf{u})) = D\psi(\mathbf{u}) \, \mathbf{c}(\mathbf{u})$对唯一的$\mathbf{c}(\mathbf{u}) \in \mathbb{R}^n$成立，具体为
$$ \mathbf{c}(\mathbf{u}) = \big( D\psi^{\mathsf T} D\psi \big)^{-1} D\psi^{\mathsf T} \, V(\psi(\mathbf{u})) . $$
矩阵$D\psi^{\mathsf T} D\psi$可逆，因为$D\psi$的秩为$n$。所以$\mathbf{c}$光滑，它的分量就是该向量场在坐标图$\varphi$中的分量函数。
:::

::: example ex:vff-sphere-rotation (球面的旋转场)
设在$\mathbb{R}^3$上取$Z(x, y, z) = (-y, x, 0)$。在$p \in S^2$处有$p \cdot Z(p) = -xy + yx = 0$，所以$Z(p)$属于$T_pS^2 = p^\perp$。由@prop:vff-restriction，$Z$是$S^2$上的光滑向量场，即图@fig:vff-opening面板（a）中的向量场。该场向量的长度为$\sqrt{x^2 + y^2}$，所以它唯一的零点就是两极$(0, 0, \pm 1)$。同样，$X(x, y, z) = (0, -z, y)$和$Y(x, y, z) = (z, 0, -x)$是$S^2$上的向量场，分别使球面绕$x$轴和$y$轴旋转。
:::

::: example ex:vff-torus-fields (环面上的常向量场)
设$T^2$是旋转环面@eq:smf-torus，使用@ex:smf-torus的角度坐标图。任意两个角度坐标图在每个角度上相差$2\pi$的整数倍的平移，其雅可比矩阵是单位矩阵。因此对常数$a$和$b$，向量场$a \, \partial/\partial u + b \, \partial/\partial v$在每个角度坐标图中都相同，是$T^2$上的光滑向量场。若$(a, b) \ne (0, 0)$，它没有零点。@fig:vff-opening的面板（b）显示了情形$a = 1$，$b = \frac12$。作为$\mathbb{R}^3$中的向量，它是$a \, \mathbf{x}_u + b \, \mathbf{x}_v$。
:::

## 奇数维球面上的无零点向量场

圆和环面上都有无零点的向量场。每个奇数维球面上也有。

::: proposition prop:vff-odd-spheres (奇数维球面) {lean="none: this library has not stated it yet"}
在$S^{2n - 1} \subseteq \mathbb{R}^{2n}$上的向量场
$$ X(x_1, x_2, \dots, x_{2n - 1}, x_{2n}) = (-x_2, x_1, \dots, -x_{2n}, x_{2n - 1}) $$ {#eq:vff-odd-field}
是光滑向量场，且每一点处都有$\lVert X(p) \rVert = 1$。特别地，它没有零点。
:::

::: proof
映射$X$在$\mathbb{R}^{2n}$上是线性的，因此光滑。在$p \in S^{2n - 1}$处，$p \cdot X(p)$中的项成对抵消，$-x_1 x_2 + x_2 x_1 = 0$等等。所以$X(p) \in p^\perp = T_pS^{2n - 1}$，从而可以应用@prop:vff-restriction。$X(p)$的长度等于$p$的长度，即$1$。
:::

令$z_k = x_{2k - 1} + i x_{2k}$，则向量场@eq:vff-odd-field是$\mathbb{C}^n$上乘以$i$的乘法。对于$n = 1$，它是圆的旋转场。对于$n = 2$，它是$S^3$上的向量场$(-x_2, x_1, -x_4, x_3)$，我们称之为霍普夫向量场。它的曲线是圆$t \mapsto e^{it} z$，即@prop:sie-hopf-map中霍普夫映射的纤维。@fig:vff-odd-sphere在$S^3$的球极投影中画出这些曲线，在那里它们成为相互套连的圆。

::: figure fig:vff-odd-sphere {fig=g4-vff-odd-sphere width=1.0}
（a）$S^1$的旋转场，即@eq:vff-odd-field中$n = 1$的情形。（b）$S^3$上的霍普夫向量场，即$n = 2$的情形，从$(0, 0, 0, 1)$球极投影到$\mathbb{R}^3$后画出。箭头沿五个圆$t \mapsto e^{it}z$分布。这些圆两两套连。
:::

在偶数维球面上，这个想法不成立，因为$\mathbb{R}^{2n + 1}$是奇数维的，不能看成复空间。G3证明了$S^2$上的每一个场都有零点；本章最后一节回顾这个定理，第10章将证明每个偶数维球面上的场都有零点。

## 作为导子的向量场

切向量在一点上对函数进行求导。场则同时在所有点上对函数进行求导。对于$f \in C^\infty(M)$定义函数
$$ (Xf)(p) = X_p f . $$ {#eq:vff-xf}
在图表中，@eq:vff-components与$\partial/\partial x^i$的定义给出$Xf = \sum_i X^i \, \partial \hat{f}/\partial x^i$，其中$\hat{f} = f \circ \varphi^{-1}$及其偏导数在$\varphi(p)$处求值。在$S^2$上，对@ex:vff-sphere-rotation的旋涡场作用于$f(x, y, z) = x$得到$Zf = -y$。当赤道上的一个点$(\cos\theta, \sin\theta)$转向$(\cos(\theta + t), \sin(\theta + t))$时，其第一个坐标在$t = 0$处的导数为$-\sin\theta = -y$。

::: proposition prop:vff-derivation (场是导子。) {lean="none: this library has not stated it yet"}
设$X$是定义在$M$上的光滑向量场。

1. 对于$f \in C^\infty(M)$，函数$Xf$是光滑的。映射$f \mapsto Xf$在$C^\infty(M)$上是线性的，并满足$X(fg) = f \, Xg + g \, Xf$。
2. 反之，设$D \colon C^\infty(M) \to C^\infty(M)$为线性且满足$D(fg) = f \, Dg + g \, Df$。则对每个$f$，存在唯一的光滑向量场$X$满足$Xf = Df$。
:::

::: proof
1. 在坐标图中，$Xf = \sum_i X^i \, \partial \hat{f}/\partial x^i$是若干个光滑函数乘积的和。$fg$的规则在每一点处是@eq:tgt-leibniz。
2. 对于$p \in M$，映射$X_p f = (Df)(p)$是线性的，并满足$X_p(fg) = f(p) X_p g + g(p) X_p f$。因此$X_p$是$p$处的导数，是一个$T_pM$的向量。这定义了$X$，且由于对每个$f$都给出了$X_p f$，故其唯一。为看到$X$是光滑的，取一个坐标系$(U, (x^i))$和一点$q \in U$。由@lem:tgt-bump可知，存在一个$\beta \in C^\infty(M)$，其支撑在$U$内，在$q$的邻域$U_0$上等于$1$。函数$\beta x^i$通过$0$延拓为$M$上的光滑函数。对于$p \in U_0$，函数$\beta x^i$在$p$附近与$x^i$一致，因此由@prop:tgt-local可知分量$X^i(p) = X_p(x^i)$等于$X_p(\beta x^i) = D(\beta x^i)(p)$。该分量在$p$处光滑，所以分量在$q$附近光滑。
:::

因此，我们可以把一个光滑向量场看作代数$C^\infty(M)$的导子，并把二者都记作$X$。这个观点给出了@sec:vff-bracket的李括号。

::: check chk:vff-fields
1. $(x, y, z) \mapsto (y, -x, 1)$是否在每一点都与$S^2$相切？$(x, y, z) \mapsto (-z, 0, x)$呢？
2. 把环面@eq:smf-torus上的场$\partial/\partial u$写成$\mathbb{R}^3$中的向量，并求它的长度。
3. 对于@ex:vff-sphere-rotation上的场$Z$，计算$f(x, y, z) = xy$和$Zf$。
:::
