---
title: 指数映射
---

固定一点$p$，从$p$出发向各个方向发出所有测地线，每条都只延拓$1$的时间。初始向量越长，走得越远。这样得到从切空间到流形的一个映射。

::: definition def:rgeo-exp (指数映射)
设$\mathcal{E} \subseteq TM$为所有$v$中满足$1 \in I_v$的元素集合。**黎曼指数映射**是
$$ \exp \colon \mathcal{E} \to M, \qquad \exp(v) = \gamma_v(1) . $$ {#eq:rgeo-exp}
其在$\mathcal{E}_p = \mathcal{E} \cap T_pM$上的限制写作$\exp_p$。
:::

由@thm:rgeo-geodesic-flow，集合$\mathcal{E}$在$TM$中是开集，且$\exp$是光滑的。由定理的第3部分，$\exp_p(tv) = \gamma_v(t)$。因此$\exp_p$把过点$v$的射线映成速度为$v$的测地线，并且$\mathcal{E}_p$是星形的：若$v$，则它包含$tv$，对$0 \le t \le 1$。在$S^n$上，@eq:rgeo-models给出
$$ \exp_p(v) = \cos |v| \, p + \frac{\sin |v|}{|v|} \, v \qquad (v \ne 0) . $$ {#eq:rgeo-exp-sphere}
该映射将圆盘$|v| \le \pi$包裹到球面上，并将其整个边界映射到$-p$。@fig:rgeo-exp展示了一个光线发散并弯曲的表面。

::: figure fig:rgeo-exp {fig=g8-rgeo-exp width=1.0}
曲面$z = 1.2 \, e^{-(x^2 + y^2)}$在点$p$处的指数映射，其中$x = -1.6$，$y = 0$。(a) 平面$T_pM$，其中画有$24$条长为$3.2$的射线，以及半径为$0.8$、$1.6$、$2.4$和$3.2$的圆。(b) 从上方看到的射线和圆的像。虚线圆标出凸起。凸起使经过它附近的地测线发生弯曲，在它后方，有些测地线相交。
:::

如果$\varphi \colon M \to N$是局部等距映射且$v \in \mathcal{E}_p$，则$\varphi \circ \gamma_v$是以速度$d\varphi_p v$的测地线。所以
$$ \varphi(\exp_p v) = \exp_{\varphi(p)}(d\varphi_p v) . $$ {#eq:rgeo-exp-isometry}

## 在零向量附近

::: proposition prop:rgeo-exp-local (零点的导数)
1. $\exp_p$在$0$处的导数是$T_pM$的恒等映射。因此$\exp_p$把$0$周围某个球微分同胚地映到$p$周围的一个开集上。
2. 兰兰与本的映射$F \colon \mathcal{E} \to M \times M$、$F(v) = (\pi(v), \exp v)$，在投影$\pi \colon TM \to M$下，每个零向量处的导数可逆。
:::

::: proof
向量空间$T_pM$就是它在$0$点的切空间。函数$\exp_p$沿方向$v$的导数在$t = 0$处为$\frac{d}{dt} \exp_p(tv)$，即$\gamma_v'(0) = v$。反函数定理给出了其余部分。

对于第2点，使用证明@thm:rgeo-geodesic-flow中$TM$的坐标$(x, y)$。零向量$\exp(x, y)$在$x$处的导数为$1$，因为$\exp(x, 0) = x$，而在$y$处的导数由第1点得$1$。因此，$dF$的矩阵在第一行有块$1, 0$，在第二行有块$1, 1$。其行列式为$1$。
:::

一个集合$U = \exp_p(B_r(0))$是以$p$为中心、半径为$r$的正常球，当且仅当$\exp_p$是将开球$B_r(0) \subset T_pM$同胚到$U$的映射，且$U$是开集。第一部分给出了每个点的一个正常球。我们需要更多：一个对$p$附近所有点都成立的公共半径。

::: lemma lem:rgeo-uniformly-normal (均匀正常邻域)
每个$p \in M$的邻域都包含一个开集$W$，其中$p \in W$具有如下性质：对某个$\varepsilon > 0$，每个$q \in W$对应的集合$\exp_q(B_\varepsilon(0))$是以$q$为中心、半径为$\varepsilon$的正常球，并且包含$W$。向量$v \in B_\varepsilon(0) \subset T_qM$满足$\exp_q(v) = q'$，它关于$(q, q') \in W \times W$光滑变化。
:::

::: proof
由@prop:rgeo-exp-local可知，映射$F$是从包含$T_pM$零向量的开集$\mathcal{V} \subseteq \mathcal{E}$到包含$(p, p)$的开集上的微分同胚。在$p$附近，度量被一个常数乘以坐标平方所限制。因此，对于一个小的开集$U' \ni p$和一个小的$\varepsilon > 0$，集合$\mathcal{V}' = \{v \in TM : \pi(v) \in U', |v| < \varepsilon\}$位于$\mathcal{V}$内。集合$F(\mathcal{V}')$是开集且包含$(p, p)$，因此它包含$W \times W$，其中$W \ni p$是任意小的开集。

设 $q \in W$。在 $B_\varepsilon(0) \subset T_qM$上，有 $F = (q, \exp_q)$。因此 $\exp_q$在此处是单射的。其导数也是单射的，因为 $dF$可逆，所以它是同构。故 $\exp_q$是从 $B_\varepsilon(0)$到一个开集的微分同胚。对于 $q' \in W$，点 $(q, q')$位于 $F(\mathcal{V}')$中，因此 $q' = \exp_q(v)$对某个 $v \in B_\varepsilon(0)$成立。此 $v$是 $F^{-1}(q, q')$，且 $F^{-1}$在 $F(\mathcal{V}')$上是光滑的。
:::

## 正交坐标

选择一个正交归一基 $e_1, \dots, e_n$ 于 $T_pM$，并取一个关于 $p$ 的正常球 $U$。点 $\exp_p(x^i e_i) \in U$ 在 $p$ 处的**正常坐标**是数值 $(x^1, \dots, x^n)$。另一个基所得到的坐标仅相差一个正交矩阵。

::: proposition prop:rgeo-normal-coordinates (正常坐标系中的度量)
在$p$处的正常坐标下，有如下结论。

1. 经过$p$的测地线是直线$t \mapsto (tv^1, \dots, tv^n)$，只要它们保持在$U$内。
2. $g_{ij}(0) = \delta_{ij}$，$\ \Gamma^k_{ij}(0) = 0$和$\ \partial_k g_{ij}(0) = 0$。
:::

::: proof
第一部分是$\gamma_v(t) = \exp_p(tv)$。在点$p$处，有$\partial_i = e_i$由@prop:rgeo-exp-local得出，因此$g_{ij}(0) = \delta_{ij}$。将直线$x = tv$代入@eq:rgeo-geodesic。由于$\ddot{x} = 0$，得$\Gamma^k_{ij}(tv) v^i v^j = 0$。在$t = 0$处，对所有$v \in \mathbb{R}^n$成立。系数在$i$和$j$之间对称，所以所有$\Gamma^k_{ij}(0)$都是$0$。最后，该联络是度量的，因此$\partial_k g_{ij} = \Gamma^l_{ki} g_{lj} + \Gamma^l_{kj} g_{il}$，这在$0$处为$0$。
:::

所以 $g_{ij}(x) = \delta_{ij} + O(|x|^2)$。每个度量在二阶近似下都类似于欧几里得度量。一般来说，没有坐标能消除二阶导数：它们包含曲率，正如第四章所示。在正常坐标下，某一点处的张量计算变得简短，因为那里 $\nabla$ 只有普通的导数。

在单位球面上，度量为$dr^2 + \sin^2 r \, d\theta^2$，具有$r = |x|$。距离为$r$的单位向量，其径向方向上的坐标长度为$1$，在其余方向上的长度为$r/\sin r$。@fig:rgeo-normal展示了这一点。

::: figure fig:rgeo-normal {fig=g8-rgeo-normal width=1.0}
单位球面上点$p$的正交坐标。 (a) 球面上的网格线$x^1, x^2 = -1.2, -0.8, \dots, 1.2$。 (b) 平面上的相同网格，标出九个点处度量的单位向量，比例为$0.25$。在$p$处它们构成一个圆。在距离$1.2$处，它们构成一个半轴为$1$和$1.29$的椭圆。
:::

## 等距变换是刚体变换。

::: theorem thm:rgeo-isometry-rigidity (等距的刚性)
设$M$连通，且$\varphi, \psi \colon M \to N$为局部等距映射。若$\varphi(p) = \psi(p)$与$d\varphi_p = d\psi_p$在一点$p$处成立，则$\varphi = \psi$。
:::

::: proof
设$A$为所有满足$\varphi(q) = \psi(q)$和$d\varphi_q = d\psi_q$的$q \in M$的集合。它包含$p$，且是闭集，因为$\varphi$、$\psi$及其导数都是连续的。设$q \in A$，设$U$是围绕$q$的正常球。由@eq:rgeo-exp-isometry可知，两个映射在$U$中的每一个点$\exp_q v$处都相等。因此，它们在$U$上的导数也相等，且$U \subseteq A$成立。故$A$是开集。由于$M$是连通的，所以$A = M$成立。
:::

所以，一个连通的$n$维流形的等距变换由一个点和一个正交矩阵确定。下一个结果描述了等距变换的不动点。嵌入子流形$S \subseteq M$是**全测地子流形**，如果$M$中任意一条以$\gamma(0) \in S$和$\gamma'(0) \in T_{\gamma(0)}S$为端点的测地线，在小范围$|t|$内仍保持在$S$中。

则$S$在诱导度量下的测地线，也是$M$的测地线。事实上，设$\gamma$是$M$的一条测地线，且在小的$|t|$范围内保持在$S$内。由@prop:lcc-submanifold可知，其在$S$中的导数$D_t \gamma'$是$0$的切向部分。因此$\gamma$是$S$的测地线，且由唯一性可知，它是具有该起点的唯一一条测地线。

::: proposition prop:rgeo-fixed-set (等距变换的不动点)
设$\varphi$是$M$的一个等距变换，且$F$是其不动点集的一个连通分支。则$F$是一个闭的嵌入子流形且是测地的，且$T_pF = \{v \in T_pM : d\varphi_p v = v\}$对$p \in F$成立。
:::

::: proof
设$p$为固定点，$V = \{v \in T_pM : d\varphi_p v = v\}$，并设$U = \exp_p(B_r(0))$为正规球。当$|v| < r$时，有$\varphi(\exp_p v) = \exp_p(d\varphi_p v)$和$|d\varphi_p v| = |v| < r$。由于$\exp_p$在$B_r(0)$上单射，点$\exp_p v$是固定点当且仅当$v \in V$。因此，在正规坐标下，$U$中的固定点构成线性子空间$V$的一部分，即一个切片。

因此，在每个不动点$p$附近，不动点集是一个嵌入子流形，它在$p$处的切空间为$V$。它的每个连通分支在不动点集中是开集，且维数在每个连通分支上恒定。所以每个连通分支$F$是嵌入子流形。它在全部不动点组成的集合中是闭集，而全部不动点组成的集合在$M$中是闭集。若$v \in T_pF = V$，则$\varphi \circ \gamma_v$与$\gamma_v$起点相同，因而相等。所以$\gamma_v$由不动点组成，并且在$I_v$内的所有时刻都留在连通分支$F$中。
:::

不同连通分支的维数可以不同，且$F$可以是一个点。在@exr:rgeo-point-symmetry中，连通分支由一个点和一个$\mathbb{CP}^{n-1}$组成，它们都位于$\mathbb{CP}^n$中。

例如，$\mathbb{R}^{n+1}$的维数为$k + 1$的线性子空间将$S^n$截得一个完全测地的$S^k$。这是在子空间上为$1$、在其余部分上为$-1$的反射的不动点集。

::: check chk:rgeo-exp
1. 在$|v| \le \pi$的条件下，$\exp_p$在$S^2$上的导数在哪里不可逆？
2. 设$\varphi$是连通$M$上的等距变换，且$\varphi(p) = p$、$d\varphi_p = -1$。证明$\varphi \circ \varphi = 1$。
3. $S^2$上不是赤道的一条纬线，能否成为某个等距变换不动点集的一个连通分支？
:::
