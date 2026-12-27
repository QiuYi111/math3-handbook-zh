---
title: 「狄利克雷原理所隐藏的内容」
---

黎曼用这一原理证明了存在具有给定边界值的调和函数：取狄利克雷积分最小的函数。这个方法有两个漏洞。第一，对于这些边界值，所有函数的积分都可能是无穷大。第二，即使积分有限，这些函数值有一个下确界，但并不能保证有某个函数达到它。

## 具有无限积分的连续数据

::: proposition prop:pne-hadamard (哈达玛的例子) {lean="none: needs a series of harmonic functions on the disc with a nonintegrable Dirichlet integral, a computation with Fourier series of the boundary not done here"}
设$B$为单位圆盘，设$g(\theta) = \sum_{n=1}^\infty n^{-2} \sin(n! \, \theta)$在其边界上。

1. 函数$g$是连续的。函数$u(r, \theta) = \sum_{n=1}^\infty n^{-2} \, r^{n!} \sin(n! \, \theta)$在$\bar B$上连续，在$B$中是调和的，并且在$\partial B$上等于$g$。
2. 对于$0 < \rho < 1$，$u$在圆盘$r < \rho$上的狄利克雷积分为$\pi \sum_{n=1}^\infty n! \, n^{-4} \rho^{2 \cdot n!}$，当$\rho \to 1$时它趋于$\infty$。
3. 每一个在$\partial B$上满足$v = g$的$v \in C(\bar B) \cap C^1(B)$，都有$D(v) = \infty$。
:::

::: proof
*第一部分.* 对所有$r \le 1$，各项的绝对值至多为$n^{-2}$。因此两个级数都一致收敛，其和函数连续。每一项都是调和函数，因为它是$n^{-2} (x + iy)^{n!}$的虚部。调和函数的一致极限具有平均值性质，因此也是调和函数（@thm:plp-converse）。

*第二部分.* 对于$r \le \rho$，逐项求导得到的级数一致收敛。对于不同的$m$，函数$\sin m\theta$在$(0, 2\pi)$上互相正交，$\cos m\theta$也互相正交。因此该积分等于各项积分之和。由@ex:pne-disc中的计算，项$r^m \sin m\theta$给出$\pi m \rho^{2m}$。对于每一个$N$，该和至少等于它的前$N$项之和，而这些项当$\rho \to 1$时趋于$\pi \sum_{n \le N} n! \, n^{-4}$。这个和可以任意大，因为$n! \, n^{-4} \to \infty$。

*第三部分.* 对于$m \ge 1$，令$b_m(r) = \frac1\pi \int_0^{2\pi} v(r, \theta) \sin m\theta \, d\theta$。它在$[0, 1]$上连续，且$b_m(0) = 0$，而$b_m(1)$是$g$的正弦系数。对于$0 < r < 1$，有$b_m' = \frac1\pi \int_0^{2\pi} v_r \sin m\theta \, d\theta$，由分部积分得$m b_m = \frac1\pi \int_0^{2\pi} v_\theta \cos m\theta \, d\theta$。由贝塞尔不等式，对每个$M$，
$$ \int_0^{2\pi} \Big( v_r^2 + \frac{v_\theta^2}{r^2} \Big) r \, d\theta \ge \pi \sum_{m=1}^{M} \Big( r \, b_m'^2 + \frac{m^2 b_m^2}{r} \Big) \ge \pi \sum_{m=1}^M 2m \, b_m b_m' = \pi \sum_{m=1}^M m \, (b_m^2)' . $$
对$\varepsilon < r < 1 - \varepsilon$积分，并令$\varepsilon \to 0$。所以
$$ D(v) \ge \pi \sum_{m=1}^{M} m \, b_m(1)^2 . $$ {#eq:pne-fourier-bound}
对于$M = N!$，右边是$\pi \sum_{n \le N} n! \, n^{-4}$，它无界。
:::

@fig:pne-hadamard展示了函数$g$以及积分的增长情况。

::: figure fig:pne-hadamard {fig=n9-pne-hadamard width=0.95}
(a)$g$取$3$项与取$5$项的部分和，其中$0 \le \theta \le \pi$。后面的项使和的变化小于$\sum_{n > 5} n^{-2} < 0.182$。(b)$u$取$N$项的部分和在整个圆盘上的狄利克雷积分，再除以$\pi$，其中$N = 1, \dots, 10$，用对数刻度。
:::

所以，$g$的狄利克雷问题有解，但狄利克雷原理找不到它。哈达玛发表这一论证时所用的频率为$2^{2p}$，系数为$2^{-p}$[@hadamard1906b]。函数$g$连续，但它的图像太粗糙，覆盖在上面的膜需要无限的能量。

## 一个未被达到的下确界

韦尔斯特拉斯指出了第二个漏洞。令$J(v) = \int_{-1}^1 x^2 v'(x)^2 \, dx$，其中$v$取遍$[-1, 1]$上满足$v(-1) = 0$和$v(1) = 1$的$C^1$类函数。从$0$上升到$1$、且在$x = 0$附近薄层中完成上升的函数，能使$J(v)$任意小，因为$x^2$在那里很小。所以下确界是$0$。但$J(v) = 0$要求$v' = 0$，进而得到$v(-1) = v(1)$。@exr:pne-weierstrass给出了计算过程，以及希尔伯特用来弥补狄利克雷积分这一漏洞的不等式。

## 能量空间中的最小值

今天人们用一个完备空间来弥补这个漏洞。设$U$有界、开且非空，边界不限。@def:psv-energy的能量空间$V(U)$由检验函数的极限组成，在$D(u, v) = \int_U \nabla u \cdot \nabla v \, dx$下，由庞加莱不等式（@prop:psv-poincare）可知它是希尔伯特空间。在这个空间里，$D(v) = D(v, v)$。

::: theorem thm:pne-weak (最小能量) {lean="none: Mathlib has no Sobolev space H^1_0 with the Riesz representation of the Dirichlet form"}
设$U$有界、开且非空，且设$f \in L^2(U)$。对于$v \in V(U)$，设$J(v) = \frac12 D(v) - \int_U f v \, dx$。

1. 恰好存在一个$u \in V(U)$，使得对所有$v \in V(U)$都有$D(u, v) = \int_U f v \, dx$。
2. 对于所有$v \in V(U)$，都有$J(v) = J(u) + \frac12 D(v - u)$。因此$J$在$V(U)$上取得最小值，且$u$是唯一达到该最小值的函数。
3. 函数$u$是$-\Delta u = f$的解，其意义是
$$ -\int_U u \, \Delta\psi \, dx = \int_U f \psi \, dx \qquad \text{for all } \psi \in C_c^\infty(U) . $$ {#eq:pne-weak}
:::

::: proof
计划：将$\int_U f v \, dx$视为希尔伯特空间上的泛函，并予以表示。

*第一部分.* 映射$\ell(v) = \int_U f v \, dx$在$V(U)$上是线性的。由柯西-施瓦茨不等式及@eq:psv-poincare，得$|\ell(v)| \le \lVert f \rVert \lVert v \rVert \le \frac d\pi \lVert f \rVert D(v)^{1/2}$，其中$U$位于两个距离为$d$的平行平面之间。所以$\ell$是有界的。由里斯-弗雷歇定理（@thm:hilb-riesz-frechet），存在唯一的$u \in V(U)$，使得对所有$v$都有$D(u, v) = \ell(v)$。

*第二部分.* 设$\varphi = v - u \in V(U)$。则$J(u + \varphi) = J(u) + D(u, \varphi) - \ell(\varphi) + \frac12 D(\varphi)$，中间两项相互抵消。若$D(\varphi) = 0$，则由@eq:psv-poincare得$\varphi = 0$。

*第三部分.* 检验函数属于$V(U)$。对于$v = \psi$，第一部分给出$\int_U \nabla u \cdot \nabla\psi \, dx = \int_U f \psi \, dx$。在@eq:psv-gradient中把$\psi$换成$\partial_i \psi$，左边就是$-\int_U u \, \Delta\psi \, dx$。
:::

这是对每个有界开集的解的存在性。代价是解的意义变弱了。我们并不声称$u$有二阶导数，也不声称在每个边界点都有$u(x) \to 0$。等式$0$在$\partial U$上成立，只在命题$u \in V(U)$的意义下成立。若在开集$W \subseteq U$上$f = 0$，则由外尔引理（@thm:plp-weyl），$u$在那里经过零测集上的改动后是调和函数。经典解也能重新得到：设$u_0 \in C^2(U) \cap C(\bar U)$满足$-\Delta u_0 = f$，在$\partial U$上$u_0 = 0$，且$D(u_0) < \infty$。则由@prop:psv-classical得$u_0 \in V(U)$。由分部积分，对检验函数$\psi$有$D(u_0, \psi) = \int_U f \psi \, dx$，再由极限，对所有$v \in V(U)$成立。所以$u_0 = u$。

边界值通过一个已知函数引入。设$G$在$\bar U$上属于$C^2$类，设$w$是源项为$\Delta G$时在$V(U)$中的解。则对所有$\varphi \in V(U)$有$D(w, \varphi) = -D(G, \varphi)$，并且如@eq:pne-expand中那样，函数$G + w$在$G + V(U)$类中具有最小的狄利克雷积分。因此，只要有一个这样的函数$G$取给定的边界值，黎曼的计划在这种较弱的边界值意义下就能实现。

::: check chk:pne-counterexample
1. 对于哪些 $s > 0$，函数 $\sum_{k=1}^\infty 2^{-sk} \, r^{2^k} \cos(2^k \theta)$ 在单位圆盘上具有有限的狄利克雷积分？
2. 设 $f = 1$ 和 $U = (0, 1)$。求 $u$ 及 $J$ 的最小值。
3. @thm:pne-weak的证明在哪里用到了$V(U)$的完备性？
:::
