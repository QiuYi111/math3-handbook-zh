---
title: 基灵与霍普夫定理
---

修正$n \ge 2$和$k \in \mathbb{R}$。*模型空间*$M_k^n$在$k > 0$时是$\mathbb{R}^{n+1}$中半径为$1/\sqrt{k}$的球面，在$k = 0$时是空间$\mathbb{R}^n$，在$k < 0$时是$\mathbb{H}^n$连同其度量乘以$1/|k|$。它完备且单连通，且具有常曲率$k$。令$D_k = \pi/\sqrt{k}$对于$k > 0$，令$D_k = \infty$对于$k \le 0$。对每个$p$，映射$\exp_p$是从$T_pM_k^n$中半径为$D_k$的球体到$M_k^n$的微分同胚；当$k > 0$时，它是到$M_k^n$去掉点$-p$的微分同胚。

::: definition def:scc-space-form (空间形式)
**空间形式**是维数为$n \ge 2$的完备连通黎曼流形，且具有常截面曲率。
:::

在维度$1$中没有曲率。维度$1$的完备连通流形是一条直线或一个圆，而$\mathbb{R}$通过局部等距覆盖它。

若$M_k^n$的一个等距变换群$\Gamma$以覆叠空间作用的方式作用，则$M_k^n/\Gamma$是一个空间形式（@prop:rmet-covering-metric，@thm:hori-covering）。**Killing-Hopf 定理**指出，不存在其他空间形式。

::: theorem thm:scc-killing-hopf (基灵，霍普夫)
设$M$为一个维数为$n$、曲率为$k$的空间形式。

1. 存在一个局部等距映射$F \colon M_k^n \to M$。它是$M$的万有覆叠。其覆叠群$\Gamma \cong \pi_1(M)$由等距变换构成，且$M$与$M_k^n/\Gamma$等距。
2. 设$\Gamma$和$\Gamma'$是$M_k^n$的等距变换群，且它们的作用均为覆叠空间作用。那么$M_k^n/\Gamma$和$M_k^n/\Gamma'$等距，当且仅当存在$M_k^n$的等距变换$\psi$使得$\psi \Gamma \psi^{-1} = \Gamma'$。
:::

*第 1 步计划：* 给$T_pM$中的一个球赋上由$\exp_p$拉回的度量。这个球是模型的一个复制品。当$k > 0$时，它缺少一个点，第二个中心可以补上这个缺口。

::: proof
*第 1 部分：从一个中心出发的局部等距映射。* 设$p \in M$，并设$B \subseteq T_pM$为以$0$为中心、半径为$D_k$的开球。由@prop:jac-constant可知，沿从$p$出发的测地线、在$0$处为零且与测地线正交的雅可比场是$\mathrm{sn}_k(t)E(t)$。它在$0 < t < D_k$内没有零点。因此$\exp_p$在$B$（@thm:jac-conjugate-critical）上是局部微分同胚，且$h = \exp_p^* g$是$B$上常曲率为$k$的度量。射线$t \mapsto tv$是$h$的测地线，因为$\exp_p \colon (B, h) \to M$是局部等距映射。所以$h$在$0$处的指数映射是$B$的恒等映射。

设$\bar{p} \in M_k^n$，并设$L \colon T_pM \to T_{\bar{p}}M_k^n$是线性等距。对每个$\rho < D_k$，$(B, h)$在$0$处的指数映射，以及$M_k^n$在$\bar{p}$处的指数映射，都是半径为$\rho$的球上的微分同胚。由@thm:jac-local-isometry，在这些球之间恰有一个等距，它把$0$映到$\bar{p}$，且导数为$L$。由唯一性，这些等距对所有$\rho < D_k$拼合起来。结果是一个等距$\varphi$：当$k \le 0$时，它从$(B, h)$满射到$M_k^n$；当$k > 0$时，满射到$M_k^n \setminus \{-\bar{p}\}$。于是$F = \exp_p \circ \varphi^{-1}$是到$M$中的局部等距，且$F(\bar{p}) = p$、$dF_{\bar{p}} = L^{-1}$。

*缺失的点。* 设$k > 0$，并选取$\bar{q} \in M_k^n$满足$\bar{q} \ne \pm\bar{p}$。以$\bar{q}$为中心的构造给出一个局部等距映射$F' \colon M_k^n \setminus \{-\bar{q}\} \to M$，满足$F'(\bar{q}) = F(\bar{q})$和$dF'_{\bar{q}} = dF_{\bar{q}}$。维数为$n \ge 2$的球面去掉两个点后仍是连通的。因此在$M_k^n \setminus \{-\bar{p}, -\bar{q}\}$上有$F = F'$，由@thm:rgeo-isometry-rigidity给出。两者共同定义了整个球面上的一个局部等距映射，我们仍把它记作$F$。

*商空间。* 因为$M_k^n$完备且$M$连通，所以$F$是到$M$的覆叠映射（@thm:hori-covering）。$M_k^n$单连通，因此这是万有覆叠，其覆叠群$\Gamma$同构于$\pi_1(M)$，且在每条纤维上可传递地作用（@thm:covr-deck-group）。由@prop:rmet-covering-metric可知，$\Gamma$中的元素都是等距变换。在均匀覆叠的连通开集上，各叶被置换而没有固定的叶，因此$\Gamma$具有覆叠空间作用。映射$M_k^n/\Gamma \to M$是双射且是局部等距，所以它是等距。

*第 2 部分。* 设$q$和$q'$为两个商映射。若$\psi\Gamma\psi^{-1} = \Gamma'$，则$\psi$把$\Gamma$的轨道映到$\Gamma'$的轨道。因此它诱导商空间之间的双射局部等距。反之，设$f \colon M_k^n/\Gamma \to M_k^n/\Gamma'$为等距。由@cor:covr-simply-connected-lift可知，映射$f \circ q$可提升为映射$\psi \colon M_k^n \to M_k^n$，满足$q' \circ \psi = f \circ q$。它是局部等距，所以由@thm:hori-covering知它是覆叠映射；又因$M_k^n$单连通，它是双射。对于$\gamma \in \Gamma$
$$ q' \circ \psi\gamma\psi^{-1} = f \circ q \circ \gamma\psi^{-1} = f \circ q \circ \psi^{-1} = q' . $$
所以$\psi\gamma\psi^{-1}$是$q'$的覆叠变换，即$\Gamma'$中的一个元素。同样地，$\psi^{-1}\Gamma'\psi \subseteq \Gamma$。
:::

所以空间形式的几何性质体现在它的群中。当$k > 0$时，流形$M$是紧致的，且$\Gamma$是有限的。当$k \le 0$时，模型具有$K \le 0$，因此由@cor:chad-torsion-free可知，$\Gamma$中除$1$外，每个元素的阶都是无限的。

::: pitfall pit:scc-conjugate (群的同构并不足够。)
两个空间形式即使具有相同的$k$、相同的维数和同构的群，也不一定等距。这些群必须在$M_k^n$的*所有*等距变换构成的群中共轭。正方形格和六角格的环面都有同样的群$\mathbb{Z}^2$。第 10.5 节给出了具有这一性质的棱镜空间。
:::

::: check chk:scc-killing-hopf
1. 证明中哪里用到了$M$的完备性？给出一个满足$K = 0$但不是$\mathbb{R}^2$的商流形的流形。
2. 为什么$k > 0$的证明需要第二个中心？
3. 曲率为$k > 0$的空间形式中，哪些是单连通的？
:::
