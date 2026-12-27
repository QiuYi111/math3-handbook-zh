---
title: 局部等距与覆叠
---

设$F \colon M \to N$是同维数$n$的流形之间的局部等距。它把测地线映为测地线。它不必是满射，平面中开单位圆盘的包含映射就是例子。在那里，圆盘中的测地线会停止，而它的像继续延伸。若$M$完备，这种情况就不会发生。

::: theorem thm:hori-covering (从完备流形出发的局部等距映射)
设$M$为一个非空的完备黎曼流形，设$N$为一个连通的黎曼流形，设$F \colon M \to N$为一个局部等距映射。则$N$是完备的，且$F$是从$M$到$N$的覆盖映射。
:::

::: proof
*测地线的提升。* 设$x \in M$，设$\sigma$是$N$中的测地线，且满足$\sigma(0) = F(x)$。设$v \in T_xM$是具有$dF_x v = \sigma'(0)$的向量。测地线$\gamma_v$对所有时间成立，且$F \circ \gamma_v$是$N$中的测地线，它与$\sigma$在$0$处有相同的点和相同的速度。因此$\sigma$可延拓到所有时间，$\sigma = F \circ \gamma_v$，且$\gamma_v$是$\sigma$到从$x$出发的测地线的唯一提升。所以$\exp_{F(x)}$在整个$T_{F(x)}N$上定义。
$$ F(\exp_x v) = \exp_{F(x)}(dF_x v) \qquad (v \in T_xM) . $$ {#eq:hori-lift}

*$N$是完备的，且$F$是满射。* 固定$x \in M$，令$y = F(x)$。由于$\exp_y$在$T_yN$上处处有定义，且$N$是连通的，@thm:hori-hopf-rinow可应用于单点集$y$。它说明$N$是完备的，并且$N$中的每一点都是某个$w$下的$\exp_y w$。由@eq:hori-lift，这正是$dF_x v = w$下的$F(\exp_x v)$。

*叶。* 设$q \in N$，并设$B = \exp_q(B_\varepsilon(0))$为一个正规球。对$\alpha \in F^{-1}(q)$，设$U_\alpha = \exp_\alpha(B_\varepsilon(0))$，其中球为$B_\varepsilon(0) \subset T_\alpha M$。我们证明$B$被$U_\alpha$均匀覆盖。

*每片都满射到$B$上。* 由@eq:hori-lift，$F \circ \exp_\alpha = \exp_q \circ \, dF_\alpha$。在$B_\varepsilon(0)$附近，右端是到$B$上的微分同胚，因为$dF_\alpha$把$T_\alpha M$中的球映到$T_qN$中的球。因此$\exp_\alpha$在$B_\varepsilon(0)$上是单射，并且它在该处的导数可逆。故$U_\alpha$是开集，$\exp_\alpha \colon B_\varepsilon(0) \to U_\alpha$是微分同胚，$F \colon U_\alpha \to B$也是微分同胚。

*这些纸张覆盖了$F^{-1}(B)$。* 设$F(x) \in B$。则$F(x) = \exp_q w$与$|w| < \varepsilon$相等。设$\sigma(t) = \exp_q((1 - t)w)$为从$F(x)$到$q$的测地线。它从$x$出发的提升$\tilde{\sigma}$，其终点为$\alpha = \tilde{\sigma}(1) \in F^{-1}(q)$。测地线$t \mapsto \tilde{\sigma}(1 - t)$从$\alpha$出发，速度为$|w| < \varepsilon$，并在时间$1$到达$x$。因此$x \in U_\alpha$（@fig:hori-covering）。

*这些纸片互不相交。* 设$x \in U_\alpha \cap U_\beta$，于是$x = \exp_\alpha v = \exp_\beta v'$满足$|v|, |v'| < \varepsilon$。由@eq:hori-lift得$\exp_q(dF_\alpha v) = \exp_q(dF_\beta v')$，所以$dF_\alpha v = dF_\beta v' = w$。测地线$\exp_\alpha((1 - t)v)$和$\exp_\beta((1 - t)v')$都从$x$出发，且都是$\sigma(t) = \exp_q((1 - t)w)$的提升。满足条件的提升只有一个，因此它们的终点相同：$\alpha = \beta$。
:::

::: figure fig:hori-covering {fig=g8-hori-covering width=1.0}
兰兰在证明@thm:hori-covering时，用平面覆盖平直环面。（a）球$B$上方的四张纸片。从$x$出发的$\sigma$的提升终止于$\alpha$，因此$x$位于纸片$U_\alpha$上。（b）以$q$为球心的球$B$，以及从$F(x)$到$q$的测地线$\sigma$。
:::

::: corollary cor:hori-covering-complete (完备流形的覆盖)
设$\pi \colon \tilde{M} \to M$是覆盖映射，也是局部等距映射，$M$连通，且$\tilde{M}$非空。则$\tilde{M}$完备，当且仅当$M$完备。
:::

::: proof
若$\tilde{M}$完备，则由定理可知$M$完备。设$M$完备，且$\tilde{\gamma}$是$\tilde{M}$的一条测地线，满足$\tilde{\gamma}(0) = x$。包含$\pi \circ \tilde{\gamma}$的$M$的测地线$\gamma$对所有时间有定义。由@cor:covr-path-lifting可知，它从$x$出发的提升定义在$\mathbb{R}$上。该提升是测地线，因为$\pi$是局部等距映射；它还是$\tilde{\gamma}$的延拓。
:::

所以，紧致黎曼流形的万有覆盖是完备的，其度量为@prop:rmet-covering-metric。

::: example ex:hori-hyperbolic-cylinder (双曲柱面)
对于$\lambda > 1$，映射$z \mapsto \lambda^k z$、$k \in \mathbb{Z}$是半平面$\mathbb{H}^2$在度量$(dx^2 + dy^2)/y^2$下的等距变换。商空间$C_\lambda$在@prop:rmet-covering-metric下构成一个曲面，且由@cor:hori-covering-complete可知它是完备的。在坐标$z = e^{s + i\varphi}$下，其中$s \in \mathbb{R}$和$0 < \varphi < \pi$，该度量为
$$ \frac{ds^2 + d\varphi^2}{\sin^2\varphi} , $$ {#eq:hori-cylinder}
且当$s$与$s + \log\lambda$等同起来时，出现$C_\lambda$。因此它与$S^1 \times \mathbb{R}$微分同胚。6.7 节找到了它的闭测地线。
:::

若$N$单连通，且$M$连通，则覆盖映射$M \to N$是同胚（@cor:covr-simply-connected-lift）。此时，$F$在@thm:hori-covering中是等距变换。第八章用这一点处理曲率$K \le 0$的流形的指数映射；第十章则用于常曲率的完备流形。

::: check chk:hori-coverings
1. 证明为何以一个点的形式使用@thm:hori-hopf-rinow？
2. 设$M$有两个分支。定理中的$F$在各分支上的叶数可以不同吗？
3. 若$N$不完备而$M$完备，定理是否仍成立？
:::
