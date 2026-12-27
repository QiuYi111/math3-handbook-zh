---
title: 由对称性导出的测地线
---

测地线方程是非线性的，且大多数度量没有其解的公式。对称性在两个方面提供帮助：它给出一个沿每条测地线保持不变的量，或者它直接给出测地线本身。

::: proposition prop:rgeo-killing-clairaut (守恒量)
设$X$是$M$上的基灵向量场，$\gamma$是一条测地线。则$\langle X, \gamma' \rangle$沿$\gamma$是常数。
:::

::: proof
由@prop:lcc-killing知，$v \mapsto \nabla_v X$是斜对称的。所以
$$ \frac{d}{dt} \langle X, \gamma' \rangle = \langle \nabla_{\gamma'} X, \gamma' \rangle + \langle X, D_t \gamma' \rangle = 0 + 0 . $$
:::

::: example ex:rgeo-revolution (旋转度量)
度量$dr^2 + f(r)^2 d\theta^2$（其中$f > 0$）有基灵向量场$\partial_\theta$。所以测地线$(r(t), \theta(t))$有常数
$$ c = f(r)^2 \, \theta' . $$ {#eq:rgeo-clairaut}
设速度为$1$，设$\psi$为从$\partial_r$到$\gamma'$的夹角。则$f \theta' = \sin \psi$，因此$c = f \sin \psi$。这是克莱劳关系式（@thm:geo-clairaut）。速度给出
$$ r'^2 = 1 - \frac{c^2}{f(r)^2} . $$ {#eq:rgeo-turning}
所以测地线保持在$f \ge |c|$的区域内。假设在某个时刻$f(r) = |c| > 0$成立。则$r' = 0$成立。@eq:rgeo-geodesic的第一方程由@eq:lcc-warped-gamma得$r'' = f f' \theta'^2$。若$f' \ne 0$，则$r'' \ne 0$，因此$r$取严格极大或极小值，测地线折返。若$f' = 0$，则圆$r = \text{const}$是具相同速度的测地线，因此$\gamma$就是这个圆。
:::

半径为$2$和$1$的旋转环面有$f(r) = 2 + \cos r$，取值从$1$到$3$。一条单位速度测地线从外赤道出发，与子午线成角$\psi$，有$c = 3 \sin \psi$。若$|c| < 1$，它穿过孔洞。若$|c| = 1$，它越来越接近内赤道，但永远到不了。若$1 < |c| < 3$，它停留在外赤道附近的带状区域内，如@fig:rgeo-clairaut所示。若$|c| = 3$，它就是外赤道。

::: figure fig:rgeo-clairaut {fig=g8-rgeo-clairaut width=1.0}
半径为$2$和$1$的旋转环面上，从外赤道上一点出发的单位速度测地线，分别对应$c = 0$、$0.8$、$1.5$和$2.5$。(a) 环面上的可见部分。(b) 在坐标$\theta$和$r$下。$c = 0$和$c = 0.8$的线绕管一周。另外两条在$r = \pm\frac{2\pi}{3}$和$r = \pm\frac{\pi}{3}$处折返，此处$2 + \cos r = c$。
:::

## 李群

设$G$是一个带有双不变度量的李群。对于其李代数$\mathfrak{g}$中的元素$X$，令$\exp(tX)$为G4中由@thm:lgp-exponential生成的一参数子群。

::: proposition prop:rgeo-lie-group (双不变度量的测地线)
满足$\gamma(0) = g$和$\gamma'(0) = dL_g X$的测地线是$\gamma(t) = g \exp(tX)$，对所有$t \in \mathbb{R}$成立。因此，$e$处的黎曼指数映射就是群的指数映射。
:::

::: proof
曲线 $\gamma(t) = g \exp(tX)$是左不变向量场 $X^L$的积分曲线。由 @prop:lcc-biinvariant可知，$\nabla_{X^L} X^L = \frac12 [X^L, X^L] = 0$。因此，$D_t \gamma' = \nabla_{X^L} X^L = 0$沿 $\gamma$成立。
:::

@exr:rgeo-one-parameter给出了另一种证明。它仅使用左平移和右平移是等距变换这一事实，且不需要$\nabla$的公式。对于仅左不变的度量，该命题一般不成立（@exr:rgeo-euler）。

::: example ex:rgeo-so3 (旋转)
群$\mathrm{SO}(3)$在斜对称矩阵上具有双不变度量$\langle A, B \rangle = \frac12 \operatorname{tr}(A^\top B)$。斜对称矩阵$A$若满足$|A| = 1$，则对单位向量$n$有$x \mapsto n \times x$，且$\exp(tA)$是绕$n$旋转角$t$的旋转。因此，从$g$出发的测地线是$g \exp(tA)$：先做旋转$g$，再以恒定角速度$1$绕固定轴旋转。它在时间$2\pi$后闭合。所以$\mathrm{SO}(3)$的所有测地线都闭合，单位速度测地线的周期为$2\pi$。
:::

::: check chk:rgeo-symmetry
1. 一条$\mathbb{R}^n$的测地线从平移和旋转中获得哪些守恒量？
2. 在半径为$2$和$1$的环面上，一条测地线从外赤道出发，$\psi = 30^\circ$。它在何处折返？
3. 环面$\mathbb{R}^n/\mathbb{Z}^n$作为李群，其测地线是什么？
:::
