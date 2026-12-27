---
title: 割迹
---

本节中，$M$完备且连通，且$p \in M$。对单位向量$\xi \in T_pM$，令$\gamma_\xi(t) = \exp_p(t\xi)$；令$S_p$为$T_pM$的单位球面。我们考察$\gamma_\xi$在所有曲线中是否最短，而不仅仅是在邻近曲线中。

## 割点

若$\gamma_\xi$是从$p$到$\gamma_\xi(t)$的最短曲线，则它到每个更早的点为止都是最短的。由@thm:rgeo-locally-shortest可知，当$t$很小时，它是最短的。

::: definition def:svar-cut-point (割点与割迹)
$\xi$方向上的*割距*为
$$ c(\xi) = \sup \{t > 0 : d(p, \gamma_\xi(t)) = t\} \in (0, \infty] . $$ {#eq:svar-cut-distance}
若$c(\xi) < \infty$，则点$\gamma_\xi(c(\xi))$称为**测地线$\gamma_\xi$上的割点**。点$p$的**割迹**$\operatorname{Cut}(p)$是其所有割点的集合。
:::

由连续性，$d(p, \gamma_\xi(c(\xi))) = c(\xi)$。因此，测地线到割点为止仍是最短的，过割点后就不再最短。

::: theorem thm:svar-cut-characterization (断点)
设 $\xi \in S_p$、$\gamma = \gamma_\xi$ 和 $0 < t_0 < \infty$。

1. 若$t_0 = c(\xi)$，则$\gamma(t_0)$沿$\gamma$与$p$共轭，或者从$p$到$\gamma(t_0)$还存在一条不同于$\gamma$的最短测地线。两种情况可以同时发生。
2. 如果$\gamma(t_0)$沿$\gamma$与$p$共轭，或者存在一条从$p$到$\gamma(t_0)$的测地线，其长度为$t_0$且不同于$\gamma$，则$c(\xi) \le t_0$。
:::

::: proof
1. 设$t_k \to t_0$，且$t_k > t_0$；令$r_k = d(p, \gamma(t_k)) < t_k$。由@thm:hori-hopf-rinow，存在$\xi_k \in S_p$使$\exp_p(r_k \xi_k) = \gamma(t_k)$。取子列，使$\xi_k \to \zeta$。因$r_k \to d(p, \gamma(t_0)) = t_0$，得$\exp_p(t_0 \zeta) = \gamma(t_0)$。若$\zeta \ne \xi$，则$\gamma_\zeta$是另一条最短测地线。若$\zeta = \xi$，则$r_k \xi_k$和$t_k \xi$都趋于$t_0 \xi$。它们在$\exp_p$下的像相同，但因$r_k < t_k$而不同。故$\exp_p$在$t_0 \xi$附近不是单射。由@thm:bder-inverse-function，其在该处的导数不可逆，且$\gamma(t_0)$沿@thm:jac-conjugate-critical与$p$共轭。

2. 若$\gamma(t_0)$是共轭的，则由@thm:svar-jacobi可知，对任何$t > t_0$，$\gamma$都不是最短的。现在设$\sigma \ne \gamma$是从$p$到$\gamma(t_0)$的长度为$t_0$的测地线。对$t > t_0$，先沿$\sigma$、再沿$\gamma$走到$\gamma(t)$。这条曲线的长度为$t$，并在$\gamma(t_0)$处有拐角，因为两条具有相同速度的测地线是相同的。由@cor:rgeo-shortest-is-geodesic可知它不是最短的。故$d(p, \gamma(t)) < t$。
:::

所以$c(\xi)$是这两个事件中较早发生的时间。它不超过到第一个共轭点的距离。若$K \le 0$，则只有第二个事件可能发生（@prop:jac-nonpositive）。该关系是对称的：若$q$是$p$的割点，则$p$是$q$之一（@exr:svar-cut-symmetric）。

::: example ex:svar-cut-examples (四个割迹的例子)
*球面$S^n$，$n \ge 2$。* 此处$c = \pi$，且$\operatorname{Cut}(p) = \{-p\}$。两个事件都在这里发生。

*正方环面$\mathbb{R}^2/\mathbb{Z}^2$。* 从$0$到[x]的距离是$d(0, [x]) = \min_{m \in \mathbb{Z}^2} |x - m|$。因此，只要$t\xi$不比另一个格点更接近，$\gamma_\xi$就是最短的。这意味着$t \max(|\xi_1|, |\xi_2|) \le \frac12$。割迹是正方形$[-\frac12, \frac12]^2$边界的像，它由两个相交于一点的圆组成（@fig:svar-cut-torus）。公共点$(\frac12, \frac12)$是四条最短测地线的终点，其余各点是两条最短测地线的终点。没有共轭点。

*复射影空间。* 在$\mathbb{C}P^n$中，@eq:rgeo-cpn的测地线满足$d([z], \gamma(t)) = \arccos|\cos t|$；该距离恰在$t \le \frac{\pi}{2}$时等于$t$（@ex:rgeo-cpn）。因此，每个方向上的割距为$c = \frac{\pi}{2}$。割迹是所有满足$\langle z, w \rangle_{\mathbb{C}} = 0$的$[w]$的集合，它构成一个$\mathbb{C}P^{n-1}$。一条圆形的测地线族由方向$e^{is} w$给出，其中每条测地线都是最短的，并且都通向割迹的每个点$[w]$。这些点也是共轭点（@ex:jac-cpn）。

*@sec:svar-sharp的抛物面。* 其最低点的割迹是空集，因为经线在所有时刻都是最短的。
:::

::: figure fig:svar-cut-torus {fig=g8-svar-cut-torus width=0.95}
(a) 环面上以$p = 0$为中心的正方形基本域。割迹是该基本域的边界，在边界上对边粘合。两条最短测地线通向点$a$，四条最短测地线通向角点$q$。(b) 割距作为方向的函数。它在坐标轴方向上取$\frac12$，在对角线方向上取$\frac{1}{\sqrt2} = 0.707$。
:::

## 割域

::: lemma lem:svar-cut-continuous (割距是连续的)
函数$c \colon S_p \to (0, \infty]$是连续的。
:::

::: proof
设 $\xi_k \to \xi$。只需考察满足 $c(\xi_k)$ 有极限 $T \in [0, \infty]$ 的子列。由 @thm:rgeo-locally-shortest 得 $T \ge \operatorname{inj}(p) > 0$。

*$T \le c(\xi)$。* 对每个有限的$t < T$，当$k$较大时，有$d(p, \exp_p(t\xi_k)) = t$。取极限得$d(p, \exp_p(t\xi)) = t$。故$c(\xi) \ge t$。

*$T \ge c(\xi)$。* 假设$T < c(\xi)$，令$t_k = c(\xi_k) \to T$。由@thm:svar-cut-characterization，可取子列，使下列性质之一成立。要么$\exp_p$在$t_k \xi_k$处的所有导数都不可逆。那么$T\xi$处的导数不可逆，由该定理得$c(\xi) \le T$。要么在$S_p$中存在$\zeta_k \ne \xi_k$，使$\exp_p(t_k \zeta_k) = \exp_p(t_k \xi_k)$。不妨设$\zeta_k \to \zeta$。若$\zeta \ne \xi$，则$\gamma_\zeta$与$\gamma_\xi$在长度$T$后相交，且$c(\xi) \le T$。若$\zeta = \xi$，则$\exp_p$在$T\xi$附近不是单射，故其在该处的导数不可逆，同样得$c(\xi) \le T$。每种情况都导致矛盾。
:::

::: theorem thm:svar-cut-domain (割域)
设$M$完备且连通，$p \in M$，且$\Omega_p = \{t\xi : \xi \in S_p, \; 0 \le t < c(\xi)\} \subseteq T_pM$。

1. $\Omega_p$是开集，且关于$0$呈星形；$\exp_p$是从$\Omega_p$到$M \setminus \operatorname{Cut}(p)$的微分同胚。因此$M \setminus \operatorname{Cut}(p)$与$\mathbb{R}^n$微分同胚。
2. $\operatorname{Cut}(p)$是闭集且测度为$0$。
3. $M$是紧致的，当且仅当$c(\xi) < \infty$对所有$\xi$成立。则闭包$\bar\Omega_p$与一个闭球同胚。映射$\exp_p$将$\bar\Omega_p$映射到$M$，并将边界映射到$\operatorname{Cut}(p)$。
:::

::: proof
1. 由@lem:svar-cut-continuous可知$\Omega_p$是开集。根据定义，它是星形的。

*满射性。* 设$q \in M$，令$r = d(p, q)$。由@thm:hori-hopf-rinow，存在$\xi \in S_p$使$q = \exp_p(r\xi)$，且$r \le c(\xi)$。若$r < c(\xi)$，则$q \in \exp_p(\Omega_p)$。若$r = c(\xi)$，则$q \in \operatorname{Cut}(p)$。

*单射性，且与割迹不相交。* 设$t\xi \in \Omega_p$，并设$\exp_p(t\xi) = \exp_p(s\zeta)$满足$s \le c(\zeta)$。两条测地线都是最短的，故$s = t$。若$t > 0$且$\zeta \ne \xi$，则由@thm:svar-cut-characterization的第2部分得$c(\xi) \le t$，矛盾。故$s\zeta = t\xi$。特别地，$s < c(\zeta)$，且该点不在$\operatorname{Cut}(p)$中。

*局部微分同胚。* 对$0 < t < c(\xi)$，由同一定理，点$\gamma_\xi(t)$不与$p$共轭。故$d\exp_p$在$\Omega_p$上可逆。最后一条结论是@lem:rgeo-star-shaped。

2. 由1，$\operatorname{Cut}(p)$的补集是开集。在$T_pM$的极坐标下，集合$\{c(\xi)\xi : c(\xi) < \infty\}$是$S_p$的一个开子集上的连续函数的图像，因此其测度为$0$。同维数空间之间的光滑映射$\exp_p$把它映成测度为$0$的集合。

3. 若$M$是紧集，则$c \le \operatorname{diam} M$。反之，设$c$为有限集。它在紧集$S_p$上连续，因此有最大值$\rho$。由1可知，半径为$\rho$的紧球被映射到$M$。映射$t\xi \mapsto \frac{t}{c(\xi)} \xi$是从$\bar\Omega_p = \{t\xi : t \le c(\xi)\}$到闭单位球的同胚。其余部分由1及$\operatorname{Cut}(p)$的定义完成。
:::

因此，紧致流形就是把闭合球体边界球面上的点粘合起来得到的；这种粘合保留了$M$的全部拓扑结构。对于环面，这个球体是正方形。由于$\operatorname{Cut}(p)$的测度为$0$，对$M$的积分等于对$\Omega_p$的积分，其密度为@def:jac-density。该定理还给出注入半径：当$\operatorname{Cut}(p) \ne \emptyset$成立时，$\operatorname{inj}(p) = \min_\xi c(\xi) = d(p, \operatorname{Cut}(p))$。在球$B_\rho(0) \subseteq \Omega_p$上，映射$\exp_p$是到其像上的微分同胚。反之，若它在$B_\rho(0)$上也是微分同胚，则由@thm:rgeo-locally-shortest可得$c \ge \rho$。

## 最近的切割点

::: lemma lem:svar-klingenberg (克林根贝格)
设$q \in \operatorname{Cut}(p)$，$d(p, q) = d(p, \operatorname{Cut}(p)) = \ell$，并假设沿从$p$到$q$的任意最短测地线，$q$都不与$p$共轭。则恰好存在两条从$p$到$q$的单位速度最短测地线$\gamma_1, \gamma_2 \colon [0, \ell] \to M$，并且$\gamma_1'(\ell) = -\gamma_2'(\ell)$。
:::

::: proof
*计划：如果两条最短测地线不迎面相交，我们就可以移动$q$，使两条都变短。于是，存在两条最短测地线通往一个距离过近的点。*

由@thm:svar-cut-characterization，这样的测地线至少有两条。取两条不同的测地线$\gamma_i = \gamma_{\xi_i}$，并假设$\gamma_1'(\ell) \ne -\gamma_2'(\ell)$。令$u = -\gamma_1'(\ell) - \gamma_2'(\ell) \in T_qM$。则对$i = 1, 2$，有$\langle u, \gamma_i'(\ell) \rangle = -1 - \langle \gamma_1'(\ell), \gamma_2'(\ell) \rangle < 0$。由于$q$沿$\gamma_i$不共轭，映射$\exp_p$是从$\ell\xi_i$的邻域$U_i$到$q$的邻域上的微分同胚。取不相交的$U_1$和$U_2$。对小$s \ge 0$，令$q(s) = \exp_q(su)$，并令$\sigma_i(s) \in U_i$为满足$\exp_p \sigma_i(s) = q(s)$的向量。由高斯引理，$|\sigma_i(s)|$在$s = 0$处的导数是$\langle \sigma_i'(0), \xi_i \rangle = \langle u, \gamma_i'(\ell) \rangle < 0$。因此，对小$s > 0$，两个向量$\sigma_1(s) \ne \sigma_2(s)$都比$\ell$短，并且有相同的像。但$\exp_p$在$B_\ell(0) \subseteq \Omega_p$上是单射。矛盾。所以从$p$到$q$的任意两条最短测地线在$q$处速度相反，并且只有两条。
:::

沿$\gamma_1$从$p$走到$q$，再沿$\gamma_2$返回。这是长度为$2\ell$的测地线回路，在$q$处没有角。在$p$处它可能有角。若$\ell = \operatorname{inj}(M)$，则没有角：此时$p \in \operatorname{Cut}(q)$到$q$的距离为$\ell \le \operatorname{inj}(q)$，所以它是$q$的最近割点，且引理适用，只需把$p$与$q$互换（@exr:jac-conjugate-symmetric）。因此设$\operatorname{inj}(p) = \operatorname{inj}(M)$，并设$q$是$p$的最近割点。则要么$q$沿一条最短测地线与$p$共轭，要么$p$和$q$是长度为$2\operatorname{inj}(M)$的闭测地线的一对相对点。第9章用到这一点。

::: check chk:svar-cut
1. $c(\xi)$和$\operatorname{Cut}(p)$在$\mathbb{R}^n$以及在$\mathbb{H}^n$中是什么？
2. 在环面$\mathbb{R}^2/\mathbb{Z}^2$上令$q = (\frac12, 0)$。@lem:svar-klingenberg给出哪两条测地线？它们构成怎样的闭合曲线？
3. 为什么克莱因贝格引理不适用于$S^n$和$\mathbb{C}P^n$？
:::
