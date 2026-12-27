---
title: 相关场与前推
---

光滑映射$F \colon M \to N$通过它的微分把切向量向前推。它并不总能把向量场映成向量场：两个点的像若相同，它们在该点的像就可能给出两个不同的向量；不在像中的点则一个向量也得不到。因此我们关心：什么时候$N$上的一个场与$M$上的一个场相匹配？

::: definition def:vff-related (相关场)
设$F \colon M \to N$光滑，并设$X$和$Y$分别是$M$和$N$上的光滑向量场。则称$X$与$Y$由$F$**相关联**，或称它们是$F$-相关的，当
$$ dF_p(X_p) = Y_{F(p)} \qquad \text{for all } p \in M . $$ {#eq:vff-related}
:::

::: lean def:vff-related
:::

::: example ex:vff-related-circle (直线与圆)
设$F \colon \mathbb{R} \to S^1$，$F(t) = (\cos t, \sin t)$。映射的微分把$t$处的$d/dt$送到$t$处曲线$F$的速度，即$F(t)$处的$\partial_\theta$。因此$d/dt$与@ex:vff-circle的旋转场$\partial_\theta$是$F$-相关的。场$t \, d/dt$不与$S^1$上的任何场相关，因为$0$和$2\pi$的像相同，但$d F(t\, d/dt)$在前一点处为$0$，在后一点处为$2\pi \, \partial_\theta$。
:::

包含映射$\iota \colon S^2 \to \mathbb{R}^3$给出了第二个例子。由@prop:vff-restriction可知，域$Z = (-y, x, 0)$限制到$\mathbb{R}^3$上成为$S^2$上的域；以$d\iota$作为@prop:sie-tangent-subspace的等同方式，这两个域是$\iota$相关的。

::: lemma lem:vff-related-functions (函数上的相关域) {lean="none: this library has not stated it yet"}
$X$ 和 $Y$ 恰好在 $F$ 相关当且仅当 $X(f \circ F) = (Yf) \circ F$ 对每个 $f \in C^\infty(N)$ 成立。
:::

::: proof
在$p$处，左边由$X_p(f \circ F) = dF_p(X_p) f$给出，依据是@def:tgt-differential；右边是$Y_{F(p)} f$。在$F(p)$处的两个切向量，当且仅当它们在所有光滑函数上取值相同时才相等。
:::

## 推前

如果$F$是微分同胚，那么$N$上的每个点都是$M$中唯一一点的像，并且$M$上的每个场都在$N$上有一个对应场。

::: definition def:vff-pushforward (向量场的推前)
设$F \colon M \to N$为一个微分同胚，$X$是定义在$M$上的光滑向量场。向量场$X$在$F$下的**推前**是定义在$N$上的场$F_*X$，其满足
$$ (F_*X)_q = dF_{F^{-1}(q)}\big( X_{F^{-1}(q)} \big) . $$ {#eq:vff-pushforward}
:::

::: lean def:vff-pushforward
:::

作为一张地图$N \to TN$，$F_*X = dF \circ X \circ F^{-1}$是光滑映射的复合，由@prop:tgt-global-differential构成。因此$F_*X$是光滑的。它是$N$上唯一与$X$$F$相关的场。在函数上，@lem:vff-related-functions给出$(F_*X)f = \big( X(f \circ F) \big) \circ F^{-1}$。在坐标图中，$F_*X$在$F(p)$处的分量是$F$的局部表示的雅可比矩阵作用于$X$在$p$处分量的结果。

## 相关领域具有相关的流动。

::: proposition prop:vff-related-flows (相关流场) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
设$F \colon M \to N$为光滑函数，设$X$在$M$上与$Y$在$N$上$F$相关，其流分别为$\theta$和$\psi$。

1. 如果$\gamma$是$X$的积分曲线，那么$F \circ \gamma$是$Y$的积分曲线。
2. 对于每个$t$，$F(M_t) \subseteq N_t$与$\psi_t \circ F = F \circ \theta_t$在$M_t$上成立。
3. 如果$F$是微分同胚，那么$F_*X$的流是$\psi_t = F \circ \theta_t \circ F^{-1}$。
:::

::: proof
1. 由@thm:tgt-chain-rule和@eq:vff-related得$(F \circ \gamma)'(t) = dF\big( \gamma'(t) \big) = dF\big( X_{\gamma(t)} \big) = Y_{F(\gamma(t))}$。
2. 设 $p \in M$。由第1项可知，$F \circ \gamma_p$是$Y$在$J_p$上的积分曲线，且起始于$F(p)$。由@thm:vff-integral-curves知，$J_p \subseteq J_{F(p)}$和$F(\gamma_p(t)) = \gamma_{F(p)}(t)$对$t \in J_p$成立。
3. 将第2项应用于$F$，使用$X$和$F_*X$。然后将其应用于$F^{-1}$，使用$F_*X$和$X$，它们是$F^{-1}$相关的。这两个包含关系得到$F(M_t) = N_t$。
:::

## 图表中的旋转场

球面@eq:smf-stereographic的球极投影坐标卡$\varphi_N(x, y, z) = (x, y)/(1 - z)$是把$S^2 \setminus \{N\}$映到$\mathbb{R}^2$上的微分同胚。它不改变$z$，并且与绕$z$轴的旋转可交换：
$$ \varphi_N(R_t \, p) = \frac{1}{1 - z} \begin{pmatrix} x\cos t - y\sin t \\ x\sin t + y\cos t \end{pmatrix} = \rho_t \, \varphi_N(p) , $$
其中$\rho_t$是平面旋转角度$t$得到的旋转。由@prop:vff-related-flows可知，场$(\varphi_N)_*Z$的流是$\rho_t$，因此它是平面的旋转场：
$$ (\varphi_N)_* Z = -u^2 \, \frac{\partial}{\partial u^1} + u^1 \, \frac{\partial}{\partial u^2} . $$ {#eq:vff-stereographic-rotation}
直接计算也得到同样的结果：$\varphi_N$的微分把$(-y, x, 0)$映为$(-y, x)/(1 - z) = (-u^2, u^1)$，因为沿该向量的方向导数不改变$z$。@fig:vff-stereographic-rotation画出了四条纬线及其像，即绕原点的圆。南半球的纬线圆落入单位圆内，北半球的纬线圆则落在单位圆外。$Z$在南极的零点，对应平面场在原点的零点。

::: figure fig:vff-stereographic-rotation {fig=g4-vff-stereographic-rotation width=1.0}
(a) 沿四条纬线的旋转场$Z$（位于$S^2$上），纬度为$-50°$、$-20°$、$10°$和$35°$。(b) 它们在坐标卡$\varphi_N$下的像：绕原点的圆及场$(-u^2, u^1)$，颜色与(a)相同。纬度$v$处的圆半径为$\cos v/(1 - \sin v)$。
:::

同样的计算对每个以过$N$的直线为旋转轴的旋转都成立，而对其他旋转不成立。对于绕$x$轴的旋转场，经$\varphi_N$推前得到的是平面上的场，它在$(\pm 1, 0)$处有零点，这些零点是固定点$(\pm 1, 0, 0)$的像。它的曲线是绕这些零点的圆，再加上一条直线，如@exr:vff-stereographic-x要求你证明的那样。

::: check chk:vff-related
1. 设$F(x) = 2x$在$\mathbb{R}$上。求$F_*(d/dx)$和$F_*(x \, d/dx)$。
2. 设$F \colon \mathbb{R}^2 \to \mathbb{R}$，$F(x, y) = x$。$\partial/\partial x + y \, \partial/\partial y$是否与$d/dx$关于$F$相关？
3. $S^2$的赤道在$\varphi_N$下的像是什么？
:::
