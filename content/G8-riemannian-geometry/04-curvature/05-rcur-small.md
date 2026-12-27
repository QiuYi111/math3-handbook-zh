---
title: 小球与圆圈
---

## 正常坐标系中的度量

设$x$为$p$处的正规坐标（@prop:rgeo-normal-coordinates）。在这些坐标下，每条直线$t \mapsto tx$都是测地线，并且$g_{ij}(0) = \delta_{ij}$。

::: theorem thm:rcur-normal-expansion (度量的展开)
在$p$处的正规坐标中，$R_{ijkl}$和$\operatorname{Ric}_{kl}$在$p$处取值为
$$ g_{ij}(x) = \delta_{ij} - \tfrac{1}{3} R_{iklj} \, x^k x^l + O(|x|^3) , \qquad \sqrt{\det g(x)} = 1 - \tfrac{1}{6} \operatorname{Ric}_{kl} \, x^k x^l + O(|x|^3) . $$ {#eq:rcur-normal}
:::

::: proof
*第一个恒等式。* 直线$t \mapsto tx$是测地线，因此$\Gamma^k_{ij}(tx) \, x^i x^j = 0$。将指标降下来，得到
$$ \big( \partial_j g_{ik} - \tfrac{1}{2} \, \partial_i g_{jk} \big)(tx) \, x^j x^k = 0 . $$ {#eq:rcur-line}
它与$x^i$的乘积是$\frac{1}{2} \frac{d}{dt} \big( g_{jk}(tx) x^j x^k \big) = 0$。所以对所有$y$，$g_{jk}(y) y^j y^k = |y|^2$成立。对$y^i$求导，并令$y = tx$，得$t \, \partial_i g_{jk}(tx) \, x^j x^k = 2 \big( x^i - g_{ik}(tx) x^k \big)$。设$h_i(t) = g_{ik}(tx) x^k - x^i$。由@eq:rcur-line，导数$h_i'(t) = \partial_j g_{ik}(tx) \, x^j x^k$是$\partial_i g_{jk}(tx) x^j x^k$的一半。故$t h_i' = -h_i$，且$t h_i(t)$为常数。它在$t = 0$处等于$0$。因此$h_i = 0$，并且
$$ g_{ik}(x) \, x^k = x^i \qquad \text{for all small } x . $$ {#eq:rcur-radial}

*泰勒系数。* 用$g_{ij,k}$和$g_{ij,kl}$分别表示在$0$处的一阶和二阶导数。@eq:rcur-radial中$2$阶的部分对所有$x$都是$g_{ik,l} \, x^k x^l = 0$。所以$g_{ik,l}$关于$k, l$是反对称的，关于$i, k$是对称的。那么它是$0$：每类交换做三次，回到原位，符号为$-1$。$3$阶的部分对所有$x$都是$g_{ij,kl} \, x^j x^k x^l = 0$。对$j, k, l$的排列求和为$0$，所以
$$ g_{ij,kl} + g_{ik,lj} + g_{il,jk} = 0 . $$ {#eq:rcur-cyclic}

*二次部分。* 固定$x$和$i, j$，记指标$x$表示对$x^k$求和，例如$g_{ij,xx} = g_{ij,kl} x^k x^l$。设$a = g_{ij,xx}$。由@eq:rcur-cyclic，令后三个指标中的两个等于$x$，得$a = -2 g_{ix,jx}$。交换$i$和$j$，得$a = -2 g_{jx,ix}$。由@eq:rcur-cyclic，令第一个指标为$x$，得$g_{xi,jx} + g_{xj,xi} + g_{xx,ij} = 0$，故$g_{xx,ij} = a$。一阶导数在$0$处为零，所以由@eq:rcur-chart得
$$ R_{ixxj} = \tfrac{1}{2} \big( g_{xj,ix} + g_{ix,xj} - g_{xx,ij} - g_{ij,xx} \big) = \tfrac{1}{2} \big( {-\tfrac{a}{2}} - \tfrac{a}{2} - a - a \big) = -\tfrac{3}{2} \, a . $$
所以$g_{ij}$的二次部分是$\frac{1}{2} a = -\frac{1}{3} R_{iklj} x^k x^l$。泰勒公式中的其余部分是$O(|x|^3)$，因为$g$是光滑的。

*行列式。* 对于小矩阵$A$，$\sqrt{\det(1 + A)} = 1 + \frac{1}{2} \operatorname{tr} A + O(|A|^2)$。这里$\operatorname{tr} A = -\frac{1}{3} \sum_i R_{ikli} x^k x^l + O(|x|^3)$，且$\sum_i R_{ikli} = \operatorname{Ric}_{kl}$。
:::

所以$R$在$p$处给出正规坐标下度量的所有二阶导数，没有其他数值剩下。在单位向量$v$的方向上，距离$t$处的体积密度是$1 - \frac{1}{6} \operatorname{Ric}(v, v) t^2 + O(t^3)$。

## 体积与长度

设$\omega_n$是$\mathbb{R}^n$中单位球的体积，设$B_r(p)$是以$p$为心、半径为$r$的球。当$r$较小时，它是$\{ |x| < r \}$在正规坐标下的像（@thm:rgeo-locally-shortest）。

::: corollary cor:rcur-small-balls (小球与圆圈)
1. 当$r \to 0$时
$$ \frac{\mathrm{vol}(B_r(p))}{\omega_n r^n} = 1 - \frac{\operatorname{scal}(p)}{6(n+2)} \, r^2 + O(r^4) . $$ {#eq:rcur-ball}
2. 设$u, v$在$T_pM$中正交归一。曲线$c_r(\theta) = \exp_p(r \cos\theta \, u + r \sin\theta \, v)$（$0 \le \theta \le 2\pi$）的长度为
$$ L(c_r) = 2\pi r \Big( 1 - \frac{K(u, v)}{6} \, r^2 + O(r^3) \Big) . $$ {#eq:rcur-circle}
:::

::: proof
对于第1题，在$\{ |x| < r \}$上积分$\sqrt{\det g}$。$x^k x^l$的积分对$k \ne l$为$0$；对$k = l$为$\frac{1}{n} \int |x|^2 dx = \frac{\omega_n}{n+2} r^{n+2}$。所以二次项给出$-\frac{1}{6} \operatorname{scal}(p) \frac{\omega_n}{n+2} r^{n+2}$。$3$阶的泰勒项是奇次项，积分为$0$。其余部分是$O(|x|^4)$。

对于第2题，取坐标使$\partial_1 = u$和$\partial_2 = v$在$p$处成立。在$x = c_r(\theta)$处，速度沿$\tau = -\sin\theta \, u + \cos\theta \, v$方向为$r\tau$，沿$\xi = \cos\theta \, u + \sin\theta \, v$方向为$x = r\xi$。由@eq:rcur-normal，其长度的平方为$r^2 \big( 1 - \frac{1}{3} R(\tau, \xi, \xi, \tau) r^2 + O(r^3) \big)$。向量对$\tau, \xi$在$u, v$所在的平面内正交归一，所以$R(\tau, \xi, \xi, \tau) = K(u, v)$。取平方根，再积分。
:::

::: example ex:rcur-balls (三个模型空间中的球)
在$S^3$中，半径为$r$的球，其体积为$4\pi \int_0^r \sin^2 s \, ds = 2\pi (r - \sin r \cos r)$，由@eq:rmet-warped-volume给出。它与$\frac{4\pi}{3} r^3$的比值为$\frac{3(r - \sin r \cos r)}{2r^3}$。取$\operatorname{scal} = 6$和$n = 3$，公式预测为$1 - \frac{r^2}{5}$。当$r = \frac{1}{2}$时，比值为$0.951174$，预测为$0.95$。当$r = 1$时，分别为$0.818027$和$0.8$。在$\mathbb{H}^3$中，比值分别为$1.051207$和$1.220145$，对应的预测为$1.05$和$1.2$（@fig:rcur-small-balls）。
:::

::: figure fig:rcur-small-balls {fig=g8-rcur-small-balls width=1.0}
（a）半径为$r$的球体积与$\mathbb{R}^3$中球体积之比，分别对应$\mathbb{H}^3$、$\mathbb{R}^3$和$S^3$。虚线抛物线为$1 + \frac{r^2}{5}$和$1 - \frac{r^2}{5}$。（b）比值与抛物线之差，再除以$r^4$。它在两个空间中的极限均为$\frac{2}{105}$，所以误差是$4$阶的。
:::

反之，小圆的长度给出所有截曲率，且由@prop:rcur-sectional-determines可得整个张量$R$。

::: check chk:rcur-small
1. 在曲率为$K = -1$的曲面上，一个半径为$0.1$的小圆盘。它的边界比$0.2\pi$长还是短？大约相差多少？
2. 流形$S^2 \times \mathbb{H}^2$具有$\operatorname{scal} = 0$。@cor:rcur-small-balls对其小球说了什么？
3. 对常曲率$k$的度量，写出@eq:rcur-normal。
:::
