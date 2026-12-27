---
title: 平行曲率
---

$p$处的对称保持曲率张量$R$及其导数$\nabla R$。但$\nabla R$把四个向量变成一个向量，而$-1$作用于五个量会给出一个符号。所以$\nabla R = 0$。本节说明：在每个点附近，以及当$M$完备且单连通时在整个$M$上，条件$\nabla R = 0$也足够。

::: definition def:rsym-locally-symmetric (局部对称空间)
黎曼流形$M$是**局部对称空间**，如果每个$p \in M$都有一个正常球，使$\exp_p(v) \mapsto \exp_p(-v)$在该球上是等距变换。
:::

::: theorem thm:rsym-parallel-curvature (对称性与平行曲率)
对于黎曼流形 $M$，下列陈述等价。

1. $M$是局部对称的。
2. $\nabla R = 0$.
3. 如果$X, Y, Z$沿测地线是平行场，则$R(X, Y)Z$是平行的。

如果这些条件成立，那么$\exp_p(v) \mapsto \exp_p(-v)$是$p$周围每个正常球上的等距变换。
:::

从$\nabla R = 0$到等距变换的一步使用@thm:jac-cartan的方法（对两个流形而言）。称线性等距变换$I \colon T_xM \to T_{\bar{x}}\bar{M}$*保持曲率*，如果对所有$u, v, w$都有$I(R(u, v)w) = \bar{R}(Iu, Iv)Iw$。

::: lemma lem:rsym-local-map (延拓到一个正常球)
设$M$和$\bar{M}$满足$\nabla R = 0$和$\nabla \bar{R} = 0$，设$I \colon T_qM \to T_{\bar{q}}\bar{M}$是保持曲率的线性等距变换。设$B = \exp_q(B_\rho(0))$是正常球，且$\exp_{\bar{q}}$定义在$B_\rho(0)$上。则
$$ \varphi = \exp_{\bar{q}} \circ I \circ (\exp_q|_{B_\rho(0)})^{-1} \colon B \to \bar{M} $$
是局部等距变换，且$d\varphi_x$对每个$x \in B$保持曲率。
:::

::: proof
设$v \in B_\rho(0) \subset T_qM$，$\gamma(t) = \exp_q(tv)$和$\bar{\gamma}(t) = \exp_{\bar{q}}(tIv)$为$0 \le t \le 1$。设$P_t$和$\bar{P}_t$分别是沿它们从时刻$0$到$t$、以及到$I_t = \bar{P}_t \, I \, P_t^{-1}$的平行移动。由于$\nabla R = 0$和$\nabla \bar{R} = 0$，平行移动保持曲率。所以$I_t$是保持曲率的线性等距变换，且$I_t \gamma'(t) = \bar{\gamma}'(t)$。

设$J$是沿$\gamma$的雅可比场，满足$J(0) = 0$。令$\bar{J}(t) = I_t J(t)$。映射$I_t$把平行场变为平行场，所以$\bar{J}'' = I_t J'' = -I_t(R(J, \gamma')\gamma') = -\bar{R}(\bar{J}, \bar{\gamma}')\bar{\gamma}'$。因此$\bar{J}$是满足$\bar{J}(0) = 0$和$\bar{J}'(0) = I J'(0)$的雅可比场。由@prop:jac-dexp得$J(1) = d(\exp_q)_v J'(0)$和$\bar{J}(1) = d(\exp_{\bar{q}})_{Iv} I J'(0)$。因此$d\varphi(J(1)) = \bar{J}(1) = I_1 J(1)$。向量$J(1)$张成$x = \gamma(1)$处的切空间，因为$\exp_q$在$v$附近是微分同胚。所以$d\varphi_x = I_1$。
:::

::: proof (@thm:rsym-parallel-curvature的证明)
*1 推出 2。* 设$s$是$p$附近满足$ds_p = -1$的等距变换。它保持$\nabla R$，所以在$p$处有$-(\nabla_u R)(v, w)z = (\nabla_{-u} R)(-v, -w)(-z) = (\nabla_u R)(v, w)z$。因此在$p$处有$\nabla R = 0$。

*2 与 3 等价。* 对沿$\gamma$平行的$X, Y, Z$，$R(X, Y)Z$的导数是$(\nabla_{\gamma'} R)(X, Y)Z$。一点处的所有向量组都这样出现。

*2 推出 1。* 取$\bar{M} = M$，$\bar{q} = q = p$和$I = -1$。这个$I$保持曲率，因为$R(-u, -v)(-w) = -R(u, v)w$。由@lem:rsym-local-map，映射$\exp_p(v) \mapsto \exp_p(-v)$是每个正常球$B$上的局部等距变换，并且是$B$的双射。
:::

::: example ex:rsym-constant (常曲率)
若$K$取常值$k$，则由@eq:rcur-constant得$R(X, Y)Z = k(\langle Y, Z \rangle X - \langle X, Z \rangle Y)$。对平行的$X, Y, Z$，这也是平行的。所以每个常曲率流形都是局部对称的，例如亏格为$2$且$K = -1$的曲面。在曲面上，由同一公式可得$\nabla R = 0$给出$dK = 0$。所以连通曲面局部对称，当且仅当$K$为常数。
:::

## 从局部到整体

在完备单连通流形上，引理中的映射沿所有曲线持续延伸，且终点与曲线无关。

::: theorem thm:rsym-global (全局等距变换)
设$M$和$\bar{M}$是完备连通局部对称空间，设$M$单连通。设$L \colon T_pM \to T_{\bar{p}}\bar{M}$是保持曲率的线性等距变换。那么存在唯一的局部等距变换$\Phi \colon M \to \bar{M}$，满足$\Phi(p) = \bar{p}$和$d\Phi_p = L$。它是覆盖映射。若$\bar{M}$也单连通，则$\Phi$是等距变换。

特别地，每一个完备的单连通局部对称空间都是对称空间。
:::

*计划：* 当$x$取遍各点时，$d\Phi_x$的所有可能取值构成$M$的一个覆叠空间。单连通空间在其覆叠空间的每个点上都有一个截面。

::: proof
设$E$是由所有满足$x \in M$、$\bar{x} \in \bar{M}$且有保持曲率的线性等距映射$I \colon T_xM \to T_{\bar{x}}\bar{M}$的三元组$(x, \bar{x}, I)$组成的集合。令$\pi(x, \bar{x}, I) = x$。

*$E$是$M$的覆盖。* 由@lem:rgeo-uniformly-normal，$M$中每一点都有邻域$W$和$\varepsilon > 0$，使对每个$q \in W$，集合$\exp_q(B_\varepsilon(0))$是包含$W$的正常球。可设$W$连通。设$e = (q, \bar{q}, I) \in E$且$q \in W$。由@lem:rsym-local-map，存在局部等距变换$\varphi_e \colon W \to \bar{M}$，满足$\varphi_e(q) = \bar{q}$和$d(\varphi_e)_q = I$。它在$W$上给出截面$\sigma_e(y) = (y, \varphi_e(y), d(\varphi_e)_y)$。若$\sigma_e$和$\sigma_{e'}$在$W$的一点处相等，则由@thm:rgeo-isometry-rigidity得$\varphi_e = \varphi_{e'}$。所以集合$\sigma_e(W)$要么相等，要么不交，合起来构成$\pi^{-1}(W)$。给$E$赋予一种拓扑，使所有这些$\sigma_e$都是到开集上的同胚。由同样的刚性，不同$W$给出的拓扑一致。于是$\pi$是覆盖。

*本节.* 因为$M$是单连通的，@cor:covr-simply-connected-lift将$\mathrm{id} \colon M \to M$连续地提升为一个连续的$\sigma \colon M \to E$，且具有$\sigma(p) = (p, \bar{p}, L)$。在每个点$\sigma$附近，存在一个$\sigma_e$作为该节。因此，$\sigma$的第二项是一个局部等距映射$\Phi$，具有$d\Phi_p = L$。它由@thm:rgeo-isometry-rigidity唯一确定，并且是@thm:hori-covering的覆盖。紧空间对单连通空间的覆盖是同胚。

对于最后一个陈述，取$\bar{M} = M$、$\bar{p} = p$和$L = -1$。
:::

所以，完备局部对称空间的万有覆盖是对称空间。在单连通对称空间中，固定$p$的等距变换与$T_pM$的保持$R_p$的线性等距变换一一对应。

::: example ex:rsym-lens (一个仅局部对称的空间)
设$p \ge 3$、$\omega = e^{2\pi i/p}$，且设$L(p, 1)$是$S^3 \subset \mathbb{C}^2$除以$x \mapsto \omega x$的商。它具有$K = 1$，因此是局部对称的。群$\mathrm{U}(2)$与$\omega$可交换，并在$S^3$上传递地作用，所以$L(p, 1)$是齐性的。

它不对称。假设它在$x \in S^3$的类处有对称。这个映射提升为$S^3$上的等距变换$S$，在$x$处满足$S(x) = x$，且导数为$-1$，因此$S(y) = 2\langle x, y \rangle x - y$。由于$S$是提升，它把$\omega$的每条轨道映成一条轨道。我们有$S(\omega x) = 2\cos(\frac{2\pi}{p})x - \omega x = \bar{\omega}x$。由连续性，存在一个$k$，使得对所有$y \in S^3$都有$S(\omega y) = \omega^k S(y)$，而$y = x$给出$\omega^k = \bar{\omega}$。现在设$y$同时垂直于$x$和$ix$。则$S(y) = -y$且$S(\omega y) = -\omega y = \omega S(y)$。所以$\omega = \bar{\omega}$，矛盾。
:::

::: check chk:rsym-local
1. 用$-1$作同样的论证，能否说明$R = 0$？
2. @thm:rsym-global的哪一个假设对$M = L(5, 1)$和$L = -1$不成立？
3. 一个亏格为$2$的紧致曲面是$K = -1$对称空间吗？
:::
