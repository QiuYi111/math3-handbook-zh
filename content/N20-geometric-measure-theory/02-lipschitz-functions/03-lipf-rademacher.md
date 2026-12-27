---
title: 拉德马赫定理
---

直线上的利普希茨函数是绝对连续的，因此几乎处处有导数。在多元情形下，这给出偏导数。由@ex:lipf-slopes可知，在某一点处，偏导数是不够的。我们将证明，在几乎处处，它们是足够的。

设$U \subseteq \mathbb{R}^n$为开集。映射$f \colon U \to \mathbb{R}^N$在$x \in U$处可微，导数为$M$，这是一个具有$N$行和$n$列的矩阵，若
$$ \lim_{y \to x} \frac{|f(y) - f(x) - M(y - x)|}{|y - x|} = 0 . $$ {#eq:lipf-differentiable}
则$M$是唯一的，记作$Df(x) = M$。

## 定理

::: theorem thm:lipf-rademacher (拉德马赫)
设$U \subseteq \mathbb{R}^n$为开集，且$f \colon U \to \mathbb{R}^N$在$U$的每个紧子集上满足利普希茨条件。则$f$在$U$的几乎处处可微。若$f$在$x$的某个邻域上具有常数$L$且在$x$处可微，则$|Df(x)| \le L$。
:::

::: proof
对$U = \mathbb{R}^n$、$N = 1$和在整个$\mathbb{R}^n$上满足利普希茨条件的函数，这一点由@prop:phj-rademacher给出。映射$f = (f_1, \dots, f_N)$在$x$处可微，当且仅当所有$f_i$都可微；而$N$个零测集的并仍是零测集。因此只需处理定义在$U$上的实值函数。

设$\overline{B}(a, r) \subset U$。在这个紧球上，$f$满足利普希茨条件。由@thm:lipf-mcshane可知，存在定义在$\mathbb{R}^n$上的利普希茨函数，它在球上等于$f$，并且几乎处处可微。因此$f$在$B(a, r)$的几乎处处可微。可数多个这样的球覆盖$U$：取有理的$r$和坐标为有理数的球心。

为证上界，设$|v| = 1$。则对小的$t$，有$|f(x + tv) - f(x)| \le L|t|$。两边除以$|t|$，令$t \to 0$。
:::

这是**拉德马赫定理**。对于积分，我们还需要导数是一个可测函数。

::: lemma lem:lipf-borel (导数是一个博雷尔函数)
设$f \colon U \to \mathbb{R}^N$在开集$U \subseteq \mathbb{R}^n$上连续。点集$D$，即$U$中$f$可微的点，是一个贝氏集，且$Df$是$D$上的贝氏函数。
:::

::: proof
对于一个具有有理数项的矩阵$M$和$j, k \in \mathbb{N}$，设$A(M, j, k)$为点集$x \in U$。
$$ |f(y) - f(x) - M(y - x)| \le \tfrac1j |y - x| \qquad \text{for all } y \in U \text{ with } |y - x| < \tfrac1k . $$
这个集合在$U$中是闭合的。让$x_i \in A(M, j, k)$趋近于$x \in U$。如果$y \in U$且$|y - x| < \frac1k$，那么对于大的$i$，有$|y - x_i| < \frac1k$，且$x_i$的不等式取极限，因为$f$是连续的。我们声称
$$ D = \bigcap_{j} \bigcup_{k} \bigcup_{M} A(M, j, k) . $$ {#eq:lipf-borel}
若$f$在$x$处可微，则对每个$j$，选取一个有理数$M$满足$|M - Df(x)| \le \frac{1}{2j}$。当$k$充分大时，有$x \in A(M, j, k)$。反之，设$x$属于右边集合，且对每个$j$有$M_j$和$k_j$。对于$x$附近的$y$，有$|(M_i - M_j)(y - x)| \le (\frac1i + \frac1j) |y - x|$，因此$|M_i - M_j| \le \frac1i + \frac1j$成立。矩阵$M_j$的极限为$M$，且$|M - M_j| \le \frac1j$成立。因此，在$x$附近，@eq:lipf-differentiable中的商至多为$\frac2j$，对每个$j$成立，故$f$在$x$处可微。

在$D$上，$Df$的第$i$列是$k \big( f(x + \frac1k e_i) - f(x) \big)$当$k \to \infty$时的极限。如果$x + \frac1k e_i \notin U$，我们将该项设为$0$。于是每一项都是博雷尔函数，极限也是博雷尔函数。
:::

## 另一个证明来自莫雷不等式

Lipschitz 条件约束每一点的斜率。一个较弱的条件则约束平均斜率。对$1 \le p \le \infty$，设$W_{\mathrm{loc}}^{1,p}(U)$为这样的函数组成的集合：对每个以$U$的紧子集为闭包的开集$V$，该函数都属于$W^{1,p}(V)$。若$p > n$，则由@thm:esm-morrey可知，这样的函数几乎处处等于一个连续函数。要看清某点附近的情形，可将$u$乘以一个在$U$内具有紧支集、在该点附近等于$1$的光滑函数。当$n < q < \infty$且$q \le p$时，乘积属于$W^{1,q}(\mathbb{R}^n)$。

::: theorem thm:lipf-sobolev-differentiable (p 大于 n 的索伯列夫函数)
设$U \subseteq \mathbb{R}^n$为开集，设$n < p \le \infty$，且设$u \in W_{\mathrm{loc}}^{1,p}(U)$连续。则$u$在$U$的几乎每一个点上可导，其导数几乎处处等于弱梯度$\nabla u$。
:::

::: proof
在$W_{\mathrm{loc}}^{1,\infty}(U)$中的函数对每个有限的$p$属于$W_{\mathrm{loc}}^{1,p}(U)$，因此设$p < \infty$。对弱梯度的一个选择记为$h = \nabla u$。

*好的点。* 在几乎每一个$x \in U$我们有
$$ \lim_{r \to 0} \frac{1}{|B(x, r)|} \int_{B(x, r)} |h(y) - h(x)|^p \, dy = 0 . $$ {#eq:lipf-good-point}
对于具有有理坐标的向量$q$，函数$|h - q|^p$在$U$的紧子集上可积。因此由@thm:ldiff-lebesgue-differentiation可知，其在$B(x, r)$上的平均值趋近于$|h(x) - q|^p$，除了一个零测集$Z_q$之外。设$x$位于所有可数集合$Z_q$的并集之外。由于$|h(y) - h(x)|^p \le 2^{p-1} \big( |h(y) - q|^p + |q - h(x)|^p \big)$，函数在@eq:lipf-good-point内的平均值的上界至多为$2^p |h(x) - q|^p$。对于适当的$q$，这个值可以小到任意程度。

*导数。* 设 $x$ 为一个良好点。考虑函数 $w(y) = u(y) - u(x) - h(x) \cdot (y - x)$，其中包含 $w(x) = 0$ 和弱梯度 $h - h(x)$。设 $\overline{B}(x, 2\rho) \subset U$，且设 $\zeta$ 在 $B(x, 2\rho)$ 和 $\zeta = 1$ 上具有紧支集，且在 $B(x, \rho)$ 上。则 $\zeta w \in W^{1,p}(\mathbb{R}^n)$。设 $0 < |y - x| = r \le \frac\rho2$。球体 $B(x, 2r)$ 位于 $B(x, \rho)$ 内，其中 $\zeta w = w$。因此，莫雷不等式 @eq:esm-morrey 给出
$$ |w(y)| = |w(y) - w(x)| \le C \, r^{1 - n/p} \Big( \int_{B(x, 2r)} |h - h(x)|^p \, dz \Big)^{1/p} = C' \, r \Big( \frac{1}{|B(x, 2r)|} \int_{B(x, 2r)} |h - h(x)|^p \, dz \Big)^{1/p} , $$ {#eq:lipf-morrey-remainder}
因为 $|B(x, 2r)|^{1/p}$ 是常数乘以 $r^{n/p}$。由 @eq:lipf-good-point 可知，右边是 $r$ 乘以一个趋于 $0$ 的量。所以 $u$ 在 $x$ 处可导，导数为 $h(x)$。
:::

这再次给出了拉德马赫定理，而且这次没有用到任何关于多元 Lipschitz 函数的结果。设$f$是$\mathbb{R}^n$上的实值函数，且 L-Lipschitz 常数为$L$。在每条平行于坐标轴的直线上，$f$都是绝对连续的。所以在该直线上几乎每一点处，偏导数$\partial_i f$存在，其绝对值至多为$L$，并且可以与测试函数分部积分（@thm:ldiff-ftc）。$\partial_i f$存在的点集是博雷尔集，理由同@lem:lipf-borel。由托内利定理（@thm:fub-tonelli），它的补集是零测集，且函数$\partial_i f$是弱导数。因此$f \in W_{\mathrm{loc}}^{1,\infty}(\mathbb{R}^n)$，从而可用@thm:lipf-sobolev-differentiable。

## 方法的局限性

当$n \ge 2$且$p = n$时，不一定存在连续版本。

::: example ex:lipf-poles (指数 n)
设$n \ge 2$，并设：当$0 < |x| < 1$时$\varphi(x) = \log \big( 1 + \log \frac{1}{|x|} \big)$，当$|x| \ge 1$时$\varphi(x) = 0$。它在$0$处趋于无穷。取$s = 1 + \log \frac1r$，则当$r = |x| < 1$时有$|\nabla \varphi| = \frac{1}{rs}$，并且
$$ \int_{\mathbb{R}^n} |\nabla \varphi|^n \, dx = n \omega_n \int_0^1 \frac{r^{n-1} \, dr}{r^n s^n} = n \omega_n \int_1^\infty \frac{ds}{s^n} = \frac{n \omega_n}{n - 1} , $$ {#eq:lipf-pole-energy}
其中$\omega_n$是单位球的测度。对于$n = 2$，这是关于@ex:esb-loglog的函数，其能量为$2\pi$。因此$\varphi \in W^{1,n}(\mathbb{R}^n)$。

设$q_1, q_2, \dots$是$\mathbb{R}^n$中坐标为有理数的点。级数$u(x) = \sum_j 2^{-j} \varphi(x - q_j)$在$W^{1,n}(\mathbb{R}^n)$中收敛，且对每个$j$，几乎处处有$u \ge 2^{-j} \varphi(\cdot - q_j)$。所以，在每个球中，$u$在某个正测度集上都大于任意给定的数。任何几乎处处等于$u$的函数，在任意一点都不连续。关于$n = 2$的细节见@exr:lipf-dense-poles。
:::

## 距离函数

::: example ex:lipf-distance (闭集到某点的距离)
设$F \subset \mathbb{R}^n$为闭集，$\varnothing \ne F \ne \mathbb{R}^n$，且$d(x) = d(x, F)$。这个函数是 1-Lipschitz 的，常数为$1$。它在哪些点可微？

*$F$之外的点。* 设$x \notin F$。*函数$d$在$x$处可微，当且仅当$x$在$F$中恰有一个最近点。*

设$d$在$x$处可导，且$a \in F$为最近点。设$e = \frac{x - a}{|x - a|}$。对于小的$t > 0$，有$d(x - te) = d(x) - t$，因为$a$到$x - te$的距离等于$d$的常数$1$。所以$\nabla d(x) \cdot e = 1$，且$|\nabla d(x)| \le 1$。因此$\nabla d(x) = e$和$a = x - d(x) \nabla d(x)$。这样的点只有一个。

现在设$a$是$x$的唯一最近点，设$a_y$是$y$的一个最近点。对于$y \to x$，点$a_y$是有界的，且每条子列的极限都是$x$的最近点。因此$a_y \to a$。由于$d(y) \le |y - a|$和$d(x) \le |x - a_y|$，
$$ 2 (x - a_y) \cdot (y - x) + |y - x|^2 \le d(y)^2 - d(x)^2 \le 2 (x - a) \cdot (y - x) + |y - x|^2 . $$ {#eq:lipf-distance}
所以$d^2$在$x$处可微，梯度为$2(x - a)$。由于$d(x) > 0$，根$d$也在$x$处可微。

$F$点。这里$d \ge 0$取得最小值。因此，在$F$的每一点处（只要导数存在），导数为$0$，而这几乎涵盖了$F$的每一个点。

由此可知，$F$中具有两个或更多最近邻点的点构成一个测度为$0$的集合。
:::

::: check chk:lipf-rademacher
1. $x \mapsto |x|$在$\mathbb{R}^2$何处不可导？取$F = \{0\}$于@ex:lipf-distance。
2. 在@thm:lipf-sobolev-differentiable的证明中，哪一步对$p = n$不成立？
3. 设$f \colon \mathbb{R}^2 \to \mathbb{R}^2$的 Lipschitz 常数为$1$。在某个点处，$Df(x)$能是以$(1, 1)$和$(0, 0)$为行的矩阵吗？
:::
