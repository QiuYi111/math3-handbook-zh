---
title: 轴
---

$H$的一个没有不动点的等距变换，可以像平面平移那样让每个点沿一条直线移动。对$H$的等距变换$\varphi$，令$\delta_\varphi(x) = d(x, \varphi(x))$。若$c$是测地线，则$\varphi \circ c$也是测地线，因此由@prop:chad-convex的2可知，$\delta_\varphi$是测地凸的。

::: definition def:chad-axial (轴)
$H$的等距变换$\varphi$称为**轴向等距变换**，如果存在一条单位速度测地线$c \colon \mathbb{R} \to H$和一个数$\ell > 0$，使得对所有$t$都有$\varphi(c(t)) = c(t + \ell)$。这时集合$c(\mathbb{R})$称为$\varphi$的一条*轴*。
:::

::: proposition prop:chad-axis (最小位移)
设$\varphi$是$H$的一个等距变换。

1. 若$\delta_\varphi$有正的最小值，且在$x$处取到，则经过$x$和$\varphi(x)$的测地线是$\varphi$的一条轴。
2. 若$\varphi$有一条轴，其数为$\ell$，则$\delta_\varphi \ge \ell$在$H$上成立，且仅在轴上的点取等号。因此$\varphi$没有不动点，并且所有轴对应的数$\ell$都相同。
3. 设$M$紧致、连通，且$K \le 0$。则万有覆叠的每个覆叠变换，除$\mathrm{id}$外，都是轴向的。
:::

::: proof
对于1，设$\ell = \delta_\varphi(x) > 0$，令$c$为满足$c(0) = x$和$c(\ell) = \varphi(x)$的单位速度测地线。令$m = c(\frac{\ell}{2})$。沿$c$从$m$走到$\varphi(x)$，再沿$\varphi \circ c$从$\varphi(x)$走到$\varphi(m)$，这条曲线长度为$\frac{\ell}{2} + \frac{\ell}{2} = \ell \le \delta_\varphi(m)$。所以它是最短曲线，由@cor:rgeo-shortest-is-geodesic知它在$\varphi(x)$处没有拐角。因此$\varphi \circ c$与$t \mapsto c(t + \ell)$在$t = 0$处速度相同，从而它们相等。

对于2，设$x \in H$，令$c$为轴，并令$D = d(x, c(0))$。对$k \ge 1$，等距变换$\varphi^k$把$c(0)$映到$c(k\ell)$。所以
$$ k\ell = d(c(0), \varphi^k(c(0))) \le D + d(x, \varphi^k(x)) + D \le 2D + k \, \delta_\varphi(x) . $$
除以$k$，令$k \to \infty$。得$\delta_\varphi(x) \ge \ell$。在每条轴上，$\delta_\varphi$为其数值，因此所有数值相等。若$\delta_\varphi(x) = \ell$，则由1可知存在一条通过$x$的轴。

对于3，由@exr:hori-deck的解可得其最小位移为正且能取到。它是一个自由同伦类中最短闭曲线的位移。现在用1。
:::

::: example ex:chad-plane-isometries (双曲平面的三个等距变换)
设$\mathbb{H}^2$为带$z = x + iy$的上半平面。由@eq:rmet-half-space-distance得$\sinh^2 \frac{d(z, w)}{2} = \frac{|z - w|^2}{4 \operatorname{Im} z \operatorname{Im} w}$。

由$\varphi(z) = 4z$得到$\sinh \frac{\delta(z)}{2} = \frac{3}{4} \cdot \frac{|z|}{y}$。最小值为$\log 4 \approx 1.386$，恰好在直线$x = 0$上取得，这条直线是唯一的轴。

由$\varphi(z) = z + 1$得到$\sinh \frac{\delta(z)}{2} = \frac{1}{2y}$。位移为正，但当$y \to \infty$时它趋于$0$。它没有不动点，也没有轴。

等距变换$\varphi(z) = -1/z$有不动点$i$，因此没有轴。
:::

离轴越远，位移越大，如@fig:chad-axis所示。

::: figure fig:chad-axis {fig=g8-chad-axis width=0.8}
$\mathbb{H}^2$的一个轴向等距变换，位移参数为$\ell = 0.9$。它把轴上的点$y$移动$0.9$，把到轴距离为$1$的点$x$移动$1.335$。点$\varphi^k(x)$在一条到轴等距的曲线上，这条曲线不是测地线。
:::

前两个商空间的差别就在这里。度量$dr^2 + \cosh^2(r) \, d\theta^2$所在的$\mathbb{R} \times S^1$中，曲率为$K = -1$，并且不计参数，只有一条闭测地线，即圆$r = 0$。度量$dr^2 + e^{2r} d\theta^2$的曲率也是$K = -1$，但没有闭测地线（@exr:chad-no-closed）。这两个空间在群$\mathbb{Z}$作用下都是完备的，但都不紧致。

## 两条轴

平面的一个平移有无穷多条轴，而且它们互相平行。下面的引理说明，平行的测地线迫使曲率为$0$。

::: lemma lem:chad-flat-strip (平坦长条)
设$c_0, c_1 \colon \mathbb{R} \to H$是单位速度测地线，且$d(c_0(s), c_1(s))$在$s \in \mathbb{R}$上有界。则把$c_1$的参数平移后，对每个$s$，$c_1(s)$是$c_1(\mathbb{R})$到$c_0(s)$的最近点，且距离$a = d(c_0(s), c_1(s))$为常数。若$a > 0$，则存在映射$F \colon \mathbb{R} \times [0, a] \to H$，满足$F(s, 0) = c_0(s)$、$F(s, a) = c_1(s)$，并且
$$ d(F(u), F(v)) = |u - v| \qquad \text{for all } u, v \in \mathbb{R} \times [0, a] . $$ {#eq:chad-strip}
所以像是一个嵌入的、完全测地的、平坦的条带。
:::

这就是**平坦长条引理**。*思路*：有界凸函数在$\mathbb{R}$上是常数。因此在@eq:chad-second中有$E'' = 0$，并且积分中的两项都为零。

::: proof
*平移。* 对$b \in \mathbb{R}$，函数$D_b(s) = d(c_0(s), c_1(s + b))$是凸的，并且$|D_b - D_0| \le |b|$。所以它在$\mathbb{R}$上有界，从而是常数。数$D_b$连续依赖于$b$，并且$D_b \ge |b| - D_0$。所以它取到最小值$a$。我们平移$c_1$的参数，使这一点出现在$b = 0$。于是对所有$s, s'$都有$d(c_0(s), c_1(s')) = D_{s' - s} \ge a = d(c_0(s), c_1(s))$。所以$c_1(s)$是$c_1(\mathbb{R})$到$c_0(s)$的最近点，$c_0(s)$是$c_0(\mathbb{R})$到$c_1(s)$的最近点。若$a = 0$，则两条测地线相同。令$a > 0$。

*带状区域。* 设$F(s, \cdot) \colon [0, a] \to H$为从$c_0(s)$到$c_1(s)$的单位速度测地线，其中$T = \partial_t F$、$J = \partial_s F$。由@cor:rgeo-perpendicular知，在$t = 0$和$t = a$处有$\langle J, T \rangle = 0$。距离是常数，因此对$F(s, at)$应用$E'' = 0$中的@eq:chad-second。积分号下的两项都至少为$0$，所以$D_t J = 0$且$\langle R(J, T)T, J \rangle = 0$。由$D_t J = 0$和$D_t T = 0$可知，$|J|$和$\langle J, T \rangle$不依赖于$t$。因此$J, T$在每一点都是正交归一的。

*直线趋于测地线。* 我们有$D_t T = 0$和$D_s T = D_t J = 0$。还需证明$D_s J = 0$。对固定点，形式$w \mapsto \langle R(w, J)J, w \rangle$是对称的，且至多为$0$。这是因为$K \le 0$，并且在$w = T$处它等于$0$。若向量使该形式取值为$0$，则该向量位于其核中，所以$R(T, J)J = 0$。由@eq:jac-commute
$$ D_t D_s J = D_s D_t J + R(T, J)J = 0 . $$
所以$D_s J$沿$F(s, \cdot)$平行。在$t = 0$处它是$D_s c_0' = 0$，所以处处都是$0$。现在设$u(\tau) = (s_0 + \alpha\tau, t_0 + \beta\tau)$是带状区域内的一条直线。$F \circ u$的速度为$\alpha J + \beta T$，其长度为常数$|(\alpha, \beta)|$，协变导数为$0$。所以$F \circ u$是一条测地线，$H$的每条测地线都是最短的。这就是@eq:chad-strip。
:::

@fig:chad-strip展示了一个来自圆柱的带状区域。

::: figure fig:chad-strip {fig=g8-chad-strip width=1.0}
(a) 一个具有$K \le 0$的旋转曲面。两个粗圆是闭测地线，它们之间的部分是平坦圆柱。(b) 环面两个提升$c_0$和$c_1$之间的带状区域，位于万有覆盖中。两者都是同一覆叠变换的轴。在带状区域之外有$K < 0$。那里的细线与带状区域的距离为常数。它们不是测地线。
:::

::: corollary cor:chad-one-axis (两条轴)
在$H$中，一个等距变换的两个不同轴围成一个平坦带状区域。若$K < 0$在$H$上，则每个有轴的等距变换恰好有一条轴。
:::

::: proof
设$\varphi(c_i(t)) = c_i(t + \ell)$，其中$i = 0, 1$。由@prop:chad-axis知，两者的$\ell$相同。则$d(c_0(s), c_1(s))$关于$s$有周期$\ell$。它是连续的，因此有界，故@lem:chad-flat-strip适用。宽度为$a > 0$的带状区域，其上每一点都有一个曲率$K = \langle R(J, T)T, J \rangle = 0$的平面。
:::

::: check chk:chad-axes
1. $\mathbb{R}^2$中哪些平移以$x$轴为轴？它们都有哪些轴？
2. 一个紧致$M$（其中$K \le 0$）的万有覆盖，它的覆叠变换能具有$z \mapsto z + 1$的位移$\delta(z)$吗？
3. 平带引理的证明在哪里用到了$c_0$和$c_1$在整个$\mathbb{R}$上有定义？
:::
