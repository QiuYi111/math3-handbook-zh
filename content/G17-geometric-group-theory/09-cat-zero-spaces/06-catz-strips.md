---
title: 平坦条带
---

如果两条测地线彼此靠近，那么它们之间有一条平坦条带（@fig:catz-strip）。在本节中，线指的是测地线。两条线$c, c'$称为平行的，如果$d(c(t), c'(t))$对$t \in \mathbb{R}$有界。

::: theorem thm:catz-flat-strip (平坦条带定理)
设$c$和$c'$是CAT(0)空间$X$中的两条平行线。平移$c'$的参数后，存在数$D \geq 0$，使得
$$ d(c(s), c'(t))^2 = D^2 + (s - t)^2 \qquad \text{for all } s, t \in \mathbb{R} . $$ {#eq:catz-strip}
存在从条带$\mathbb{R} \times [0, D] \subset E^2$到包含这两条线的最小凸集的等距映射。它把$(t, 0)$映到$c(t)$，把$(t, D)$映到$c'(t)$。
:::

::: figure fig:catz-strip {fig=g17-catz-strip width=1.0}
(a) 两条平行线以及它们之间的条带。彩色线段上三角不等式取等号，这说明从平面条带出发的映射保持距离。(b) 三条两两平行的线，以及一条经过它们全部的路径。若在从$c_1$到$c_2$的路上有一个平移$b$，$c$就会太短。
:::

::: proof
*各条线之间的距离。* 对每个$a \in \mathbb{R}$，函数$t \mapsto d(c(t + a), c'(t))$在$\mathbb{R}$上是凸的且有界的，所以它是常数。因此$d(c(s), c'(t))^2 = h(s - t)$对某个连续函数$h$成立。由$\sqrt{h(u)} \geq |u| - \sqrt{h(0)}$可知，$h$有最小值$D^2$。平移$c'$的参数，使得$h(0) = D^2$。那么$c(0)$是$c$中离$c'(0)$最近的点，由@prop:catz-projection得到对所有$u$都有$h(u) \geq D^2 + u^2$。四边形$c(0), c(u), c'(u), c'(0)$的边为$|u|, D, |u|, D$，两条对角线的平方分别为$h(-u)$和$h(u)$。由@eq:catz-four-points
$$ h(u) + h(-u) \leq 2D^2 + 2u^2 . $$
所以$h(u) = D^2 + u^2$，即@eq:catz-strip。若$D = 0$，则$c = c'$。设$D > 0$。

*条带。* 对$\lambda \in [0, 1]$，设$c_\lambda(t)$是$[c(t), c'(t)]$上比例为$\lambda$处的点。设$\Phi(t, \lambda D) = c_\lambda(t)$。我们先证明$\Phi$不会把距离变大。设$p = (s, \lambda D)$，$q = (t, \mu D)$。由@eq:catz-strip，三角形$c(s), c(t), c'(t)$的比较三角形是$(s, 0), (t, 0), (t, D)$。所以$d(c(s), \Phi(q)) \leq |(s, 0) - q|$，同理$d(c'(s), \Phi(q)) \leq |(s, D) - q|$。点$\Phi(p)$位于$[c(s), c'(s)]$上比例为$\lambda$处。由@eq:catz-fraction和@eq:catz-stewart得$d(\Phi(p), \Phi(q)) \leq |p - q|$。

现在设$\lambda < \mu$。经过$p$和$q$的直线与两条边界线交于点$P = (s_0, 0)$和$Q = (t_0, D)$，顺序是$P, p, q, Q$。因此
$$ \begin{aligned} |P - Q| = d(\Phi(P), \Phi(Q)) &\leq d(\Phi(P), \Phi(p)) + d(\Phi(p), \Phi(q)) + d(\Phi(q), \Phi(Q)) \\ &\leq |P - p| + |p - q| + |q - Q| = |P - Q| . \end{aligned} $$
所有不等式都取等号，所以$d(\Phi(p), \Phi(q)) = |p - q|$。对$\lambda = \mu$，这由连续性推出。

*最小凸集。* 等距映射$\Phi$把线段映成测地线，而$X$中的测地线是唯一的。所以条带的像是凸集。包含$c$和$c'$的凸集包含所有线段$[c(t), c'(t)]$，从而包含整个像。
:::

这就是**平坦条带定理**。在$\mathbb{H}^2$中，如果拐角不在同一条线上，那么@prop:catz-examples第3部分的不等式是严格的。所以$\mathbb{H}^2$不包含$D > 0$的平坦条带，并且平行线有相同的像。

## 所有平行线

如果两条线$c, c'$满足@eq:catz-strip，无需平移，我们就说它们匹配。由该定理，每一条与$c$平行的线，经过一次平移后与$c$匹配。两条都与$c$匹配的线，彼此也匹配吗？平移在绕行的路上可能累加起来。下面的证明用一条路径排除了这种情况。

::: proposition prop:catz-product (平行线构成乘积)
设$c$是CAT(0)空间$X$中的一条线，设$X_c$是所有与$c$平行的线的并集。那么$X_c$是凸的，并且存在CAT(0)空间$Y$和等距映射$Y \times \mathbb{R} \to X_c$，把集合$\{y\} \times \mathbb{R}$映到与$c$平行的线上。如果$X$是完备的，那么$X_c$和$Y$也是完备的。
:::

::: proof
*没有平移。* 设$c_1$和$c_2$都与$c$匹配，距离分别为$D_1$和$D_2$。它们彼此平行，所以由@thm:catz-flat-strip存在$D_3 \geq 0$和平移$b$，满足$d(c_1(s), c_2(t))^2 = D_3^2 + (t - s + b)^2$。设$a = D_1 + D_2 + D_3$。对$s \in \mathbb{R}$，考虑这些点
$$ c(0) , \qquad c_1(D_1 s) , \qquad c_2((D_1 + D_3)s - b) , \qquad c(as - b) $$
（@fig:catz-strip）由@eq:catz-strip，它们的相邻距离分别为$D_1\sqrt{1 + s^2}$、$D_3\sqrt{1 + s^2}$和$D_2\sqrt{1 + s^2}$。第一个点和最后一个点的距离是$|as - b|$。所以$a^2(1 + s^2) \geq (as - b)^2$，即
$$ a^2 \geq b^2 - 2abs \qquad \text{for all } s \in \mathbb{R} . $$
这就推出$ab = 0$。如果$a = 0$，那么$c_1 = c = c_2$且$b = 0$。所以两种情形下都有$b = 0$，并且$c_1$和$c_2$匹配。

*乘积。* 设$Y$是所有与$c$匹配的线构成的集合，距离为$d(c_1, c_2) = d(c_1(0), c_2(0))$。由于任意两条都匹配，映射$(c_1, t) \mapsto c_1(t)$是从$Y \times \mathbb{R}$到$X_c$的等距映射。设$c_1, c_2 \in Y$。它们之间的条带由与$c_1$匹配的线组成。对与$c_1$匹配的线应用第一步，可知这些线也与$c$匹配。所以$X_c$包含这条条带，并且是凸的。又$\{c'(0) : c' \in Y\}$是凸的，所以$Y$是CAT(0)空间。

*完备性。* 如果$X$是完备的，$c_n \in Y$是柯西列，那么极限$c_\infty(t) = \lim c_n(t)$存在，并且$c_\infty$是一条与$c$匹配的线。所以$Y$和$X_c$是完备的。
:::

对$X = E^n$，空间$Y$是$E^{n-1}$。对$X = T \times \mathbb{R}$（树$T$，线$c = \{y\} \times \mathbb{R}$），它是$T$。

::: corollary cor:catz-min (最小位移点集是一个乘积)
设$g$是CAT(0)空间$X$的一个双曲等距变换。则$\operatorname{Min}(g)$与$Y \times \mathbb{R}$等距，其中$Y$是CAT(0)空间，且满足$g(y, t) = (y, t + \ell(g))$。若等距变换$h$作用于$X$并与$g$可交换，则$h$将$\operatorname{Min}(g)$映射到自身，并且存在$Y$上的等距变换$h'$和一个数$\tau(h)$，使得$h(y, t) = (h'(y), t + \tau(h))$成立。若$X$是完备的，则$Y$也是完备的。
:::

::: proof
由@prop:catz-axis可知，集合$\operatorname{Min}(g)$是直线$c$的并，其中$gc(t) = c(t + \ell(g))$。对于两条这样的直线$c, c'$，函数$d(c(t), c'(t))$以$\ell(g)$为周期。所以它有界，且$c, c'$平行。固定一条直线$c$，并按@prop:catz-product取$X_c = Y_c \times \mathbb{R}$。则$\operatorname{Min}(g)$是一族集合$\{y\} \times \mathbb{R}$的并。所以它是$Y \times \mathbb{R}$，其中$Y \subseteq Y_c$；而$Y$是凸的，因为$\operatorname{Min}(g)$是凸的。若$X$是完备的，则闭集$\operatorname{Min}(g)$完备，$Y$也完备。

设$hg = gh$。则$hc$仍是一条直线，且$ghc(t) = hc(t + \ell(g))$。因此，$h$将每条直线$\{y\} \times \mathbb{R}$映射到一条直线$\{h'(y)\} \times \mathbb{R}$，并将$(y, t)$映射到$(h'(y), t + \tau_y)$。两条直线$y, y'$之间的距离是$(y, 0)$与$(y', 0)$之间的距离，且只有第二坐标相等的点能实现这一距离。由于$h$保持距离，$h'$是等距变换，且$\tau_y = \tau_{y'}$。映射$h^{-1}$也与$g$可交换，因此$h'$是满射。
:::

::: check chk:catz-strips
1. 在树$T$与$\mathbb{R}$的乘积中，哪些直线与直线$c \subset T \times \{0\}$平行？
2. 设$h$是@ex:catz-isometries的滑动反射。求@cor:catz-min中$Y$、$h'$和$\tau(h)$在$g = h$及$g = h^2$处的值。
:::
