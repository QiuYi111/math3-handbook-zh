---
title: 罗歇定理
---

要计算$f$在曲线内的零点个数，可以把$f$与一个零点已知的较简单函数$g$作比较。如果两个函数在曲线上很接近，与$f$的大小相比，那么它们在曲线内的零点个数相同。

## 定理

::: theorem thm:argp-rouche (罗歇定理) {lean="none: rests on thm:argp-argument-principle"}
设$U$为开集，且$f$与$g$在$U$上全纯。设$\Gamma$是$U$中的一个环路，对每个$w \notin U$有$n(\Gamma, w) = 0$。若
$$ |f(z) - g(z)| < |f(z)| \qquad \text{for all } z \in \Gamma^* , $$ {#eq:argp-rouche}
则$\sum_a n(\Gamma, a) \, m_a(f) = \sum_a n(\Gamma, a) \, m_a(g)$，其中$m_a(f)$和$m_a(g)$分别是$f$和$g$在$a$处零点的阶数。特别地，如果$\gamma$沿有界区域$D$逆时针绕一圈，且$\bar D \subseteq U$，那么$f$和$g$在$D$内的零点个数相同。
:::

::: proof
由@eq:argp-rouche可知，在$\Gamma^*$上$f(z) \ne 0$且$g(z) \ne 0$。集合$V$是$U$中满足$f \ne 0$和$g \ne 0$的点集，它包含$\Gamma^*$，并且在$V$上商$h = g/f$是全纯的。用$|f(z)|$除@eq:argp-rouche，得到在$\Gamma^*$上$|1 - h(z)| < 1$。所以$h \circ \Gamma$的每条闭曲线都在圆盘$D(1, 1)$内。集合$\mathbb{C} \setminus D(1, 1)$连通、无界，并包含$0$，所以$0$位于像的补集的无界分支中，且由@thm:cint-index-integer得$n(h \circ \Gamma, 0) = 0$。由@eq:argp-substitution和@eq:argp-log-rules，
$$ \frac{1}{2\pi i} \oint_\Gamma \frac{g'}{g} \, dz - \frac{1}{2\pi i} \oint_\Gamma \frac{f'}{f} \, dz = \frac{1}{2\pi i} \oint_\Gamma \frac{h'}{h} \, dz = n(h \circ \Gamma, 0) = 0 . $$
设$U_0$是$U$中与$\Gamma^*$相交的连通分支的并集。它是开集，并且在$U_0$的每个分支上，$f$和$g$都不恒等于$0$。若$W$是$U$的另一个分支，则其闭包连通且不交$\Gamma^*$，其边界点位于$U$之外。所以指数在$\bar W$上为常数，在其边界点处为$0$，而且对每个$w \notin U_0$都有$n(\Gamma, w) = 0$。由$U_0$上的@thm:argp-argument-principle，两个积分都等于命题中的和。
:::

我们称@thm:argp-rouche为**罗歇定理**。它常表述为$g = f + h$：如果曲线上有$|h| < |f|$，那么$f + h$在曲线内的零点个数和$f$一样多。函数$h$是一个扰动，它太小，不足以改变零点的个数。

这幅图画的是绕$0$处的柱子行走。一个人沿$f(\gamma)$走，他的狗沿$g(\gamma)$走，牵狗绳始终比人到柱子的距离短。那么，狗绕柱子的圈数和人一样多。@fig:argp-rouche展示了这样一次行走。

::: figure fig:argp-rouche {fig=n5-argp-rouche width=0.5}
单位圆在$f(z) = z^3 - 3z/10$（人）和$g(z) = f(z) + 7/20 + z/4$（狗）下的像，绳子从$f(z)$画到$g(z)$，共画出$40$处。在圆上$|f| \ge 7/10$，绳子最长$3/5$，所以它从不经过$0$。两条曲线都绕$0$三圈。
:::

## 再证代数基本定理

设$p(z) = z^n + c_{n-1} z^{n-1} + \dots + c_0$，其中$n \ge 1$。取$f(z) = z^n$和$R > \max(1, |c_0| + \dots + |c_{n-1}|)$。在$|z| = R$上，
$$ |p(z) - z^n| \le \sum_{k < n} |c_k| R^k \le R^{n-1} \sum_{k < n} |c_k| < R^n = |z^n| . $$
由罗歇定理，$p$在$D(0, R)$中有$n$个零点，$z^n$也一样。这再次证明了代数基本定理（@thm:cif-fta），并给出了零点的个数和它们的模的上界。

同样的比较方法也可用来求多项式在圆盘和圆环内的零点。在圆周上，选取多项式在该圆周上最大的一项，然后把这个多项式与这一项作比较。

::: example ex:argp-quintic (圆环内的零点)
设$p(z) = z^5 + 3z + 1$。在$|z| = 1$上，把$p$与$f(z) = 3z$比较。则$|p - f| = |z^5 + 1| \le 2 < 3 = |f|$，所以$p$在单位圆盘内有一个零点，和$3z$一样。在$|z| = 2$上，与$z^5$比较：$|3z + 1| \le 7 < 32$，所以$p$在$D(0, 2)$中有五个零点。圆$|z| = 1$上没有零点。因此环域$1 < |z| < 2$中有四个零点。@fig:argp-annulus画出了它们。
:::

::: figure fig:argp-annulus {fig=n5-argp-annulus width=0.45}
$z^5 + 3z + 1$的零点，以及鲁歇定理计数中用到的圆$|z| = 1$和$|z| = 2$。一个零点靠近$-0.33$，在单位圆盘内；四个零点在阴影圆环内，模分别为$1.26$和$1.37$。
:::

## 零点连续地依赖于系数

::: corollary cor:argp-roots-continuous (根连续移动) {lean="none: rests on thm:argp-rouche"}
设$p$为一个次数为$n$的多项式，在$a$处有阶数为$m$的零点，且设$\varepsilon > 0$小于$a$到$p$的其他零点的距离。则存在$\eta > 0$，使得每一个次数不超过$n$、其系数与$p$的对应系数之差小于$\eta$的多项式$q$，在$D(a, \varepsilon)$内恰好有$m$个零点。
:::

::: proof
圆$C(a, \varepsilon)$上没有$p$的零点，所以$\delta = \min_{|z - a| = \varepsilon} |p(z)| > 0$。令$\rho = |a| + \varepsilon$。若$q - p$的每个系数模都小于$\eta$，则在圆上$|q(z) - p(z)| < \eta (1 + \rho + \dots + \rho^n)$。选取$\eta$使$\eta (1 + \rho + \dots + \rho^n) \le \delta$成立。则圆上有$|q - p| < |p|$，由@thm:argp-rouche可知，$q$在$D(a, \varepsilon)$中有$m$个零点。
:::

在微小扰动下，二重零点可能分裂成两个单零点，如$z^2 - \eta$所示，但这两个零点仍靠近原来的零点。它们连续地移动，但不是光滑地移动：$\pm \sqrt{\eta}$比$\eta$移动得更快。

::: check chk:argp-rouche
1. 证明$z^4 + 6z + 3$在单位圆盘内有一个零点，在$D(0, 2)$中有四个零点。
2. $z^6 - 5z^4 + z - 1$在单位圆盘内有多少个零点？
3. 在单位圆上，@eq:argp-rouche对$f(z) = z$和$g(z) = 2z$是否成立？把$f$和$g$的角色互换后，它是否还成立？
:::
