---
title: 内射半径与曲率
---

上界$K \le 1$保证在距离$\pi$之前没有共轭点。它却不能排除短的闭测地线：很细的平直环面满足$K = 0$，且注入半径很小。在偶数维中，正曲率可以排除它们。

## 注入半径被取到

::: lemma lem:rtop-attained (最近的割点)
设$M$紧致且连通。存在点$p$和$q \in \operatorname{Cut}(p)$，使得$d(p, q) = \operatorname{inj}(p) = \operatorname{inj}(M)$。
:::

::: proof
设$i_0 = \operatorname{inj}(M)$，它为正且有限（@prop:rgeo-injectivity-compact）。选取$p_j$使$\operatorname{inj}(p_j) \to i_0$，并取$p_j$处的单位向量$\xi_j$，其割距离为$t_j = \operatorname{inj}(p_j)$（@thm:svar-cut-domain，@lem:svar-cut-continuous）。取子列，使$p_j \to p$且$\xi_j \to \xi$。我们证明$c(\xi) \le i_0$。于是$i_0 \le \operatorname{inj}(p) \le c(\xi) \le i_0$，而$q = \exp_p(i_0 \xi)$就是所求的点。

由@thm:svar-cut-characterization可知，我们可以取一个子列，使其具有以下两种性质之一。要么$d\exp_{p_j}$在$t_j \xi_j$处对所有$j$不可逆，那么$d\exp_p$在$i_0 \xi$处不可逆，且$c(\xi) \le i_0$成立。要么存在单位向量$\zeta_j \ne \xi_j$在$p_j$处满足$\exp_{p_j}(t_j \zeta_j) = \exp_{p_j}(t_j \xi_j)$。我们可假设$\zeta_j \to \zeta$成立。若$\zeta \ne \xi$成立，则从$p$到$\exp_p(i_0\xi)$存在两条长度为$i_0$的测地线，且$c(\xi) \le i_0$成立。若$\zeta = \xi$成立，则从$TM$到$M \times M$的映射$F(x, v) = (x, \exp_x v)$在$(p, i_0 \xi)$附近不是单射的。因此其导数在该点不可逆（@thm:bder-inverse-function）。在局部坐标下，该导数的矩阵在其对角线上有块$1$和$d(\exp_p)_{i_0 \xi}$，并在其上方有$0$。所以$d(\exp_p)_{i_0 \xi}$不可逆，且再次得到$c(\xi) \le i_0$。
:::

## 偶数维

::: theorem thm:rtop-klingenberg (克林根贝格)
设$M$是偶数维的紧致连通定向黎曼流形，且满足$0 < K \le 1$。则$\operatorname{inj}(M) \ge \pi$。
:::

若$0 < K \le b$，将度量乘以$b$。得到$\operatorname{inj}(M) \ge \pi/\sqrt{b}$。

::: proof
*思路：若结论不成立，则一条闭测地线在其对径点之间恰有两条最短测地线。它附近的短闭路会产生第三条。*

*一条闭测地线。* 假设$i_0 = \operatorname{inj}(M) < \pi$，并设$p$和$q$如@lem:rtop-attained中所述。由@cor:rtop-conjugate-distance，长为$i_0$的测地线上没有共轭点。所以由@lem:svar-klingenberg，从$p$到$q$恰有两条最短测地线，且它们在$q$处的速度方向相反。由于$p \in \operatorname{Cut}(q)$和$d(p, q) = i_0 \le \operatorname{inj}(q)$，把$p$和$q$互换后，该引理也成立。所以这两条测地线组成一条单位速度的闭测地线$c \colon [0, 2i_0] \to M$，满足$c(0) = p$和$c(i_0) = q$。

*更短的闭路。* 设$P$是沿$c$的平行移动，$Q$是它在$c'(0)^\perp$上的限制。由于$M$是定向的，$\det Q = \det P = 1$。维数$n - 1$是奇数，所以$1$是$Q$的一个特征值（见@thm:svar-synge的证明）。因此存在沿$c$的闭的平行单位向量场$E \perp c'$。设$c_s(t) = \exp(sE(t))$。由@lem:svar-synge，当$s > 0$很小时$L(c_s) < 2i_0$（@fig:rtop-klingenberg）。

*最远的点。* 设$x_s = c_s(0)$，设$y_s = c_s(t_s)$是$c_s$上到$x_s$距离最大的一点$r_s$。从$x_s$到$y_s$的曲线有两段，因此$0 < r_s \le \frac12 L(c_s) < i_0 \le \operatorname{inj}(x_s)$。于是从$x_s$到$y_s$存在唯一一条单位速度的最短测地线$\sigma_s$，且$d(x_s, \cdot)$在$y_s$附近光滑，梯度为$\sigma_s'(r_s)$。它在$c_s$上的限制在$t_s$处取得最大值，且$0 < t_s < 2i_0$。所以$\sigma_s'(r_s) \perp c_s'(t_s)$。

*极限。* 令$s \to 0$，沿一个满足$t_s \to t_*$的序列变化，且向量$\sigma_s'(0)$收敛到一个单位向量$\xi \in T_pM$。函数$t \mapsto d(x_s, c_s(t))$一致收敛到$d(p, c(t)) = \min(t, 2i_0 - t)$。因此，$t_*$是这个函数的最大值，这意味着$t_* = i_0$，且$r_s \to i_0$。因此，$\sigma(t) = \exp_p(t\xi)$，$0 \le t \le i_0$，是从$p$到$q$的测地线，长度为$i_0 = d(p, q)$，且$\sigma'(i_0) \perp c'(i_0)$。但从$p$到$q$的两条最短测地线在$q$处的速度是$\pm c'(i_0)$。所以$\sigma$是第三条，矛盾。
:::

::: figure fig:rtop-klingenberg {fig=g8-rtop-klingenberg width=1.0}
椭球面上最远的点，半轴分别为$1$、$1$、$0.6$。（a）赤道$c$以及对应于$s = 0.2$、$0.4$和$0.6$的环状曲线$c_s$。从$x_s$到环上最远点$y_s$的最短测地线在该点处与环垂直。（b）表面从$x_s$到$c_s(t)$的距离。最高曲线对应于$s = 0$，最低曲线对应于$s = 0.6$。每条曲线在$t = \pi$处取得最大值。对于$s \to 0$，测地线延伸至半经线，其长度为$2.5527$。因此，赤道的两半（长度为$\pi$）并非最短路径。
:::

::: example ex:rtop-injectivity (假设)
这个界限是精确的。在$S^n$上，有$\operatorname{inj} = \pi$。$\mathbb{C}P^n$的度量带有$1 \le K \le 4$，其具有$\operatorname{inj} = \frac{\pi}{2}$（@ex:rgeo-cpn）。乘以$4$后，它具有$\frac14 \le K \le 1$和$\operatorname{inj} = \pi$。

*可定向。* 带有$K = 1$的平面$\mathbb{R}P^2$有$\operatorname{inj} = \frac{\pi}{2}$。它那条长度为$\pi$的闭测地线会反转定向，所以$Q = -1$，而且没有平行的法向场能闭合。

*偶数维。* 阶为 $m$、由 $(z, w) \mapsto (e^{2\pi i/m} z, e^{2\pi i/m} w)$ 生成的群作用于 $S^3$。商流形具有 $K = 1$，是定向的，并存在长度为 $\frac{2\pi}{m}$ 的闭测地线。因此其注入半径至多为 $\frac{\pi}{m}$。
:::

## 奇数维

在奇数维时，我们得假设$M$是单连通的，但这样还不够。Berger 在$S^3$上找到了满足$\varepsilon^2 \le K \le 4 - 3\varepsilon^2$的度量，对每个$\varepsilon \in (0, 1]$都有长度为$2\pi\varepsilon$的闭测地线[@abreschmeyer1997，第1节]。当$\varepsilon \to 0$时，注入半径趋于$0$，而$0 < K \le 4$。给$K$一个下界会有帮助。Klingenberg 用其他方法证明了以下结论[@klingenberg1961]。*设$M$是一个满足$\frac14 < K \le 1$的紧致单连通黎曼流形，则$\operatorname{inj}(M) \ge \pi$。* 我们直接引用这个结论，不加证明，且只用于奇数维的$n$。综述[@abreschmeyer1997，定理1.6]写明了这一结论，并介绍了证明。

::: check chk:rtop-klingenberg
1. 设$M$为一个紧致连通定向曲面，且具有$0 < K \le 4$。求其注入半径和直径的下界。
2. 在@thm:rtop-klingenberg的证明中，哪里用到了$K > 0$，哪里又用到了$K \le 1$？
3. 为什么第三条测地线不能再次是$c$的一半？
:::
