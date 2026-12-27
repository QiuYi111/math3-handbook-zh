---
title: 指数映射
---

从点$\mathbf{p}$出发，测地线向各个方向出发。如果沿每条测地线走时间$1$，就得到一个从$\mathbf{p}$处的切平面到曲面的映射。在$\mathbf{0}$附近，它是微分同胚，并给出以$\mathbf{p}$为中心的坐标，在这些坐标中径向测地线就是坐标线。在这个坐标系中，第一基本形式尽可能简单。

## 定义

::: definition def:geo-exponential-map (指数映射)
设$\mathbf{p} \in S$。对$\mathbf{w} \in T_{\mathbf{p}}S$，若满足$\boldsymbol{\gamma}_{\mathbf{w}}(0) = \mathbf{p}$和$\boldsymbol{\gamma}_{\mathbf{w}}'(0) = \mathbf{w}$的测地线$\boldsymbol{\gamma}_{\mathbf{w}}$定义在$[0, 1]$上，则$\mathbf{p}$处的**指数映射**为
$$ \exp_{\mathbf{p}}(\mathbf{w}) = \boldsymbol{\gamma}_{\mathbf{w}}(1) . $$ {#eq:geo-exp}
:::

::: lean def:geo-exponential-map
:::

由@thm:geo-existence的第4部分，$\exp_{\mathbf{p}}(t\mathbf{w}) = \boldsymbol{\gamma}_{t\mathbf{w}}(1) = \boldsymbol{\gamma}_{\mathbf{w}}(t)$。所以从$\mathbf{0}$到$\mathbf{w}$的线段的像是从$\mathbf{p}$出发、初速度为$\mathbf{w}$的测地线，延续到时间$1$。它的长度是$\lVert \mathbf{w} \rVert$，因为该测地线速度恒为$\lVert \mathbf{w} \rVert$。这个映射把切平面铺到曲面上，不拉伸径向线。

这个映射定义在以$\mathbf{0}$为中心的某个球上。设$V$、$\delta$、$\varepsilon$按@thm:geo-existence第3部分中关于点$\mathbf{p}$的规定取定。若$\lVert \mathbf{w} \rVert < \delta\varepsilon/2$，则$\mathbf{w} = (\varepsilon/2)\,\mathbf{w}_1$，且$\lVert \mathbf{w}_1 \rVert < \delta$，于是$\boldsymbol{\gamma}_{\mathbf{w}}(t) = \boldsymbol{\gamma}_{\mathbf{w}_1}(\varepsilon t/2)$对$\lvert t \rvert < 2$有定义。所以$\exp_{\mathbf{p}}$在$T_{\mathbf{p}}S$中的球$B_{\delta\varepsilon/2}(\mathbf{0})$上有定义，且由第3部分，它在那里光滑。在平面情形，$\exp_{\mathbf{p}}(\mathbf{w}) = \mathbf{p} + \mathbf{w}$在整个$T_{\mathbf{p}}S$上成立。在单位球面上，由@prop:geo-sphere，对$\mathbf{w} \ne \mathbf{0}$有
$$ \exp_{\mathbf{p}}(\mathbf{w}) = \cos\lVert \mathbf{w} \rVert\,\mathbf{p} + \sin\lVert \mathbf{w} \rVert\,\frac{\mathbf{w}}{\lVert \mathbf{w} \rVert} . $$ {#eq:geo-exp-sphere}
它在整个$T_{\mathbf{p}}S^2$上有定义。它把半径为$\pi$的开球一一映到去掉点$-\mathbf{p}$的球面上，并把整个圆$\lVert \mathbf{w} \rVert = \pi$映到$-\mathbf{p}$。

::: theorem thm:geo-exp-diffeo (指数映射是局部微分同胚)
$\exp_{\mathbf{p}}$在$\mathbf{0}$处的微分是$T_{\mathbf{p}}S$的恒等映射。存在$\varepsilon > 0$，使得$\exp_{\mathbf{p}}$将球$B_\varepsilon(\mathbf{0})$（在$T_{\mathbf{p}}S$中）微分同胚地映到$S$的一个开集上。
:::

::: proof
对于$\mathbf{w} \in T_{\mathbf{p}}S$，曲线$t \mapsto t\mathbf{w}$在$t = 0$处的速度为$\mathbf{w}$，其像$\exp_{\mathbf{p}}(t\mathbf{w}) = \boldsymbol{\gamma}_{\mathbf{w}}(t)$的速度为$\mathbf{w}$。因此$d(\exp_{\mathbf{p}})_{\mathbf{0}}(\mathbf{w}) = \mathbf{w}$。平面$T_{\mathbf{p}}S$是一个正则曲面，恒等映射是同构。由曲面上的逆函数定理（@thm:rsf-inverse-function），$\exp_{\mathbf{p}}$将开集$W \ni \mathbf{0}$双射地映到$S$的一个开集上。选取$\varepsilon$满足$B_\varepsilon(\mathbf{0}) \subseteq W$。对于抽象曲面，使用图表中的N2逆函数定理。
:::

## 法邻域与极坐标

::: definition def:geo-normal-neighbourhood (法邻域与测地圆)
若$\exp_{\mathbf{p}}$将$B_\varepsilon(\mathbf{0})$微分同胚地映到开集$V$上，则$V$是$\mathbf{p}$的**法邻域**，半径为$\varepsilon$。对于$0 < r < \varepsilon$，圆$\lVert \mathbf{w} \rVert = r$的像是关于$\mathbf{p}$的半径为$r$的**测地圆**，而满足$\lVert \mathbf{v} \rVert = 1$和$0 \le t < \varepsilon$的曲线$t \mapsto \exp_{\mathbf{p}}(t\mathbf{v})$是**径向测地线**。
:::

在球面上，每一个$\varepsilon \le \pi$都构成一个正常邻域，且关于北极的测地圆是纬线圈。在半径为@prop:geo-cylinder的圆柱面上，$\exp_{\mathbf{p}}$是平移后平面的展开映射。它在$B_\varepsilon(\mathbf{0})$上是一一对应的，当且仅当球内任意两点不相差$(2\pi, 0)$，即当$\varepsilon \le \pi$成立。在圆柱面上，以$\mathbf{p}$为中心、半径为$r > \pi$的测地圆会与自身重叠。

切平面上的极坐标给出正常邻域上的坐标。设$\mathbf{e}_1$、$\mathbf{e}_2$为$T_{\mathbf{p}}S$的一个正交归一基。

::: definition def:geo-polar-coordinates (测地极坐标)
设$V$是$\mathbf{p}$的一个正常邻域，半径为$\varepsilon$。关于$\mathbf{p}$的**测地极坐标**由下式给出。
$$ \mathbf{x}(\rho, \theta) = \exp_{\mathbf{p}}(\rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2) , \qquad 0 < \rho < \varepsilon . $$ {#eq:geo-polar}
在每组集合$0 < \rho < \varepsilon$、$\theta_0 < \theta < \theta_0 + 2\pi$上，映射$\mathbf{x}$是一个坐标图。它的像为$V$，去掉$\mathbf{p}$，且去掉方向为$\theta_0$的径向测地线。
:::

该坐标图性质成立，因为$\mathbf{x}$是平面极坐标（把该集合微分同胚地映到去掉一条半径的球$B_\varepsilon(\mathbf{0})$上）与微分同胚$\exp_{\mathbf{p}}$的复合。$\rho$线是单位速度的径向测地线，$\theta$线是测地圆。点$\mathbf{p}$本身不在像中，因为平面极坐标在$\mathbf{0}$处失效。

下一个定理是**高斯引理**。它表明径向测地线与测地圆正交相交。@fig:geo-gauss-lemma以鞍面为例展示了这一点，其中的圆在空间中不是圆的。

::: theorem thm:geo-gauss-lemma (高斯引理)
在测地极坐标下，有$E = 1$和$F = 0$，所以第一基本形式为
$$ ds^2 = d\rho^2 + G(\rho, \theta)\,d\theta^2 . $$ {#eq:geo-polar-metric}
:::

::: proof
固定$\theta$时，曲线$\rho \mapsto \mathbf{x}(\rho, \theta)$是初始单位速度为$\cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2$的测地线。因此$E = \langle \mathbf{x}_\rho, \mathbf{x}_\rho \rangle = 1$，且$\mathbf{x}_{\rho\rho}$垂直于$S$。于是
$$ F_\rho = \langle \mathbf{x}_{\rho\rho}, \mathbf{x}_\theta \rangle + \langle \mathbf{x}_\rho, \mathbf{x}_{\theta\rho} \rangle = 0 + \tfrac12\,\frac{\partial}{\partial\theta}\langle \mathbf{x}_\rho, \mathbf{x}_\rho \rangle = \tfrac12\,E_\theta = 0 . $$
所以 $F$ 不依赖于$\rho$。现在固定 $\theta$，令 $\rho \to 0$。由链式法则，有 $\mathbf{x}_\theta = d(\exp_{\mathbf{p}})_{\mathbf{w}}\big(\rho(-\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2)\big)$，其中 $\mathbf{w} = \rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2$。微分对 $\mathbf{w}$ 连续，因此在 $\mathbf{0}$ 附近有界，从而 $\mathbf{x}_\theta \to \mathbf{0}$。由 $\lVert \mathbf{x}_\rho \rVert = 1$ 得 $F = \langle \mathbf{x}_\rho, \mathbf{x}_\theta \rangle \to 0$。只依赖于 $\theta$ 且极限为 $0$ 的函数是 $0$。
:::

在抽象曲面上，同样的证明用协变导数也成立，依据是@eq:geo-covariant-rules和对称性$\Gamma^k_{ij} = \Gamma^k_{ji}$。

::: figure fig:geo-gauss-lemma {fig=g3-geo-gauss-lemma width=0.75}
鞍面$z = 0.4(x^2 - y^2)$上关于原点的测地极坐标：十六条长度$1.5$的径向测地线，以及半径$0.5$、$1.0$和$1.5$的测地圆。它们正交相交，正如@thm:geo-gauss-lemma所说，尽管这些圆在空间中有起伏。计算机通过@alg:geo-integrate求得测地线，并验证了正交性，精度为$10^{-6}$。
:::

函数$G$包含了关于点$\mathbf{p}$附近表面的所有信息。半径为$r$的测地圆的长度为
$$ C(r) = \int_0^{2\pi} \sqrt{G(r, \theta)}\,d\theta , $$ {#eq:geo-circle-length}
@sec:geo-polar-curvature表明，$\sqrt{G}$满足一个关于$\rho$的微分方程，其系数为高斯曲率。在以北极点为中心的球面上，$\rho$是沿经线从极点出发的距离$\pi/2 - v$，$\theta$是经度，因此$\sqrt{G} = \sin\rho$，$C(r) = 2\pi\sin r$。

::: check chk:geo-exponential
1. 平面上$\exp_{\mathbf{p}}$是什么？测地极坐标又是什么？
2. 在单位球面上，求$\exp_{\mathbf{p}}(\mathbf{w})$对应$\mathbf{p} = (0, 0, 1)$和$\mathbf{w} = (\pi/2, 0, 0)$，以及$\mathbf{w} = (2\pi, 0, 0)$。
3. 在圆柱上，点$\mathbf{p}$与对侧同一高度的点$\mathbf{q}$沿圆周的距离为$\pi$。从$\mathbf{p}$出发、长度为$\pi$的径向测地线中，有多少条能到达$\mathbf{q}$？
:::
