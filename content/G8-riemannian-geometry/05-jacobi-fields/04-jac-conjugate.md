---
title: 共轭点
---

::: definition def:jac-conjugate (共轭点)
设$\gamma \colon [0, b] \to M$是一条非常数的测地线，设$p = \gamma(0)$，$0 < t_0 \le b$。若存在沿$\gamma$的雅可比场$J \ne 0$，满足$J(0) = 0$和$J(t_0) = 0$，则称点$\gamma(t_0)$是**沿测地线的共轭点**，它沿$\gamma$与$p$共轭。这些场构成的空间的维数称为它的重数。$p$的**共轭轨迹**是从$p$出发的所有测地线上的第一个共轭点的集合。
:::

*重数至多为 $n - 1$。* 具有 $J(0) = 0$ 的雅可比场构成一个维数为 $n$ 的空间，由 $J'(0)$ 的选择决定。场 $t\gamma'(t)$ 属于该空间，且仅在 $0$ 处消失。因此，也在 $t_0$ 处消失的场构成一个真子空间。由 @exr:jac-two-zeros 知，它们与 $\gamma'$ 正交。

::: example ex:jac-sphere (球面与其他模型空间)
在$S^n$（$n \ge 2$）上，满足$J(0) = 0$和$J \perp \gamma'$的场是$\sin t \, E(t)$，其中$E$平行。它们都在$t = \pi$处为零，且之前都不为零。所以第一个共轭点是$-p$，重数为$n - 1$，这是可能的最大值。$p$的共轭轨迹是一个点。在$\mathbb{R}^n$和$\mathbb{H}^n$中，函数$t$和$\sinh t$在$0$之后没有零点，因此没有共轭点。
:::

## 指数映射的临界值

::: theorem thm:jac-conjugate-critical (共轭点)
1. 设 $v \in \mathcal{E}_p$，并设 $v \ne 0$ 和 $\gamma(t) = \exp_p(tv)$。点 $\gamma(1)$ 与点 $p$ 沿 $\gamma$ 共轭，当且仅当 $d(\exp_p)_v$ 不可逆。其重数为 $\dim \ker d(\exp_p)_v$。因此，所有从 $p$ 出发的测地线中与 $p$ 共轭的点，是 $\exp_p$ 的临界值。
2. 沿测地线$\gamma \colon [0, b] \to M$仅有有限多个$\gamma(0)$的共轭点。
:::

::: proof
1. 由@prop:jac-dexp，$w \in \ker d(\exp_p)_v$成立当且仅当满足$J(0) = 0$和$J'(0) = w$的雅可比场也满足$J(1) = 0$。因此，$w \mapsto J$是从核到@def:jac-conjugate中空间的同构。在$v = 0$处导数是恒等映射，所以$0$不是临界点。

2. 我们可以假设 $|\gamma'| = 1$。设 $E_1, \dots, E_{n-1}$ 是沿 $\gamma$ 的平行场，它们在每个 $t$ 处构成 $\gamma'^\perp$ 的正交归一基。设 $J_c$ 是满足 $J_c(0) = 0$ 和 $J_c'(0) = E_c(0)$ 的雅可比场，并写出
$$ J_c(t) = \sum_a A_{ac}(t) \, E_a(t) . $$ {#eq:jac-matrix}
$(n-1) \times (n-1)$矩阵$A$满足$A'' + rA = 0$、$A(0) = 0$和$A'(0) = 1$，其中对称矩阵为$r = (\langle R_\gamma E_b, E_a \rangle)$。对$w \in \mathbb{R}^{n-1}$，向量$A(t)w$给出场的各分量，且满足$J'(0) = \sum_c w_c E_c(0)$。因此，$\gamma(t_0)$与$p$共轭，当且仅当$\det A(t_0) = 0$；其重数为$m = \dim \ker A(t_0)$。

一个恒等式。由@lem:jac-wronskian可知，$A'^{\mathsf{T}} A - A^{\mathsf{T}} A'$的各个项为常数，且在$t = 0$处为零。所以
$$ A'^{\mathsf{T}} A = A^{\mathsf{T}} A' . $$ {#eq:jac-lagrange}

靠近共轭点。设$N = \ker A(t_0)$和$w \in N$。对每个$u$，@eq:jac-lagrange给出$\langle A'(t_0) w, A(t_0) u \rangle = \langle A(t_0) w, A'(t_0) u \rangle = 0$。因此$A'(t_0)$将$N$映射到$A(t_0)$像的正交补空间。它在$N$上是单射，因为$A(t_0)w = 0$和$A'(t_0)w = 0$使场为零。两个空间的维数均为$m$，所以$A'(t_0)$将$N$映射到该补空间。

取$w_1, \dots, w_{n-1}$作为$\mathbb{R}^{n-1}$的一个基，其中$w_1, \dots, w_m \in N$。对于$t \to t_0$，向量$\frac{1}{t - t_0} A(t) w_i$满足$i \le m$时，其极限为$A'(t_0) w_i$；而$A(t) w_i$满足$i > m$时，其极限为$A(t_0) w_i$。这些极限是线性无关的。因此
$$ \det A(t) = (t - t_0)^m h(t) , \qquad \lim_{t \to t_0} h(t) \ne 0 , $$ {#eq:jac-order}
且$\det A$在$t_0$附近没有其他零点。在$0$附近有$A(t) = t(1 + O(t))$，因此对于小的$t > 0$不存在零点。函数$\det A$在紧区间$[0, b]$内的零点没有聚点，因此是有限个。
:::

## 共轭点与最短曲线

第三章表明，短的测地线是最短的。第七章将证明，测地线越过其第一个共轭点后就不再是最短的。但测地线也可能在没有共轭点的地方就不再是最短的。

::: example ex:jac-cylinder (圆柱体)
圆柱面$S^1 \times \mathbb{R}$是平坦的。因此在其平行标架中雅可比场是线性的，不存在共轭点。设$\gamma$以与圆周成$\alpha$的角绕圆柱面行进，其中$|\alpha| < \frac{\pi}{2}$。经过半圈后，在长度$\pi/\cos\alpha$处，它与以$\alpha$的角反向绕行的测地线相交（@fig:jac-cylinder）。两条测地线的长度相同。经过这一点之后，$\gamma$就不再是最短的：沿另一条测地线走到交点，再沿$\gamma$走。这条路径有角，因此由@cor:rgeo-shortest-is-geodesic的第2部分可知存在更短的路径。
:::

::: figure fig:jac-cylinder {fig=g8-jac-cylinder width=0.8}
从$p$到$q$、位于半径为$1$的圆柱面上的两条最短曲线。点$q$在对面的母线上，高出$1.6$。每条曲线的长度都是$\sqrt{\pi^2 + 1.6^2} = 3.526$。接近其中一条的测地线在$q$处并不汇集到一起，因此$q$不是$p$的共轭点。
:::

::: example ex:jac-spheroid (椭球体的赤道)
在半轴为$1, 1, c$的椭球面上，赤道是一条长度为$2\pi$的测地线，且沿其方向为$K = 1/c^2$（@ex:rcur-spheroid）。方程$f'' + f/c^2 = 0$的解为$c \sin(t/c)$。因此，第一个共轭点出现在长度$c\pi$处。当$c = \frac{1}{2}$时，这相当于赤道的四分之一；当$c = 2$时，相当于一圈完整旋转，但经过半圈后，另一半赤道同样较短。
:::

## 二维情形下的包络线

设$n = 2$，并设$\gamma_\alpha$为从$p$出发、与一固定方向成$\alpha$角的单位速度测地线。则$J_\alpha = \partial_\alpha \gamma_\alpha(t)$是满足$J_\alpha(0) = 0$和$|J_\alpha'(0)| = 1$的雅可比场。假设对每个$\alpha$，其第一个零点$\rho(\alpha) > 0$都存在。在零点$J_\alpha' \ne 0$处，故由隐函数定理可知$\rho$是光滑的。共轭点集是曲线$c(\alpha) = \gamma_\alpha(\rho(\alpha))$，且
$$ c'(\alpha) = J_\alpha(\rho(\alpha)) + \rho'(\alpha) \, \gamma_\alpha'(\rho(\alpha)) = \rho'(\alpha) \, \gamma_\alpha'(\rho(\alpha)) . $$ {#eq:jac-envelope}
所以共轭点集与每条测地线$\gamma_\alpha$相切：它是从$p$出发的测地线的包络线（@fig:jac-conjugate）。在$\rho'$变号处，$c$折回并出现尖点。因此，这些尖点对应于使$\rho$取严格极大或严格极小的方向。

::: figure fig:jac-conjugate {fig=g8-jac-conjugate width=1.0}
从半轴为$1$、$1.2$和$1.5$的椭球面上一点出发的测地线，从对面一侧观察。（a）每条测地线都画到其第一个共轭点为止。粗曲线是共轭点集，有四个尖点。（b）到共轭点的长度$\rho(\alpha)$。它有两个极大值和两个极小值。
:::

在三个半轴互不相同的椭球面上，每个非脐点的共轭点集恰好有四个尖点。Itoh 和 Kiyohara 证明了这一点 [@itohkiyohara2004]。习题@exr:jac-four-cusps对它进行了检验。

::: check chk:jac-conjugate
1. 求$p$沿$S^n$的长度为$5\pi$的大圆的共轭点，包含重数。
2. 设$\exp_p$是从$B_\rho(0)$到其像的微分同胚。这个球内的某点能否沿其一条射线与$p$共轭？
3. 在维数为$2$时，若$\rho(\alpha)$是常数，共轭点集是什么？
:::
