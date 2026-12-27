---
title: 体积
---

设$n \ge 2$，并设$\gamma \colon [0, b] \to M$为从$p$出发的单位速度测地线。由@eq:jac-matrix构成的矩阵$A$的各列是满足在$p$处为零且与$\gamma'$正交的雅可比场的一组基，且
$$ A'' + R_\gamma A = 0 , \qquad A(0) = 0 , \quad A'(0) = 1 , $$ {#eq:jac-matrix-equation}
其中$R_\gamma$也表示它在$\gamma'^\perp$上、标架$E_1, \dots, E_{n-1}$中的矩阵。

## 行列式的含义

::: definition def:jac-density (体积密度)
函数$\theta(t) = \det A(t)$是沿$\gamma$的**测地极坐标下的体积密度**。对于满足$\gamma'(0) = \xi$的测地线，我们写作$\theta(t, \xi)$。
:::

它与标架无关，因为换用另一个标架时，会通过常数正交矩阵$B$把$A$变为$BAB^{-1}$。设$\exp_p$将$B_\rho(0)$微分同胚地映到其像$B_\rho(p)$上，并设$\Phi(r, \xi) = \exp_p(r\xi)$如@prop:jac-constant中所示。由@eq:jac-polar可知，$d\Phi$把正交基$\partial_r, E_1(0), \dots, E_{n-1}(0)$映为$\gamma'(r), J_1(r), \dots, J_{n-1}(r)$。这些向量张成一个体积为$|\det A(r)|$的平行多面体。因此，对$B_\rho(p)$中每个具有紧支集的连续函数$F$，
$$ \int_{B_\rho(p)} F \, dV_g = \int_{S^{n-1}} \int_0^\rho F(\exp_p(r\xi)) \, \theta(r, \xi) \, dr \, d\xi . $$ {#eq:jac-polar-volume}
这里$d\xi$是$T_pM$中单位球的测度，而由下一命题可知，对$0 < r < \rho$有$\theta > 0$。

::: example ex:jac-densities (三维模型空间)
对于常曲率$k$，我们有$A = \mathrm{sn}_k(t) \cdot 1$，因此$\theta = \mathrm{sn}_k(t)^{n-1}$。对于$n = 3$，在$S^3$上这是$\sin^2 r$，在$\mathbb{R}^3$上这是$r^2$，在$\mathbb{H}^3$上这是$\sinh^2 r$。$S^3$中半径为$r$的球，其体积为$4\pi \int_0^r \sin^2 s \, ds = 2\pi(r - \sin r \cos r)$，如@ex:rcur-balls所示。
:::

## 径向曲率方程

::: proposition prop:jac-radial (矩阵 $A'A^{-1}$)
假设$p$在$\gamma$上没有共轭点在$0 < t < t_1$上。在这个区间上$\det A > 0$，并且矩阵$U = A' A^{-1}$是对称的，且满足
$$ U' + U^2 + R_\gamma = 0 . $$ {#eq:jac-radial}
对于$t \to 0$我们有$U = \frac{1}{t} \cdot 1 - \frac{t}{3} R_\gamma(0) + O(t^2)$。
:::

::: proof
对于小的$t > 0$，我们有$\det A(t) = t^{n-1}(1 + O(t)) > 0$。它在$(0, t_1)$中没有零点，因此保持为正。把$A'^{\mathsf{T}} A = A^{\mathsf{T}} A'$（@eq:jac-lagrange）左乘$(A^{-1})^{\mathsf{T}}$，右乘$A^{-1}$。结果是$U^{\mathsf{T}} = U$。$A^{-1}$的导数是$-A^{-1} A' A^{-1}$，所以
$$ U' = A'' A^{-1} - A' A^{-1} A' A^{-1} = -R_\gamma - U^2 . $$
如同@prop:jac-taylor、$A = t - \frac{t^3}{6} R_\gamma(0) + O(t^4)$和$A' = 1 - \frac{t^2}{2} R_\gamma(0) + O(t^3)$一样。所以$U = \frac{1}{t} \big( 1 - \frac{t^2}{2} R_\gamma(0) \big) \big( 1 + \frac{t^2}{6} R_\gamma(0) \big) + O(t^2)$。
:::

我们称@eq:jac-radial为**径向曲率方程**。矩阵$U$是围绕$p$的球面的形状。设$X = \partial_r$是正规球内沿射线方向的单位场。与半径为$t$的球面相切的向量$J(t)$来自一族射线$f(s, t)$，并且$\nabla_J X = D_s \partial_t f = J' = UJ$。所以，在@def:rcur-second-form的记号下$U = -S_X$。在$\mathbb{R}^n$中它是$\frac{1}{t}$，即半径为$t$的球面的曲率。

## 关于里奇曲率的一个不等式

::: proposition prop:jac-volume-density (密度的凹性)
设$n \ge 2$，并且在$\gamma$上，对$0 < t < t_1$，$p$没有共轭点。在此区间上
$$ \big( \theta^{1/(n-1)} \big)'' \le -\frac{\operatorname{Ric}(\gamma', \gamma')}{n - 1} \, \theta^{1/(n-1)} . $$ {#eq:jac-density-inequality}
当且仅当$U(t)$是单位矩阵的倍数时，$t$才成立。
:::

::: proof
由@prop:jac-radial，$\theta > 0$，又$U$是对称的。行列式的导数是$\theta' = \theta \operatorname{tr}(A'A^{-1}) = \theta \, h$，其中$h = \operatorname{tr} U$。@eq:jac-radial的迹为
$$ h' = -\operatorname{tr} U^2 - \operatorname{Ric}(\gamma', \gamma') , $$ {#eq:jac-trace}
因为$\operatorname{tr} R_\gamma = \sum_a \langle R(E_a, \gamma')\gamma', E_a \rangle = \operatorname{Ric}(\gamma', \gamma')$。设$\mu_1, \dots, \mu_{n-1}$为对称矩阵$U$的特征值。由柯西–施瓦茨不等式
$$ h^2 = \Big( \sum_a \mu_a \Big)^2 \le (n - 1) \sum_a \mu_a^2 = (n-1) \operatorname{tr} U^2 , $$
当且仅当所有$\mu_a$相等时，成立等号。设$\varphi = \theta^{1/(n-1)}$，则$\varphi' = \frac{h}{n-1} \varphi$且
$$ \varphi'' = \frac{\varphi}{n-1} \Big( h' + \frac{h^2}{n-1} \Big) \le \frac{\varphi}{n-1} \big( h' + \operatorname{tr} U^2 \big) = -\frac{\operatorname{Ric}(\gamma', \gamma')}{n-1} \, \varphi . $$
:::

在常曲率空间中，$\varphi = \mathrm{sn}_k$成立且取等号。若$\operatorname{Ric} \ge 0$，则$\varphi$在第一个共轭点之前是凹的。对于$\mathbb{H}^n$，这一点不成立，因为$\sinh$是凸的。在第一个共轭点之后，$\theta$可以为负。

::: example ex:jac-product-density ($S^2 \times \mathbb{R}$中的射线)
设$\gamma' = s \, e + c \, \partial_z$，其中单位向量$e$与$S^2$相切，$s > 0$且$s^2 + c^2 = 1$。设$E_1 \perp e$与$S^2$相切，且$E_2 = c \, e - s \, \partial_z$。由@eq:rcur-product得$R_\gamma E_1 = s^2 E_1$和$R_\gamma E_2 = 0$。因此雅可比场为$\frac{\sin st}{s} E_1$和$t E_2$，并且
$$ \theta(t) = \frac{t \sin st}{s} , \qquad \operatorname{Ric}(\gamma', \gamma') = s^2 . $$ {#eq:jac-product-density}
第一个共轭点在$t = \frac{\pi}{s}$处。在此之前$\varphi = \theta^{1/2}$是凹的，并且它位于取等号时方程的解$\mathrm{sn}_{s^2/2}$之下，如同@exr:jac-hundred（@fig:jac-density）的解法一样。
:::

::: figure fig:jac-density {fig=g8-jac-density width=1.0}
函数$\theta^{1/2}$沿$S^2 \times \mathbb{R}$的射线，在（a）$s = 1$和（b）$s = \frac{1}{2}$的情形下，直到第一个共轭点$\frac{\pi}{s}$。它是凹的。虚线曲线为$\mathrm{sn}_{s^2/2}$，是@eq:jac-density-inequality中取等号的解。
:::

::: check chk:jac-volume
1. 在半径为$a$、维度为$n$的球面上计算$U$和$\theta$。
2. 设 $\operatorname{Ric} \ge 0$。证明 $\theta(t) \le t^{n-1}$ 至第一个共轭点为止。
3. @eq:jac-density-inequality的证明中，在哪里用到了$U$的对称性？
:::
