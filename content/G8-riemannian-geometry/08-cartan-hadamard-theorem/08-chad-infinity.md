---
title: 无穷远处的球面
---

在哈达玛流形中，每条单位速度测地线$c \colon [0, \infty) \to H$在任意两点之间都是最短的，所以它是一条射线。始终靠近的射线有相同的端点。

::: definition def:chad-boundary (无穷远点)
在$H$中，两条射线$c, c'$称为*渐近射线*，如果对$t \ge 0$，$d(c(t), c'(t))$有界。这是一个等价关系。其等价类的集合$H(\infty)$称为$H$的**无穷远处球面**，而$c(\infty)$是$c$所在的类。
:::

在$\mathbb{R}^n$中，射线$t \mapsto x + tu$和$t \mapsto x' + tu'$是渐近的，当且仅当$u = u'$。所以无穷远点就是一个方向。

::: proposition prop:chad-rays (每个点引出一条射线)
设$p \in H$，$\xi \in H(\infty)$。从$p$出发，属于类$\xi$的射线恰好有一条。若$c$是$\xi$中的射线，则从$p$出发的射线$\sigma$对所有$t \ge 0$都满足$d(\sigma(t), c(t)) \le d(p, c(0))$。
:::

*思路：* 连接$p$和点$c(s)$，并令$s \to \infty$。由余弦不等式可知，方向收敛。

::: proof
*至多一条。* 若$\sigma, \sigma'$是从$p$出发的渐近射线，则$d(\sigma(t), \sigma'(t))$是凸的、有界的，并且在$t = 0$处等于$0$。$[0, \infty)$上的有界凸函数不增加，所以它是$0$。

*收敛性。* 设$D = d(p, c(0))$，并设$r_s = d(p, c(s))$。令$v_s \in T_pH$为从$p$到$c(s)$的测地线$\sigma_s$的单位向量。由三角不等式得$|r_s - s| \le D$。设$D < s < t$。三角形$p, c(s), c(t)$的三边是$r_s, r_t, t - s$。由于$v_s$和$v_t$的夹角$\gamma$满足$2 \cos \gamma = 2 - |v_s - v_t|^2$，由@thm:chad-cosine得$(t - s)^2 \ge (r_t - r_s)^2 + r_s r_t |v_s - v_t|^2$。又$(t - s) - (r_t - r_s) \le 2D$，且$(t - s) + (r_t - r_s) \le 2(t - s)$。所以
$$ |v_s - v_t|^2 \le \frac{4D(t - s)}{(s - D)(t - D)} \le \frac{4D}{s - D} . $$ {#eq:chad-cauchy}
因此$v_s$在$s \to \infty$时收敛到单位向量$v$。设$\sigma(u) = \exp_p(uv)$。

*所在的类。* 测地线$\tau \mapsto \sigma_s(r_s \tau)$和$\tau \mapsto c(s\tau)$定义在$[0, 1]$上，在$\tau = 0$处距离为$D$，在$\tau = 1$处距离为$0$。由@prop:chad-convex知，两者之间的距离至多为$D$。对$\tau = \frac{u}{s}$，这给出$d(\sigma_s(u), c(u)) \le D + u|1 - \frac{r_s}{s}| \le D + \frac{uD}{s}$。对$s \to \infty$，得到$d(\sigma(u), c(u)) \le D$。
:::

所以对每个$p$，单位球面$S_pH = \{v \in T_pH : |v| = 1\}$通过$v \mapsto$$t \mapsto \exp_p(tv)$的类，与$H(\infty)$双射。我们给$H(\infty)$赋予一种拓扑，使这个映射成为同胚。

::: proposition prop:chad-boundary-topology (拓扑)
$H(\infty)$的拓扑不依赖于$p$。因此$H(\infty)$与$S^{n-1}$同胚，且$H$的每个等距变换都通过同胚作用在它上面。
:::

::: proof
设$p, q \in H$且$D = d(p, q)$。对$v \in S_pH$和$s > D$，令$h_s(v) \in S_qH$为在$q$处指向$\exp_p(sv)$的单位向量。它连续依赖于$v$。由@eq:chad-cauchy，取$t \to \infty$并把$q$放在$p$的位置，其极限$h(v)$对所有$v$满足$|h_s(v) - h(v)|^2 \le \frac{4D}{s - D}$。因此$h \colon S_pH \to S_qH$是连续映射的一致极限，所以连续。它是基点变换。其逆是把$q$变为$p$的变换，可同样证明其连续。

等距变换$\varphi$把渐近射线映为渐近射线。取基点$p$和$\varphi(p)$时，它在$H(\infty)$上的作用为$d\varphi_p \colon S_pH \to S_{\varphi(p)}H$。
:::

在@fig:chad-infinity中，同一类的射线有相同的理想端点。

::: figure fig:chad-infinity {fig=g8-chad-infinity width=1.0}
(a) 从同一类的五个点出发的$\mathbb{H}^2$射线，以及这些点在时刻$0, 1, 2, 3$的位置。它们趋向于$\xi$。从$p$出发的虚线射线趋向于$\eta$。从$p$到$\xi$的射线，以及从它上方出发的射线，在时刻$0$到$4$的距离依次为$2.28$、$0.99$、$0.38$、$0.14$和$0.055$。(b) 平面中的渐近射线互相平行，且距离不变。
:::

::: proposition prop:chad-ball-model (双曲空间)
在$\mathbb{H}^n$的球模型中，每条射线$c$在$\mathbb{R}^n$中收敛到单位球面$S^{n-1}$上的一点。两条射线渐近，当且仅当它们有相同的极限，而$c(\infty) \mapsto \lim c(t)$是同胚$\mathbb{H}^n(\infty) \to S^{n-1}$。
:::

::: proof
从球心$0$出发的射线为$\sigma(t) = \tanh(\frac{t}{2}) u$，其中$|u| = 1$，且它们趋向于$u$。设$c$为一条射线，$\sigma$为从$0$出发的渐近射线，满足$d(\sigma(t), c(t)) \le D$。由@ex:rmet-hyperbolic-distance可得
$$ 2|\sigma(t) - c(t)|^2 = (\cosh d(\sigma(t), c(t)) - 1)(1 - |\sigma(t)|^2)(1 - |c(t)|^2) \le \cosh(D) \, (1 - |\sigma(t)|^2) \to 0 . $$
所以$c(t) \to u$。两条射线渐近，当且仅当它们有相同的$\sigma$，即相同的$u$。对基点$0$，映射$c(\infty) \mapsto u$就是$S^{n-1}$上的恒等映射，只差一个因子，即$0$处的度量与$\mathbb{R}^n$处的度量相差的因子。因此它是同胚。
:::

无穷远处的作用能区分@ex:chad-plane-isometries的等距变换。在上半平面中，无穷远点为$\mathbb{R} \cup \{\infty\}$。映射$z \mapsto 4z$固定其中两个点$0$和$\infty$，而$z \mapsto z + 1$只固定$\infty$。映射$z \mapsto -1/z$不固定任何点。若曲率至多为$-1$，则两个不同的无穷远点是一条测地线的两端（@exr:chad-join）。在平面中，只有相反的两个方向才是一条测地线的两端，而且这样的测地线有无穷多条。

::: check chk:chad-infinity
1. $\mathbb{R}^n$的平移在$\mathbb{R}^n(\infty)$上如何作用？
2. $\mathbb{R}(\infty)$有多少个点？
3. 设$\varphi$是$H$的一个轴等距变换。说出它在$H(\infty)$上固定的两个点。
:::
