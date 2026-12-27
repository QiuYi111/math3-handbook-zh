---
title: 射线、直线和闭合测地线
---

## 射线

::: definition def:hori-ray (射线和直线)
设$M$为连通黎曼流形。**测地射线**是单位速度的测地线$\gamma \colon [0, \infty) \to M$，它在任意两点之间是最短的：对所有$s, t \ge 0$都有$d(\gamma(s), \gamma(t)) = |s - t|$。**测地直线**是测地线$\gamma \colon \mathbb{R} \to M$，对所有$s, t \in \mathbb{R}$都具有同样的性质。
:::

在$\mathbb{R}^n$和$\mathbb{H}^n$中，每条单位速度的测地线都是直线。在圆柱面$S^1 \times \mathbb{R}$上，绕行的测地线不是射线：转过半圈后，从另一侧走更短。母线$\{\theta\} \times \mathbb{R}$是直线。紧致流形没有射线，因为它的距离有界。

::: proposition prop:hori-ray (射线存在)
设$M$是完备的、连通的且不紧致的。则从每个点$p \in M$出发有一条射线。
:::

::: proof
由@thm:hori-hopf-rinow(b)可知，$M$无界。因此存在点$q_k$，满足$r_k = d(p, q_k) \to \infty$。设$t \mapsto \exp_p(tv_k)$、$0 \le t \le r_k$，其中$|v_k| = 1$，为从$p$到$q_k$的一条最短测地线。$T_pM$的单位球是紧致的。因此可取子列，使$v_k \to v$成立。令$s, t \ge 0$。当$k$充分大时，有$r_k \ge s, t$，故$d(\exp_p(sv_k), \exp_p(tv_k)) = |s - t|$。映射$\exp_p$和距离函数都是连续的。因此$d(\exp_p(sv), \exp_p(tv)) = |s - t|$，于是$t \mapsto \exp_p(tv)$是一条射线。
:::

直线不一定存在。如果存在紧集，把它割成若干部分，且其中两部分无界，则该流形上有直线（@exr:hori-line）。

## 闭合测地线

::: definition def:hori-closed-geodesic (闭合测地线)
**闭测地线**是周期为$T > 0$的测地线$\gamma \colon \mathbb{R} \to M$：它不恒定，且对所有$t$满足$\gamma(t + T) = \gamma(t)$。其长度为最小周期上的长度。
:::

它在$\gamma(0) = \gamma(T)$处没有角。一条仅返回起点的测地线可能有一个角。

回路是连续映射$c \colon [0, 1] \to M$，满足$c(0) = c(1)$。如果两个回路之间存在由回路构成的同伦，则称它们自由同伦。基点可以移动。这些同伦类称为自由同伦类。若一个类包含常值回路，则它是平凡的。

::: lemma lem:hori-near-loops (靠得很近的回路)
设$M$为一个紧致连通的黎曼流形。存在一个$\delta > 0$，具有以下性质。

1. 当$d(x, y) < \delta$时，从$x$到$y$恰有一条最短测地线$[0, 1] \to M$，且它在$x$处的速度$V(x, y) \in T_xM$是$(x, y)$的光滑函数。
2. 如果回路$c_0, c_1$对所有$t$满足$d(c_0(t), c_1(t)) < \delta$，则它们自由同伦。长度小于$\delta$的回路属于平凡类。
:::

::: proof
用@lem:rgeo-uniformly-normal的集合$W$覆盖$M$。紧空间$M$对此覆盖有勒贝格数$\delta$：满足$d(x, y) < \delta$的两点位于同一个$W$中。由@thm:rgeo-locally-shortest可知，从$x$到$y$有一条最短测地线，它就是$\exp_x(tv)$，其中向量$v$如引理所述。这证明了 1。对于 2，同伦为$H(s, t) = \exp_{c_0(t)}(s \, V(c_0(t), c_1(t)))$。它连续，且每个$H(s, \cdot)$都是回路。长度小于$\delta$的回路$c$对所有$t$满足$d(c(t), c(0)) < \delta$，因此同伦于常值回路。
:::

::: theorem thm:hori-closed-geodesic (同伦类中的最短回路)
设$M$为紧致连通黎曼流形，$\mathcal{C}$为非平凡的自由同伦类。则$\mathcal{C}$中存在长度最短的回路。每个这样的回路都是闭测地线（若它具有常速度）。
:::

::: proof
*计划：由阿斯科利定理可知，存在一组闭合曲线长度趋于下确界的极限。若极限曲线存在角点，则可构造一条更短的闭合曲线。*

取@lem:hori-near-loops中的$\delta$，令$\ell$为$\mathcal{C}$中回路长度的下确界。

*分段测地线。* 设$c \in \mathcal{C}$。选取一个划分，使每一段的像$[t_{i-1}, t_i]$的直径小于$\frac{\delta}{2}$。把每一段换成连接其两端的最短测地线。新回路与$c$的距离小于$\delta$，因此它属于$\mathcal{C}$。它的长度不超过$c$。所以$\ell$有限，且存在常速度$\ell_k \to \ell$的分段测地线$c_k \in \mathcal{C}$。由@lem:hori-near-loops得$\ell \ge \delta > 0$。我们可以取$\ell_k \le \ell + 1$。

*一个极限。* 由@prop:pou-compact-embedding存在嵌入$\iota \colon M \to \mathbb{R}^N$。连续函数$|d\iota(v)|$在紧集$M$的单位向量上取得最大值$\Lambda$。所以$|\iota(x) - \iota(y)| \le \Lambda \, d(x, y)$，正如曲线长度所示。因此
$$ |\iota(c_k(s)) - \iota(c_k(t))| \le \Lambda \, d(c_k(s), c_k(t)) \le \Lambda(\ell + 1) |s - t| . $$ {#eq:hori-equicontinuous}
映射$\iota \circ c_k \colon [0, 1] \to \mathbb{R}^N$等度连续且有界。由@thm:fsp-ascoli和@prop:fsp-comparison，某个子列一致收敛。极限取值于紧集$\iota(M)$。逆映射$\iota(M) \to M$关于距离$d$一致连续，因为$\iota(M)$紧致。因此存在$M$中的回路$c$，使得$d(c_k(t), c(t)) \to 0$关于$t$一致成立。

由@lem:hori-near-loops，当$k$充分大时，$c$与$c_k$自由同伦，所以$c \in \mathcal{C}$。由@lem:hori-semicontinuous得$L(c) \le \ell$，所以$L(c) = \ell$。$d(c_k(s), c_k(t)) \le \ell_k |s - t|$的极限是$d(c(s), c(t)) \le \ell |s - t|$。

*没有角。* 把$c$延拓到$\mathbb{R}$上，周期为$1$。最后一个不等式仍成立。设$s < t$且$\ell(t - s) < \frac{\delta}{2}$。我们断言$d(c(s), c(t)) = \ell(t - s)$。若不然，把$c$在$[s, t]$上换成从$c(s)$到$c(t)$的最短测地线，令$c'$为新回路（定义在从$s$到$s + 1$上）。在$[s, t]$上，两个回路与$c(s)$的距离都小于$\frac{\delta}{2}$，因此$c'$与$c$自由同伦。$c$在$[t, s + 1]$上的部分长度至多为$\ell(1 - (t - s))$。所以$L(c') < \ell(t - s) + \ell(1 - (t - s)) = \ell$，这与$\ell$的选取矛盾。这证明了断言；由@lem:hori-metric-geodesic可知，$c$是$\mathbb{R}$上的测地线。它的周期为$1$，速度为$\ell > 0$。这一步只用到$c$具有常速度且长度为$\ell$，所以它对$\mathcal{C}$的每个最短回路都成立。
:::

在最后一步中，$s$可以是任意时刻，因此极限在基点处也没有角。

::: example ex:hori-torus-classes (平环面)
$\mathbb{R}^2/\mathbb{Z}^2$中的闭路可提升为$\mathbb{R}^2$中从$x$到$x + (a, b)$的一条曲线，且$(a, b) \in \mathbb{Z}^2$。闭路的同伦也能提升，所以$(a, b)$不变，并决定了该同伦类。这条曲线的长度至少为$\sqrt{a^2 + b^2}$，取等号时是线段。因此，该类$(1, 2)$中最短的闭路就是方向为$(1, 2)$的线段，它们的长度是$\sqrt5$。@fig:hori-classes展示了六个同伦类。过每一点都有这样一条闭路，所以最短闭路不唯一。
:::

::: figure fig:hori-classes {fig=g8-hori-classes width=1.0}
一个在正方形环面上的六类最短回路$(a, b)$，在单位正方形中绘制，且对边粘合。
:::

::: example ex:hori-cylinder-geodesic (双曲柱面)
绕双曲柱面$C_\lambda$（见@ex:hori-hyperbolic-cylinder）一周的闭路可提升为从$(s, \varphi)$到$(s + \log\lambda, \varphi)$的一条曲线。由@eq:hori-cylinder知其长度至少为$\int |ds|/\sin\varphi \ge \log\lambda$。仅当$\varphi = \frac{\pi}{2}$时取等号。所以这类的最短长度是$\log\lambda$，最短闭路是半直线$x = 0$的像。

除参数化外，不存在其他闭测地线。设$\tilde{\gamma}$是闭测地线到$\mathbb{H}^2$的一个提升。则对某个$k$有$\tilde{\gamma}(t + T) = \lambda^k \tilde{\gamma}(t)$，且$k \ne 0$，因为$\mathbb{H}^2$中没有闭测地线。因此$\tilde{\gamma}$的像在$z \mapsto \lambda^k z$下不变。半圆$x = x_0 \ne 0$不是这样，所以它是半直线$x = 0$。
:::

曲面$C_\lambda$不是紧的，但最短闭路存在。一般情形下并非如此。

::: example ex:hori-horn (一个没有最短闭路的同伦类)
设$M = \mathbb{R} \times S^1$，其度量为$dr^2 + e^{-2r} d\theta^2$。由@exr:rgeo-cylinder知它是完备的。高度为$r$的圆周长度是$2\pi e^{-r}$，当$r \to \infty$时趋于$0$。这些圆周都在同一个非平凡类中。所以长度的下确界是$0$，且该类中没有任何闭路的长度能达到$0$（@fig:hori-horn）。
:::

::: figure fig:hori-horn {fig=g8-hori-horn width=0.85}
喇叭的$r \ge 0$部分是$\mathbb{R}^3$中半径为$e^{-r}$的旋转曲面。位于$r = 0$、$0.5$、$1$、$1.5$和$2$的圆周属于同一类。它们的长度是$6.28$、$3.81$、$2.31$、$1.40$和$0.85$。
:::

::: check chk:hori-closed
1. 抛物面$z = x^2 + y^2$从其最低点发出光线吗？
2. 在证明@thm:hori-closed-geodesic的哪一步中，喇叭使证明失效？
3. 常数回路在$S^2$中的类是唯一的。定理对$S^2$上的闭测地线说了什么？
:::
